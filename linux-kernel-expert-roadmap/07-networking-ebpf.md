# 07 Linux 网络协议栈与 eBPF

现代 Linux 网络已经不只是 TCP/IP 协议栈，还包括 NAPI、GRO/GSO、netfilter、tc、XDP、eBPF、cgroup hooks 和可观测性工具。网络和 eBPF 是现代内核专家必须深入的方向。

## 1. Socket 层

层级：`L3`

你需要掌握：

- socket syscall。
- `struct socket`。
- `struct sock`。
- protocol operations。
- send/recv。
- socket buffer。

参考资料：

- 入门：UNIX Network Programming。
- 深入/黑皮书：Understanding Linux Network Internals。
- 系统：The Linux Programming Interface。

源码入口：

- `net/socket.c`
- `include/linux/net.h`
- `include/net/sock.h`

练习：

- 追踪 `send()` 从 syscall 到协议栈。

## 2. sk_buff

层级：`L3`

你需要掌握：

- `sk_buff`。
- head/data/tail/end。
- clone。
- linear/non-linear skb。
- checksum。
- metadata。

参考资料：

- 入门：Linux Kernel Networking。
- 深入：Understanding Linux Network Internals。

源码入口：

- `include/linux/skbuff.h`
- `net/core/skbuff.c`

练习：

- 阅读 `sk_buff` 结构体，画出内存布局。

## 3. 接收路径 RX

层级：`L3` 到 `L4`

你需要掌握：

- NIC interrupt。
- NAPI。
- softirq。
- GRO。
- IP receive。
- TCP receive。
- socket receive queue。

参考资料：

- 深入/黑皮书：Understanding Linux Network Internals。
- 性能：Systems Performance。

源码入口：

- `net/core/dev.c`
- `net/ipv4/ip_input.c`
- `net/ipv4/tcp_ipv4.c`
- `net/ipv4/tcp_input.c`

练习：

- 用 ftrace/bpftrace 追踪一个包的接收路径。

## 4. 发送路径 TX

层级：`L3` 到 `L4`

你需要掌握：

- send syscall。
- TCP send buffer。
- IP output。
- qdisc。
- dev_queue_xmit。
- driver transmit。
- TSO/GSO。

参考资料：

- Understanding Linux Network Internals。
- Linux Kernel Networking。

源码入口：

- `net/ipv4/tcp_output.c`
- `net/ipv4/ip_output.c`
- `net/core/dev.c`
- `net/sched/`

练习：

- 用 tcpdump 和 ftrace 对照一次 TCP 发送。

## 5. TCP 实现

层级：`L4`

你需要掌握：

- TCP state machine。
- congestion control。
- retransmission。
- RTO。
- SACK。
- receive window。
- pacing。

参考资料：

- 入门：TCP/IP Illustrated。
- 深入：Understanding Linux Network Internals。
- 课程：Stanford CS144。

源码入口：

- `net/ipv4/tcp.c`
- `net/ipv4/tcp_input.c`
- `net/ipv4/tcp_output.c`
- `net/ipv4/tcp_cong.c`

练习：

- 用 bpftrace 统计 TCP retransmit。
- 阅读拥塞控制算法接口。

## 6. netfilter、iptables、nftables

层级：`L3` 到 `L4`

你需要掌握：

- hooks。
- prerouting/input/forward/output/postrouting。
- conntrack。
- NAT。
- nftables。

参考资料：

- 入门：netfilter documentation。
- 深入：Linux network internals articles。

源码入口：

- `net/netfilter/`
- `include/linux/netfilter.h`

练习：

- 写 iptables/nftables 规则并追踪包路径。

## 7. tc 和 qdisc

层级：`L4`

你需要掌握：

- qdisc。
- classful/classless。
- traffic shaping。
- policing。
- tc filter。
- eBPF at tc。

参考资料：

- 入门：tc man pages。
- 深入：Linux Advanced Routing & Traffic Control。

源码入口：

- `net/sched/`

练习：

- 用 tc 限制带宽。
- 加载一个 tc eBPF 程序。

## 8. eBPF 基础

层级：`L4 现代内核工程`

你需要掌握：

- eBPF VM。
- verifier。
- maps。
- helpers。
- BTF。
- CO-RE。
- kprobe、tracepoint、uprobe。
- perf event。

参考资料：

- 入门：Learning eBPF, Liz Rice。
- 深入/黑皮书：BPF Performance Tools, Brendan Gregg。
- 实战：libbpf-bootstrap。

源码入口：

- `kernel/bpf/`
- `include/linux/bpf.h`
- `tools/lib/bpf/`
- `samples/bpf/`

练习：

- 写 eBPF 程序统计系统调用次数。
- 用 map 从内核向用户态传递统计数据。

## 9. XDP

层级：`L4`

你需要掌握：

- XDP hook。
- driver/native/generic/offload mode。
- packet drop/pass/redirect。
- AF_XDP。
- DDoS mitigation。

参考资料：

- 入门：xdp-project tutorials。
- 深入：Cilium eBPF/XDP docs。

源码入口：

- `net/core/filter.c`
- `net/core/xdp.c`
- `include/net/xdp.h`

练习：

- 写一个 XDP drop 程序。
- 统计某类包并输出 map。

## 10. Cilium、bcc、bpftrace 和现代可观测性

层级：`L4` 到 `L5`

你需要掌握：

- bcc。
- bpftrace。
- libbpf。
- Cilium。
- Hubble。
- eBPF observability。
- Kubernetes networking。

参考资料：

- 入门：bpftrace reference guide。
- 深入：Cilium docs。
- 性能：BPF Performance Tools。

练习：

- 用 bpftrace 写 5 个观测脚本。
- 用 Cilium 了解 eBPF 在 Kubernetes 网络中的应用。

## 阶段验收

完成本阶段后，你应该能：

- 解释 socket、sk_buff、RX/TX 路径。
- 理解 NAPI、softirq、GRO/GSO。
- 读 TCP 输入/输出路径的主线。
- 理解 netfilter、tc、XDP 的位置。
- 写基础 eBPF 程序并用 bpftrace 观察内核行为。

