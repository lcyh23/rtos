# 00 如何使用这套路线

Linux 内核学习最大的误区是“下载源码，然后从头开始读”。内核不是小说，不能线性阅读。正确方式是围绕一个问题、一个系统调用、一个数据结构或一个性能现象，顺着调用链读源码，再用实验验证。

## 三条主线

### 主线 1：底层能力

你需要先补：

- C 语言和指针。
- x86-64 或 ARM64 汇编。
- ELF、链接、加载。
- CPU、cache、MMU、中断。
- 并发、原子操作、内存屏障。

如果这些基础薄弱，读内核会经常卡在宏、指针、内联汇编和体系结构代码上。

### 主线 2：操作系统模型

你需要理解：

- 进程和线程。
- 系统调用。
- 虚拟内存。
- 文件系统。
- 调度。
- 同步。
- IO。
- 网络协议栈。

先用用户态 API 理解语义，再看内核如何实现。

### 主线 3：Linux 源码和实验

你需要做到：

- 编译内核。
- 用 QEMU 启动自定义内核。
- 使用 gdb、ftrace、perf、bpftrace。
- 写内核模块。
- 写 eBPF 程序。
- 阅读 patch 和 mailing list。

## 12 周入门计划

目标：从底层基础进入 Linux 源码，能编译内核、追踪系统调用、写简单模块和 eBPF 程序。

### 第 1 周：C、指针和内存模型

学习：

- 指针、数组、结构体、函数指针。
- `const`、`volatile`、`static`。
- 宏和预处理。
- 内存布局：stack、heap、data、text。

资料：

- 入门：C Programming: A Modern Approach。
- 深入/黑皮书：The C Programming Language。
- 课程：CSAPP C 部分。

产出：

- 写一个小型链表库，使用 `container_of` 风格宏。

### 第 2 周：汇编、ELF 和调试

学习：

- x86-64 寄存器。
- 函数调用约定。
- 栈帧。
- ELF。
- 链接和加载。
- gdb、objdump、readelf。

资料：

- 入门：Computer Systems: A Programmer's Perspective。
- 深入/黑皮书：Linkers and Loaders。
- 课程：CMU 15-213。

产出：

- 反汇编一个 C 程序，解释函数调用和返回。

### 第 3 周：OS 基础和 Unix API

学习：

- 进程、线程、文件描述符。
- `fork`、`execve`、`wait`。
- `open`、`read`、`write`。
- `mmap`。
- signal。

资料：

- 入门：OSTEP。
- 深入/黑皮书：The Linux Programming Interface。

产出：

- 写一个 mini shell，支持执行命令和管道。

### 第 4 周：编译和启动 Linux 内核

学习：

- 获取 Linux 源码。
- 配置和编译内核。
- QEMU 启动。
- initramfs。
- 内核日志。

资料：

- 入门：Linux Kernel Labs。
- 深入/黑皮书：Linux Device Drivers。

产出：

- 成功用 QEMU 启动自编译内核。

### 第 5 周：系统调用路径

学习：

- syscall ABI。
- syscall table。
- VFS。
- `read()`、`write()` 路径。
- `strace`。

资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Understanding the Linux Kernel。

产出：

- 追踪 `read()` 从用户态到内核态的路径。

### 第 6 周：进程和调度

学习：

- `task_struct`。
- process state。
- context switch。
- CFS。
- scheduler class。

资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Linux Kernel Programming。

产出：

- 用 ftrace/perf 观察进程调度。

### 第 7 周：中断和同步

学习：

- interrupt。
- exception。
- softirq、tasklet、workqueue。
- spinlock、mutex、semaphore。
- atomic。

资料：

- 入门：Linux Kernel Labs。
- 深入/黑皮书：Linux Device Drivers。

产出：

- 写一个使用 workqueue 的简单内核模块。

### 第 8 周：内存管理

学习：

- page table。
- virtual memory。
- buddy allocator。
- slab/slub。
- page fault。
- mmap。

资料：

- 入门：Understanding Linux Virtual Memory Manager。
- 深入/黑皮书：Professional Linux Kernel Architecture。

产出：

- 追踪一次 page fault。

### 第 9 周：文件系统和块 IO

学习：

- VFS。
- inode、dentry、file。
- page cache。
- block layer。
- ext4 基础。

资料：

- 入门：Linux Kernel Labs filesystem labs。
- 深入/黑皮书：Understanding the Linux Kernel。

产出：

- 写一个简单 pseudo filesystem 或 procfs/debugfs 示例。

### 第 10 周：网络协议栈

学习：

- socket。
- sk_buff。
- NAPI。
- TCP/IP receive/transmit path。
- netfilter。

资料：

- 入门：Linux Kernel Networking。
- 深入/黑皮书：Understanding Linux Network Internals。

产出：

- 用 perf/ftrace 追踪一次 TCP 包接收路径。

### 第 11 周：eBPF

学习：

- eBPF program type。
- verifier。
- maps。
- helper。
- kprobe、tracepoint。
- XDP、tc。

资料：

- 入门：Learning eBPF。
- 深入/黑皮书：BPF Performance Tools。

产出：

- 写一个统计系统调用次数的 eBPF 程序。

### 第 12 周：性能分析和源码阅读项目

学习：

- perf。
- ftrace。
- bpftrace。
- flamegraph。
- crash dump 基础。
- patch 阅读。

资料：

- 入门：Systems Performance。
- 深入/黑皮书：BPF Performance Tools。

产出：

- 写一份源码阅读报告：选一个系统调用或子系统，画调用链和关键数据结构。

## 6 个月进阶路线

建议选择 2 到 3 个方向深入：

- 调度器：CFS、RT、deadline、NUMA balancing。
- 内存：page fault、reclaim、compaction、THP、cgroup memory。
- 网络：TCP、NAPI、XDP、tc、netfilter、socket。
- 文件系统：VFS、page cache、ext4、overlayfs、block layer。
- 虚拟化：KVM、virtio、QEMU、容器。
- 现代接口：eBPF、io_uring、cgroup、namespace。

每个方向都要完成：

- 一篇源码阅读报告。
- 一个可运行实验。
- 一个性能观测工具。
- 一次 patch 阅读或小补丁提交。

## 1 到 3 年专家路线

专家阶段应具备：

- 能定位内核 panic、deadlock、性能抖动。
- 能读懂复杂 patch。
- 能使用 perf/eBPF/ftrace/crash 组合分析问题。
- 能理解硬件、编译器、内核和用户态之间的边界。
- 能在某个子系统形成持续积累。

专家项目：

- 实现一个小型调度观测器。
- 实现 eBPF 网络过滤或观测工具。
- 写一个简单字符设备驱动。
- 写一个 toy filesystem。
- 分析一次真实内核性能问题。
- 给 Linux 或相关项目提交文档/测试/小 patch。

