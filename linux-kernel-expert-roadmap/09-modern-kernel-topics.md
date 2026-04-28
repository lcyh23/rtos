# 09 现代 Linux 内核专题

现代 Linux 内核的重点已经扩展到 eBPF、io_uring、cgroup v2、namespace、容器、Rust、实时 Linux、RCU、lockless、云原生可观测性和安全隔离。专家路线必须覆盖这些主题。

## 1. RCU

层级：`L4` 到 `L5`

你需要掌握：

- read-copy-update。
- read-side critical section。
- grace period。
- callback。
- synchronize_rcu。
- call_rcu。
- RCU list。

参考资料：

- 入门：What is RCU? kernel docs。
- 深入/黑皮书：Is Parallel Programming Hard, And, If So, What Can You Do About It?。
- 文章：LWN RCU series。

源码入口：

- `kernel/rcu/`
- `include/linux/rcupdate.h`
- `include/linux/rculist.h`

练习：

- 写一个 RCU list 示例模块。
- 对比 rwlock 和 RCU 适用场景。

## 2. lockless 和内存模型

层级：`L5`

你需要掌握：

- memory ordering。
- acquire/release。
- full barrier。
- atomic。
- seqlock。
- percpu data。
- false sharing。
- Linux Kernel Memory Model。

参考资料：

- 入门：Documentation/memory-barriers.txt。
- 深入：Linux Kernel Memory Model docs。
- 黑皮书：The Art of Multiprocessor Programming。

源码入口：

- `tools/memory-model/`
- `include/linux/atomic/`
- `include/linux/seqlock.h`

练习：

- 阅读一个 seqlock 使用场景。
- 用 litmus test 理解内存重排序。

## 3. io_uring 深入

层级：`L4`

你需要掌握：

- SQ/CQ ring。
- registered files。
- registered buffers。
- SQPOLL。
- IOPOLL。
- async worker。
- zero-copy。
- security restrictions。

参考资料：

- 入门：Lord of the io_uring。
- 深入：io_uring LWN articles。
- 源码：io_uring documentation。

源码入口：

- `io_uring/`

练习：

- 写 echo server，对比 epoll 和 io_uring。

## 4. eBPF 深入

层级：`L4` 到 `L5`

你需要掌握：

- verifier internals。
- BTF。
- CO-RE。
- tail call。
- ring buffer。
- perf buffer。
- kfunc。
- struct_ops。
- BPF LSM。
- sleepable BPF。

参考资料：

- 入门：Learning eBPF。
- 深入/黑皮书：BPF Performance Tools。
- 现代资料：Cilium eBPF docs、kernel BPF docs。

源码入口：

- `kernel/bpf/verifier.c`
- `kernel/bpf/`
- `net/core/filter.c`

练习：

- 阅读 verifier 拒绝某个程序的原因。
- 写一个 CO-RE eBPF 工具。

## 5. 容器内核机制

层级：`L4`

你需要掌握：

- namespace。
- cgroup v2。
- overlayfs。
- seccomp。
- capability。
- user namespace。
- pid 1。
- container runtime。

参考资料：

- 入门：Container Security。
- 深入：OCI runtime spec。
- 工具：runc 源码。

源码入口：

- `kernel/cgroup/`
- `kernel/nsproxy.c`
- `fs/overlayfs/`
- `kernel/seccomp.c`

练习：

- 用 namespace、cgroup、chroot 手写一个 mini container。

## 6. 实时 Linux 和 PREEMPT_RT

层级：`L4` 到 `L5`

你需要掌握：

- preemption model。
- interrupt threading。
- priority inheritance。
- RT mutex。
- latency。
- cyclictest。

参考资料：

- 入门：PREEMPT_RT documentation。
- 深入：Real-Time Linux wiki。

源码入口：

- `kernel/locking/rtmutex.c`
- `kernel/sched/rt.c`

练习：

- 用 cyclictest 测量调度延迟。

## 7. 可观测性和性能工程

层级：`L4` 到 `L5`

你需要掌握：

- perf events。
- tracepoints。
- ftrace。
- eBPF observability。
- flamegraph。
- off-CPU analysis。
- scheduler latency。
- memory pressure。
- IO latency。

参考资料：

- 入门：Systems Performance。
- 深入/黑皮书：BPF Performance Tools。
- 工具：bcc/bpftrace tools。

练习：

- 分析一次 CPU、内存、IO、网络瓶颈。
- 写一份性能分析报告。

## 8. Rust for Linux

层级：`L4`

你需要掌握：

- Rust in kernel。
- abstractions。
- driver sample。
- unsafe boundary。
- C/Rust interop。
- pin/init。

参考资料：

- 入门：Rust for Linux docs。
- 深入：Rust for Rustaceans。
- 内核邮件列表 Rust patch discussions。

源码入口：

- `rust/`
- `samples/rust/`

练习：

- 编译 Rust sample。
- 阅读一个 Rust driver patch。

## 9. 内核社区和 patch 阅读

层级：`L5`

你需要掌握：

- LKML。
- subsystem maintainer。
- patch series。
- Signed-off-by。
- coding style。
- regression。
- stable backport。
- bisect。

参考资料：

- 官方：Submitting patches。
- 官方：Linux kernel development process。
- LWN。

练习：

- 订阅一个子系统 mailing list。
- 阅读一个 patch series，写出问题、方案、review 争议。

## 10. 云原生内核方向

层级：`L4` 到 `L5`

你需要掌握：

- Kubernetes 与内核。
- cgroup v2。
- eBPF networking。
- Cilium。
- container runtime。
- eBPF observability。
- kernel hardening。

参考资料：

- Cilium docs。
- Kubernetes node architecture。
- Container Security。
- Systems Performance。

练习：

- 用 eBPF 观察 Kubernetes pod 网络。
- 分析容器 CPU throttling 或 memory OOM。

## 阶段验收

完成本阶段后，你应该能：

- 理解 RCU、lockless、内存屏障的基本取舍。
- 能写和调试较复杂 eBPF 工具。
- 能解释 io_uring、cgroup、namespace、overlayfs 的现代用途。
- 能用 perf/ftrace/eBPF 做系统性能分析。
- 能读懂内核 patch 讨论并形成判断。

