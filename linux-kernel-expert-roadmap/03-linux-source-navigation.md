# 03 Linux 源码导航、编译与调试

源码阅读能力是内核学习的分水岭。你需要学会搭环境、找入口、顺调用链、看数据结构、观察运行时行为，并把源码和实验对应起来。

## 1. 源码获取和版本选择

层级：`L2 Linux 入门`

建议：

- 初学选择 LTS 版本，比如 6.1、6.6。
- 读书时可对照书中版本，但实验尽量用较新 LTS。
- 不要直接读发行版打满补丁的内核，先读 mainline 或 stable。

命令：

- `git clone https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git`
- `git checkout linux-6.6.y`

参考资料：

- 入门：Linux Kernel Labs。
- 深入：Linux Kernel Development。
- 官方：kernel.org documentation。

## 2. 源码目录结构

层级：`L2`

你需要熟悉：

- `arch/`：体系结构相关代码。
- `block/`：块层。
- `certs/`：证书。
- `crypto/`：加密。
- `drivers/`：设备驱动。
- `fs/`：文件系统和 VFS。
- `include/`：头文件。
- `init/`：启动初始化。
- `io_uring/`：现代异步 IO。
- `ipc/`：进程间通信。
- `kernel/`：核心调度、进程、锁、trace 等。
- `mm/`：内存管理。
- `net/`：网络协议栈。
- `security/`：LSM 和安全框架。
- `virt/`：虚拟化。

练习：

- 为每个目录写一句“它负责什么”。
- 找出 `fork`、`execve`、`read`、`mmap`、`send` 的源码入口。

## 3. 编译内核

层级：`L2`

你需要掌握：

- `make menuconfig`。
- `defconfig`。
- `oldconfig`。
- `localmodconfig`。
- 交叉编译基础。
- initramfs。

常用命令：

- `make x86_64_defconfig`
- `make menuconfig`
- `make -j$(nproc)`

参考资料：

- Linux Kernel Labs。
- Kernel newbies。
- Linux From Scratch 的内核构建部分。

练习：

- 编译一个最小内核。
- 修改 `CONFIG_LOCALVERSION`，启动后用 `uname -a` 验证。

## 4. QEMU 和 gdb 调试

层级：`L2` 到 `L3`

你需要掌握：

- QEMU 启动内核。
- initramfs。
- gdb remote debugging。
- symbol。
- breakpoint。
- watchpoint。

参考资料：

- Linux Kernel Labs。
- QEMU documentation。
- gdb documentation。

练习：

- 用 QEMU 启动内核并挂 gdb。
- 在 `start_kernel` 下断点。
- 在某个系统调用入口下断点。

## 5. 源码搜索和阅读工具

层级：`L2`

推荐工具：

- `rg`。
- `cscope`。
- `ctags`。
- `clangd`。
- `codebrowser.dev`。
- `elixir.bootlin.com`。
- LXR。

阅读方法：

- 先找数据结构定义。
- 再找初始化位置。
- 再找读写该字段的函数。
- 最后结合运行时 trace。

练习：

- 以 `task_struct` 为中心，找出创建、调度、退出相关路径。

## 6. ftrace

层级：`L2` 到 `L4`

你需要掌握：

- function tracer。
- function_graph tracer。
- tracepoint。
- event filter。
- dynamic ftrace。

参考资料：

- Kernel Documentation trace/ftrace。
- Systems Performance。

练习：

- 跟踪 `sys_read` 调用链。
- 用 function_graph 看一次系统调用耗时。

## 7. perf

层级：`L2` 到 `L4`

你需要掌握：

- `perf stat`。
- `perf record/report`。
- `perf top`。
- `perf sched`。
- hardware counters。
- flamegraph。

参考资料：

- Systems Performance。
- Brendan Gregg perf examples。

练习：

- 对一个 CPU 密集程序生成 flamegraph。
- 用 `perf sched` 观察调度延迟。

## 8. eBPF / bpftrace 观察内核

层级：`L4`

你需要掌握：

- kprobe。
- tracepoint。
- uprobe。
- bpftrace。
- libbpf。
- BTF。

参考资料：

- Learning eBPF。
- BPF Performance Tools。
- 官方 libbpf-bootstrap。

练习：

- 用 bpftrace 统计 `openat` 调用次数。
- 用 tracepoint 统计 TCP retransmit。

## 9. procfs、sysfs、debugfs

层级：`L2`

你需要掌握：

- `/proc`。
- `/sys`。
- debugfs。
- 内核状态暴露方式。
- sysctl。

参考资料：

- The Linux Programming Interface。
- Linux Kernel Documentation。

练习：

- 阅读 `/proc/<pid>/maps`、`/proc/<pid>/status`。
- 使用 debugfs 查看 tracing 数据。

## 10. 推荐源码阅读入口

从这些路径开始：

- 启动：`init/main.c`
- fork：`kernel/fork.c`
- exec：`fs/exec.c`
- exit：`kernel/exit.c`
- syscall entry：`arch/x86/entry/`
- scheduler：`kernel/sched/`
- memory：`mm/`
- VFS：`fs/open.c`、`fs/read_write.c`
- network socket：`net/socket.c`
- TCP/IP：`net/ipv4/`
- eBPF：`kernel/bpf/`
- io_uring：`io_uring/`
- cgroup：`kernel/cgroup/`
- namespace：`kernel/nsproxy.c`

## 阶段验收

完成本阶段后，你应该能：

- 编译并启动自定义 Linux 内核。
- 用 QEMU/gdb 调试内核。
- 用 ftrace/perf/bpftrace 观察系统调用和调度。
- 能顺着一个系统调用阅读调用链。
- 能把源码、运行时 trace 和用户态 API 对应起来。

