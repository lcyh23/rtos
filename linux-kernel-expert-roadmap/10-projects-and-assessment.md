# 10 项目实战与能力评估

内核学习必须通过项目验证。每个项目都应该留下 README、实验环境、源码入口、调用链图、关键数据结构、运行结果、性能观察和复盘。

## 项目 1：C 内核链表复刻

层级：`L0`

目标：

- 实现 `list_head` 风格双向链表。
- 实现 `container_of`。
- 写单元测试。

知识点：

- C 指针。
- 宏。
- intrusive list。
- 内存布局。

参考资料：

- 入门：The C Programming Language。
- 深入/黑皮书：CSAPP。
- 源码：`include/linux/list.h`。

验收标准：

- 能解释 `container_of` 的地址计算。
- 能用结构体嵌入节点实现多个链表。

## 项目 2：反汇编和系统调用观察

层级：`L0` 到 `L1`

目标：

- 写一个 C 程序。
- 用 objdump 看汇编。
- 用 strace 看系统调用。
- 用 gdb 看栈帧。

知识点：

- ABI。
- 栈。
- ELF。
- syscall。

参考资料：

- 入门：CSAPP。
- 深入：Linkers and Loaders。

验收标准：

- 能解释函数调用和 syscall 入口差异。

## 项目 3：mini shell

层级：`L1`

目标：

- 支持执行命令。
- 支持管道。
- 支持重定向。
- 支持后台任务。

知识点：

- fork。
- execve。
- wait。
- pipe。
- dup2。
- signal。

参考资料：

- 入门：APUE。
- 深入/黑皮书：The Linux Programming Interface。

验收标准：

- 能用 strace 解释 shell 执行命令的系统调用。

## 项目 4：自编译内核 + QEMU 调试环境

层级：`L2`

目标：

- 编译 Linux 内核。
- 制作 initramfs。
- 用 QEMU 启动。
- 用 gdb 断在 `start_kernel`。

知识点：

- kernel config。
- boot。
- QEMU。
- gdb。

参考资料：

- 入门：Linux Kernel Labs。
- 深入：Linux Kernel Development。

验收标准：

- `uname -a` 能显示自定义版本。
- 能在内核函数下断点。

## 项目 5：系统调用源码阅读报告

层级：`L2` 到 `L3`

目标：

- 选择 `read`、`write`、`fork`、`execve`、`mmap` 中一个。
- 画调用链。
- 解释关键数据结构。
- 用 ftrace 验证。

知识点：

- syscall。
- VFS 或 process/mm。
- trace。

参考资料：

- Linux Kernel Development。
- Understanding the Linux Kernel。

验收标准：

- 报告包含用户态 API、内核入口、关键函数、关键结构、trace 结果。

## 项目 6：简单内核模块和字符设备

层级：`L2` 到 `L3`

目标：

- 写 hello module。
- 写字符设备。
- 支持 read/write/ioctl。
- 使用 wait queue 或 workqueue。

知识点：

- module。
- cdev。
- file_operations。
- copy_to_user。
- synchronization。

参考资料：

- Linux Device Drivers。
- Linux Kernel Programming。

验收标准：

- 用户态程序能读写设备。
- 模块卸载无资源泄漏。

## 项目 7：调度观测工具

层级：`L3` 到 `L4`

目标：

- 用 perf/ftrace/eBPF 观察调度延迟。
- 统计进程被切换次数。
- 输出可视化或报告。

知识点：

- scheduler。
- context switch。
- tracepoint。
- perf sched。

参考资料：

- Systems Performance。
- BPF Performance Tools。

验收标准：

- 能解释某个进程为什么延迟升高。

## 项目 8：page fault 和内存压力实验

层级：`L3` 到 `L4`

目标：

- 观察 minor/major page fault。
- 制造内存压力。
- 观察 reclaim 和 OOM。
- 用 cgroup 限制内存。

知识点：

- page fault。
- reclaim。
- OOM。
- cgroup memory。

参考资料：

- Understanding Linux Virtual Memory Manager。
- Systems Performance。

验收标准：

- 报告能区分 minor/major fault、reclaim、OOM。

## 项目 9：toy filesystem 或 debugfs/procfs 模块

层级：`L3`

目标：

- 实现一个简单 pseudo filesystem 接口。
- 暴露内核状态。
- 支持读写。

知识点：

- VFS。
- file_operations。
- procfs/debugfs。

参考资料：

- Linux Kernel Labs filesystem。
- Linux Device Drivers。

验收标准：

- 用户态可通过文件接口读取内核模块状态。

## 项目 10：eBPF 系统调用和网络观测工具

层级：`L4`

目标：

- 统计系统调用。
- 统计 TCP retransmit。
- 统计进程网络发送量。
- 使用 maps 输出数据。

知识点：

- kprobe。
- tracepoint。
- maps。
- bpftrace/libbpf。

参考资料：

- Learning eBPF。
- BPF Performance Tools。
- libbpf-bootstrap。

验收标准：

- 工具可稳定运行。
- 能说明 verifier 限制。

## 项目 11：XDP 包过滤器

层级：`L4`

目标：

- 写 XDP 程序。
- 按源 IP 或端口 drop/pass。
- 统计包数量。

知识点：

- XDP。
- eBPF maps。
- packet parsing。

参考资料：

- xdp-project tutorials。
- Cilium eBPF docs。

验收标准：

- 能解释 XDP 在网络栈的位置。

## 项目 12：mini container

层级：`L4`

目标：

- 用 namespace 隔离进程、mount、network。
- 用 cgroup 限制资源。
- 使用 chroot 或 pivot_root。
- 使用 seccomp 限制系统调用。

知识点：

- namespace。
- cgroup。
- seccomp。
- mount。

参考资料：

- Container Security。
- The Linux Programming Interface。

验收标准：

- 能运行一个隔离的 shell。
- 能解释和 Docker/runc 的关系。

## 项目 13：io_uring echo server

层级：`L4`

目标：

- 实现 io_uring echo server。
- 对比 epoll。
- 记录延迟和吞吐。

知识点：

- SQ/CQ。
- async IO。
- network IO。
- performance。

参考资料：

- Lord of the io_uring。
- io_uring docs。

验收标准：

- 报告包含编程模型、性能结果和限制。

## 项目 14：真实内核 patch 阅读

层级：`L5`

目标：

- 选择一个子系统 patch series。
- 阅读 commit message。
- 阅读 review 讨论。
- 总结问题、方案、权衡。

知识点：

- kernel development process。
- subsystem design。
- review。

参考资料：

- LWN。
- Linux kernel mailing list。
- Submitting patches documentation。

验收标准：

- 能写一份 patch review 笔记。

## 专家能力自测

你应该能做到：

- 编译、启动、调试自定义内核。
- 顺着系统调用读源码。
- 用 perf/ftrace/eBPF 定位性能问题。
- 解释调度、内存、VFS、网络、驱动的关键数据结构。
- 写基础内核模块和 eBPF 程序。
- 读懂一个内核 patch series。
- 在一个子系统持续积累并能提出问题。

