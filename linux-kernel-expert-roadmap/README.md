# Linux 内核源码阅读与现代操作系统专家路线

这套路线面向想通过阅读 Linux 内核源码，逐步成为操作系统内核专家的人。路线从底层汇编、C、计算机体系结构开始，逐步进入 Linux 启动、进程、调度、内存、文件系统、块层、网络、驱动、虚拟化、安全、eBPF、io_uring、cgroup、容器等现代内核主题。

目标不是“把 Linux 源码从头到尾读完”。真正有效的方式是：按子系统选路径，结合书、论文、源码、调试、实验和补丁阅读，建立从硬件到内核到用户态的完整模型。

## 推荐阅读顺序

1. `00-how-to-use-this-roadmap.md`：学习方法、阶段路线、源码阅读原则。
2. `01-low-level-foundation.md`：汇编、C、链接加载、体系结构、并发基础。
3. `02-os-theory-and-unix-foundation.md`：操作系统理论、Unix/Linux 编程模型。
4. `03-linux-source-navigation.md`：源码获取、编译、调试、目录结构、阅读路径。
5. `04-boot-syscall-interrupt-scheduler.md`：启动、系统调用、中断、进程和调度。
6. `05-memory-management.md`：页表、伙伴系统、slab、缺页、NUMA、内存回收。
7. `06-filesystem-block-io.md`：VFS、文件系统、页缓存、块层、IO 调度。
8. `07-networking-ebpf.md`：网络协议栈、NAPI、XDP、tc、eBPF。
9. `08-drivers-virtualization-security.md`：设备驱动、内核模块、KVM、容器、安全。
10. `09-modern-kernel-topics.md`：io_uring、cgroup、namespace、RCU、lockless、Rust for Linux。
11. `10-projects-and-assessment.md`：实验项目、源码阅读任务、能力验收。
12. `11-resource-index.md`：书籍、课程、论文、工具、源码入口索引。

## 难度标注

- `L0 底层基础`：C、汇编、体系结构、调试工具。
- `L1 OS 基础`：进程、内存、文件、并发、Unix API。
- `L2 Linux 入门`：能编译内核、写模块、读简单源码路径。
- `L3 子系统深入`：能深入调度、内存、网络、文件系统等一个方向。
- `L4 现代内核工程`：eBPF、io_uring、cgroup、容器、KVM、性能分析。
- `L5 专家/贡献者`：能定位内核 bug、写 patch、参与社区、理解设计取舍。

## 学习原则

- 不要从 `init/main.c` 一路线性读到最后。Linux 源码必须按问题和调用链读。
- 每读一个概念，都要做一次实验：trace、debug、改配置、写模块或跑 benchmark。
- 先学用户态系统编程，再读内核实现。不会 `fork`、`mmap`、`epoll`，直接读内核会很痛苦。
- 现代内核专家必须同时懂硬件、编译器、并发、性能、安全和生产环境。
- eBPF、io_uring、cgroup、namespace 不是附加内容，它们是现代 Linux 的核心能力。

## 最短路径

如果你想尽快进入源码：

1. 学 `C + x86-64 汇编 + CSAPP`。
2. 学 `OSTEP + Linux/Unix 系统编程`。
3. 编译 Linux 内核并用 QEMU 启动。
4. 从系统调用路径读起：`read()`、`write()`、`fork()`、`execve()`、`mmap()`。
5. 学调度和内存：`task_struct`、CFS、页表、伙伴系统、slab。
6. 学网络和 eBPF：socket、TCP、NAPI、XDP、bpf verifier。
7. 做项目：内核模块、tracepoint、eBPF 工具、简单文件系统、系统调用跟踪器。

