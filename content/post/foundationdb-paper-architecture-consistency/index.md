---
title: "FoundationDB 怎样保证你不会读到半笔事务？"
description: "从一次跨分片转账读懂 FDB 论文：架构图、严格可串行化、故障恢复，以及源码里的性能取舍。"
slug: foundationdb-paper-architecture-consistency
date: 2026-12-01
image: cover.webp
categories:
    - 技术
tags:
    - FoundationDB
    - 分布式数据库
    - 事务
    - MVCC
math: false
draft: false
---

A 有 100 元，B 有 20 元。你用一笔事务从 A 转 10 元给 B，FoundationDB 回了「提交成功」。这时，A 所在的存储节点已经更新，B 所在的节点还没跟上。如果马上查两边余额，会不会看到 **A = 90、B = 20**，凭空少了 10 元？

如果查询用的是**同一笔默认事务**，不会。B 的节点没准备好，查询可以等、换副本，或者失败重试；不能把 B 的旧余额拼进这次结果。

这也是我建议读 [FoundationDB 的 SIGMOD 2021 论文](https://www.foundationdb.org/files/fdb-paper.pdf)时先抓住的问题：**数据库已经确认了什么？下一笔事务又被允许看到什么？**

## 先看图：转账和查余额，各走哪条路？

![FoundationDB 架构图。客户端经 GRV Proxy 取读版本，再直读 StorageServer。写入由 Commit Proxy 组织分配版本、验证和 TLog 持久化；StorageServer 在后台拉日志。](architecture.svg)

[查看架构图原图](architecture.svg)

先顺着编号看。图里箭头表示请求或数据流向，省略了 RPC 的返回箭头：

1. **取读版本。** 客户端经 GRV Proxy 拿到一个读版本，例如 100。这个数字的意思是：这笔事务用版本 100 的视图读数据。
2. **直接读存储。** 去 A、B 各自所在的 StorageServer。即使它们在不同机器，两次读取也用同一个逻辑版本。客户端在本地算出新余额，暂存修改。
3. **提交修改。** Commit Proxy 向 Master 要提交版本，请 Resolver 检查读取依据，然后把通过的修改写进 TLog。日志满足持久化要求、提交进度对后续取读版本的请求可见后，客户端才收到成功。

图中最容易漏看的是**绿色虚线**：StorageServer 后台拉取并应用日志，代理不用等它把新余额写进本地数据文件才发回执。Coordinators 和 ClusterController 管的是集群配置、角色招募和故障切换，不为每次转账执行一轮控制面的 Paxos。论文把版本角色称作 Sequencer；图里用 7.3.77 代码中的 Master，并把读版本和提交的 Proxy 分开画。（[论文 §2.3、图 1](https://www.foundationdb.org/files/fdb-paper.pdf)）

## 为什么这样还能保证一致？

### 转账过程中，有人改了 A 的余额怎么办？

版本 100 只说明你当时读到了什么。假如另一笔先排在前面的事务动了 A，旧余额算出的新值就可能不再有效。

Resolver 记着近期哪些键范围被写过。你提交时，它检查：**你普通读过的范围，自读版本以来，有没有被排在前面的事务写过？** 有的话，这次尝试需要中止；重试时要重新读余额、重新计算。这个做法叫乐观并发控制（OCC）：先让事务做事，到提交时再验证。版本化数据让事务读到同一份快照，这部分叫 MVCC。

如果只查余额，没有要提交的业务修改，读事务可直接在它的读版本上解释，不必走写入的验证和日志路径。[事务路径专题](/p/foundationdb-transactions-resolvers-logging/#conflicts)有写不同键也会冲突的图解，以及为什么空范围也能成为读取依赖。

### 转账已经成功了，为什么还能等 B 的节点？

假设转账排在版本 120。你等到成功回执才发起余额查询，默认拿到的读版本就不会早于这次转账。查询可以看到版本 120 的 90 和 30，也可能看到更晚事务写出的结果；它不能因为 B 的副本恰好落后，就拿版本 100 的 B 来凑数。

这里有两个层次：

- **按某个顺序解释。** 读写事务通过验证，才能按提交顺序解释；读事务在所取快照上解释。
- **顺序还要尊重真实时间。** 如果前一笔已经完成，后一笔才开始，后一笔不能逻辑上排到前面。两笔时间上重叠的事务则未必按谁先发起排序。

两条合在一起，就是论文所说的**严格可串行化**。别把「在同一个版本读」直接等同于这项保证：还需要写验证，以及提交回执和下一次取读版本之间的衔接。（[论文 §2.4.1–2.4.3](https://www.foundationdb.org/files/fdb-paper.pdf)）

## 故障时，谁决定哪些转账算数？

想象日志节点刚收到一批修改，提交代理就掉线了。有些日志可能只写了一部分；也有可能日志已经满足要求，只是成功回执丢了。客户端没有收到回执，本身不能告诉我们是哪一种。

系统先让旧一代日志停止接受提交，再依据旧日志系统的已知提交进度和持久化进度划出一条安全边界。满足故障模型时，已确认的事务必须保留；边界之外不能保留的内存更新要丢掉。新一代事务系统不用等每个 StorageServer 重放完所有旧日志才开始服务，读请求仍受版本检查约束。（[论文 §2.4.4、图 4](https://www.foundationdb.org/files/fdb-paper.pdf)）

注意，这不等于任何灾难都保证零数据丢失。论文 §3 的跨区域异步复制和全区域故障切换有单独的持久性边界。以及，从应用角度看，即使数据库恢复正确，回执丢失也不能靠盲目再转一次来解决。[重试专题](/p/foundationdb-retry-idempotency/)解释怎么做。

<a id="performance"></a>

## 最后看性能：哪些等待省掉了，哪些必须留下？

### 1. 多笔事务一起排号，等网络时让另一批先做别的事

设一批收到 20 笔事务，分配的是一个批次版本，验证和日志请求也能合批。于是排序仍有统一入口，但 Master 不用给 20 笔事务各发一份独立版本。等待这一批 Resolver RPC 或日志确认时，其他批次可以在允许的阶段往前走。不能省掉的是批内顺序：即使共享同一个整数版本，后一笔也要检查前面已通过事务的写入。

源码可直接看 7.3.77 的 [Commit Proxy 五阶段](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/CommitProxyServer.actor.cpp#L2545-L2585)、[动态凑批窗口](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/CommitProxyServer.actor.cpp#L2524-L2534)和 [Resolver 批内检查](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/SkipList.cpp#L899-L970)。合批省了固定成本，但凑批和排队本身也要时间。

### 2. 回执等日志，不等两边存储节点刷完数据文件

TLog 在持久化推进后应答，代理等各相关日志组满足配置要求，再推进已提交进度。存储端则可以后台追日志，合并多次数据文件更新。**必须等的是可恢复的日志；可以晚一点做的是整理查询数据。** 日志慢仍会影响提交，存储追赶慢则可能让后续读等待，也可能造成日志积压。

对应 7.3.77 的[日志组确认逻辑](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/TagPartitionedLogSystem.actor.cpp#L598-L649)、[TLog 回执](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/TLogServer.actor.cpp#L2448-L2466)和[代理报告提交进度](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/CommitProxyServer.actor.cpp#L2373-L2442)。别把这条确认路径概括成固定的「多数派」：实际门槛与日志组配置有关。

### 3. 如果能证明这个分片没变，就不用等它追上无关的版本

这是 7.3.77 源码里的一个好例子。假设查询要读版本 120，可信的版本向量证明相关存储 tag 在 110 之后没有相关修改。如果本地有可读的等价版本，就不必等本地全局进度走到 120。**可以跳过的是无关的版本，不是本次读取必须看到的更新。** 没有这份信息，就不能自行选一个旧快照。

这个分支不是所有读取都会走。可对照 [Master 随读版本提供的版本向量增量](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/masterserver.actor.cpp#L295-L314)与 [StorageServer 的等价版本检查](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/storageserver.actor.cpp#L2288-L2329)。

### 4. 论文里的快，有工作负载前提

看论文 §5.2 图 9。24 台机器上的 90/10 合成负载，低负载时平均提交约 **2 ms**；负载到约 **200 万操作/秒**，Proxy 和 Resolver 饱和，平均提交约 **368 ms**。这里统计的是操作/秒，不是事务/秒；两个延迟都是平均值，不是 P99。

所以我会把线上问题拆开看：读版本是不是拿得慢？读副本在等日志，还是提交在等凑批？Resolver 忙，还是日志组迟迟没确认？如果还有热点冲突，得把**重试花掉的时间**算进一次业务操作，而不能只量最后一次成功的 commit。

回到转账例子，FDB 没省掉「确认日志可恢复」和「按正确快照读」这两件事。它省的是每次转账都单独排号、串行等完所有工作、等两边查询数据全部刷盘。读懂这一区别，架构图上的箭头就有了意义。
