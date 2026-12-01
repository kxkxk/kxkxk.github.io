---
title: "FoundationDB 事务：写不同的键，为什么也会冲突？"
description: "用创建文件的例子讲清 FDB 的冲突范围、Resolver 区间历史和日志提交。"
slug: foundationdb-transactions-resolvers-logging
date: 2026-11-06
image: cover.webp
categories:
    - 技术
tags:
    - FoundationDB
    - 分布式数据库
    - 事务
    - MVCC
    - TiKV
math: false
draft: false
---

两个客户端同时往一个目录里创建文件。一个创建 `a.txt`，另一个创建 `b.txt`。明明文件名不同，为什么 FoundationDB 还会让其中一笔事务重试？

先看这两笔事务**读了什么**。如果它们除了检查文件名，还都读了 `dir/42/count`，再把计数加一，那么目录计数就是共同依赖。文件键没重叠，读写依赖也可以重叠。

这篇拿这一个例子讲三件事：提交时到底检查什么、Resolver 怎么记这些依赖、为什么返回成功时数据文件可能还没刷盘。如果你想先认识各个进程，见[论文导读里的架构图](/p/foundationdb-paper-architecture-consistency/)。

<a id="transaction-path"></a>

## 先走完一次创建文件的事务

1. 客户端拿到读版本，例如 100，到 StorageServer 查 `a.txt` 是否存在、目录计数是多少。
2. 客户端在本地准备两项修改：写入目录项，把计数从 8 改为 9。
3. 提交时，客户端把**修改内容**和**读写冲突范围**交给 Commit Proxy。代理拿到提交版本，找 Resolver 验证，再把通过的修改写入复制日志。
4. 日志满足持久化要求、代理报告新的已提交进度后，客户端收到成功。StorageServer 继续在后台应用日志。

读版本 100 是「我依据哪一版做决定」。提交版本是「如果通过验证，我排在哪里」。拿到后者不代表已经提交。（[FDB 论文 §2.4.1](https://www.foundationdb.org/files/fdb-paper.pdf)）

<a id="conflicts"></a>

## Resolver 在找什么样的冲突？

你可以从一句话开始：**我读过的范围，在我的读版本之后，有没有被排在我前面的事务写过？** Resolver 不会重新查目录计数，也不比较新旧 value。它检查范围相交和写入版本。

![冲突示意：两笔事务都读到版本 100 的 A、B。第一笔在 120 写 A，第二笔虽然只写 B，但普通读取了 A，因此必须中止。](conflict.svg)

[查看冲突图原图](conflict.svg)

图里的 A、B 也可以代表两个约束键：两笔事务关心的是同一个条件，即使修改的是不同键，也不能都拿旧结果继续提交。回到目录例子，`a.txt` 的事务先成功后，后一笔事务会发现它读过的 `count` 已变，不能再把 8 改成 9。

反过来，两笔事务都不读旧值，只给同一个键做 `set`，在没有其他读取依赖时可以都提交。后写覆盖先写，按这个顺序解释即可。所以 **写了同一个键** 和 **读过的依据失效** 是两个不同问题。

### 没读到任何键，怎么也会冲突？

假设你普通读取目录下的一段键，结果为空，于是决定写一条「该范围为空」的记录。另一笔事务在这段范围里插入一个键。若只登记查到了哪些键，你会漏掉这次插入；保护的是**范围**，就能发现这种幻读。

实际 API 的查询边界、limit 和方向会影响覆盖的冲突范围。需要保障「没有其他记录」时，不要仅凭返回了几行就猜冲突范围有多宽。[官方冲突范围说明](https://apple.github.io/foundationdb/developer-guide.html#conflict-ranges)

<a id="resolver"></a>

## Resolver 会把整个键空间放进内存吗？

不会。先想象它保留了一张近期写入的地图：

```text
[a, d)  最近写于  90
[d, h)  最近写于 110
[h, m)  最近写于  95
```

如果你在版本 100 读 `[c, j)`，第一段没问题，第二段和你读过的范围相交，且 110 比 100 新，找到这一处就够了。把这当成一张**教学用的区间图**：实际 FDB 不是给每个键建一行。

- 论文描述的是带版本信息的概率跳表。对朴素有序区间表，定位再枚举相交段的教学成本可写成期望 `O(log n + k)`，其中 `k` 是访问的段数。实际检查可能按增强索引跳过区间、遇冲突提前结束，还要计入批量端点排序与范围更新，不能把这个公式当成源码的统一复杂度。
- 历史能删除，是因为足够老的读版本会被拒绝，不是因为某个键最近不热门。论文的窗口约五秒；7.3.77 把可接受版本边界与有预算的物理清理分开。窗口短也不意味着内存固定，窗口里的写入速率和区间分布仍很重要。
- 一个事务可跨多个 Resolver。某个 Resolver 先放行并登记了写范围，另一个却拒绝整笔事务时，前者的记录可能让后续事务保守重试。这就是为什么「Resolver 登记过」不等于「事务已提交」。

看代码可以从 [7.3.77 Resolver 的批次入口](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/Resolver.actor.cpp#L296-L361)和 [SkipList 的批内/跨批检查与清理](https://github.com/apple/foundationdb/blob/7.3.77/fdbserver/SkipList.cpp#L899-L989)入手。先查旧批次历史，再查当前批里前面通过的写入，最后更新历史。即使多笔事务共享一个整数版本，也不漏掉批内顺序。（[论文 §2.4.2](https://www.foundationdb.org/files/fdb-paper.pdf)）

<a id="durability"></a>

## 回执发出了，哪些数据已经落盘？

**日志已满足持久化要求，不等于以供查询的形式写进了 StorageServer 数据文件。** 可以把后者想成可按键和版本读的索引视图，它由后台应用日志形成。存储端完成相应持久化后，才推进自己对日志的释放进度；慢副本会让所需日志保留更久。[官方日志架构说明](https://apple.github.io/foundationdb/architecture.html#transaction-logs)

论文图 2 还有个常见疑问：**没保存这次正文的 TLog，怎么也收到一条消息？** 论文里的消息头带当前和前驱日志序号，以及代理已知的提交进度。正文告诉节点「保存什么」，头部告诉节点「日志顺序到哪了」。所以空正文不等于完整副本，也不等于它会藏着一份业务变更。7.3.77 有其他按配置启用的发送分支，图里的广播是论文示意，不能套到所有部署。

故障时，先隔离旧日志系统，再用协议要求的节点回复划出安全边界。论文图 4 把节点报告的已知提交进度称为 KCV、持久化进度称为 DV；在该简化协议的恢复集合中，由最大 KCV 得 PEV、由最小 DV 得 RV，补齐需要保留的尾部。它们不是可以在运行时随选几个节点计算的监控公式。存储端沿平时的日志路径追赶，不要求所有数据文件先追到最新才能开启新一代事务系统。（[论文 §2.4.3–2.4.4](https://www.foundationdb.org/files/fdb-paper.pdf)）

<a id="retry"></a>

## 创建文件总在重试，先改哪儿？

先把失败分开。普通冲突说明这次读取依据失效；事务运行过久，也可能拿着过期版本；收到 [`commit_unknown_result`](/p/foundationdb-retry-idempotency/) 则不确定前一笔有没有生效。三个问题不要用同一个策略处理。

回到共同计数器。若业务只是「每次成功创建就盲加 1」，可以把目录项和原子加法放在同一事务里，省掉对计数器旧值的普通读取。若业务要先检查「目录是否已满」，计数就仍是决策依据，不能把这个普通读悄悄换掉。原子加法也不会消除同一个键的物理热点。

做其他元数据设计时也是一样：不同字段若真的独立，可以把 `size` 和 `mode` 拆开；共享的文件长度或跨字段约束如果仍要校验，就还会有共同依赖。必要的读依赖要保留，真正可以移到事务外的是不影响验证的外部等待或计算。[FDB 数据建模](https://apple.github.io/foundationdb/data-modeling.html) · [事务限制](https://apple.github.io/foundationdb/known-limitations.html#long-running-transactions)

<a id="optimizations"></a>

想追到源码里的批处理、提交流水线和版本向量，见[论文导读的性能部分](/p/foundationdb-paper-architecture-consistency/#performance)。

<a id="tikv"></a>

## 顺手对照 TiKV：不要把事务协议和副本复制看成一层

经典 TiKV 事务用 Percolator 式 prewrite/commit 协调不同键，primary 参与决定提交状态；Region 内的副本则由 Raft 复制。FDB 这里看到的是独立 Resolver 验证与复制日志系统。**跨键事务怎么决定提交**和**副本怎么复制**是两个问题，两边都不能用有没有 Raft 一句话概括，也不能把状态机应用与数据文件刷盘混在一起。

另外，FDB 默认严格可串行化，TiKV Transactional API 以快照隔离为基础。对比延迟前，要让业务约束和失败处理等价，再确认 TiKV 实际走经典路径、Async Commit 还是单 Region 1PC，以及 FDB 的日志复制配置。本文没有做同条件性能测试。[TiKV 事务语义](https://tikv.org/blog/announcing-sig-txn/) · [Percolator](https://tikv.org/deep-dive/distributed-transaction/percolator/) · [Region 存储](https://tikv.org/docs/dev/reference/architecture/storage/) · [Async Commit 设计](https://tikv.github.io/sig-transaction/design/async-commit/index.html)
