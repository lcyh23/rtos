# 11 书籍、课程、论文、工具与源码索引

这份索引用来快速查资料。建议每个阶段只选 1 本主书、1 个实验课程、1 条源码路径，不要同时打开太多材料。

## 底层基础

入门书：

- Computer Systems: A Programmer's Perspective。
- C Programming: A Modern Approach。
- The C Programming Language。

深入/黑皮书：

- Intel 64 and IA-32 Architectures Software Developer's Manual。
- ARM Architecture Reference Manual。
- Linkers and Loaders。
- Computer Architecture: A Quantitative Approach。

课程：

- CMU 15-213。
- MIT 6.004。

工具：

- gcc。
- clang。
- gdb。
- objdump。
- readelf。
- pahole。

## 操作系统与 Unix 编程

入门书：

- Operating Systems: Three Easy Pieces。
- Advanced Programming in the UNIX Environment。

深入/黑皮书：

- The Linux Programming Interface。
- Modern Operating Systems。
- UNIX Network Programming。

课程：

- MIT 6.S081。
- Berkeley CS162。

工具：

- strace。
- ltrace。
- procfs。
- sysfs。

## Linux 内核主书

入门：

- Linux Kernel Development, Robert Love。
- Linux Kernel Programming, Kaiwan N Billimoria。
- Linux Device Drivers。
- Linux Kernel Labs。

深入：

- Understanding the Linux Kernel。
- Professional Linux Kernel Architecture。
- Understanding the Linux Virtual Memory Manager。
- Understanding Linux Network Internals。

说明：

- 部分经典书对应旧版本内核，但概念和阅读路径仍然有价值。
- 现代细节要结合 kernel docs、LWN 和当前源码。

## 内存管理

入门：

- OSTEP virtual memory。
- CSAPP virtual memory。

深入：

- Understanding Linux Virtual Memory Manager。
- Professional Linux Kernel Architecture。
- Systems Performance。

源码：

- `mm/mmap.c`
- `mm/memory.c`
- `mm/page_alloc.c`
- `mm/slub.c`
- `mm/vmscan.c`
- `mm/memcontrol.c`

## 调度和并发

入门：

- Linux Kernel Development。
- OSTEP concurrency。

深入：

- Is Parallel Programming Hard, And, If So, What Can You Do About It?
- The Art of Multiprocessor Programming。
- Linux Kernel Memory Model documentation。

源码：

- `kernel/sched/`
- `kernel/locking/`
- `kernel/rcu/`
- `include/linux/spinlock.h`
- `include/linux/mutex.h`

## 文件系统和块 IO

入门：

- Linux Kernel Development。
- Linux Kernel Labs filesystem。

深入：

- Understanding the Linux Kernel。
- Systems Performance。
- Database Internals。用于理解存储系统背景。

源码：

- `fs/`
- `fs/namei.c`
- `fs/ext4/`
- `fs/overlayfs/`
- `block/`
- `io_uring/`

工具：

- fio。
- blktrace。
- iostat。
- bpftrace。

## 网络和 eBPF

入门：

- UNIX Network Programming。
- Computer Networking: A Top-Down Approach。
- Learning eBPF。

深入/黑皮书：

- Understanding Linux Network Internals。
- TCP/IP Illustrated。
- BPF Performance Tools。
- Systems Performance。

课程/资料：

- Stanford CS144。
- Cilium eBPF docs。
- xdp-project tutorials。
- libbpf-bootstrap。

源码：

- `net/socket.c`
- `include/linux/skbuff.h`
- `net/core/dev.c`
- `net/ipv4/`
- `net/netfilter/`
- `net/sched/`
- `kernel/bpf/`
- `net/core/filter.c`

工具：

- tcpdump。
- ss。
- iproute2。
- bpftool。
- bpftrace。
- bcc。
- perf。

## 驱动、虚拟化和安全

入门：

- Linux Device Drivers。
- Linux Kernel Programming。
- Container Security。

深入：

- A Guide to Kernel Exploitation。
- Systems Performance。
- KVM documentation。

源码：

- `drivers/`
- `drivers/base/`
- `drivers/net/`
- `virt/kvm/`
- `arch/x86/kvm/`
- `kernel/cgroup/`
- `security/`
- `kernel/seccomp.c`

工具：

- QEMU。
- KVM。
- syzkaller。
- KASAN/KCSAN/KMSAN。
- unshare。
- nsenter。

## 现代内核资料

必看：

- Linux kernel Documentation。
- LWN.net。
- Kernel Newbies。
- Linux Plumbers Conference talks。
- Kernel Recipes talks。
- netdev conference talks。
- eBPF Summit talks。

主题：

- eBPF。
- io_uring。
- cgroup v2。
- namespace。
- Rust for Linux。
- folio。
- MGLRU。
- PREEMPT_RT。
- RCU。

## 推荐源码阅读入口总表

启动：

- `init/main.c`
- `arch/x86/kernel/head_64.S`

系统调用：

- `arch/x86/entry/`
- `include/linux/syscalls.h`

进程：

- `kernel/fork.c`
- `fs/exec.c`
- `kernel/exit.c`
- `include/linux/sched.h`

调度：

- `kernel/sched/core.c`
- `kernel/sched/fair.c`

内存：

- `mm/mmap.c`
- `mm/memory.c`
- `mm/page_alloc.c`
- `mm/slub.c`
- `mm/vmscan.c`

文件：

- `fs/open.c`
- `fs/read_write.c`
- `fs/namei.c`
- `fs/inode.c`

网络：

- `net/socket.c`
- `net/core/dev.c`
- `net/ipv4/tcp_input.c`
- `net/ipv4/tcp_output.c`

eBPF：

- `kernel/bpf/`
- `kernel/bpf/verifier.c`
- `net/core/filter.c`

容器：

- `kernel/cgroup/`
- `kernel/nsproxy.c`
- `fs/overlayfs/`
- `kernel/seccomp.c`

## 推荐最小书单

如果只能先选 6 本：

1. Computer Systems: A Programmer's Perspective。
2. Operating Systems: Three Easy Pieces。
3. The Linux Programming Interface。
4. Linux Kernel Development。
5. Systems Performance。
6. Learning eBPF。

如果想深入内核源码：

1. Professional Linux Kernel Architecture。
2. Understanding the Linux Virtual Memory Manager。
3. Understanding Linux Network Internals。
4. Linux Device Drivers。
5. BPF Performance Tools。

如果目标专家和社区贡献：

1. Is Parallel Programming Hard, And, If So, What Can You Do About It?
2. Computer Architecture: A Quantitative Approach。
3. TCP/IP Illustrated。
4. Linux kernel Documentation。
5. LWN patch analysis articles。

