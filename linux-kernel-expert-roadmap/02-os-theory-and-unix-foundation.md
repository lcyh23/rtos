# 02 操作系统理论与 Unix/Linux 编程模型

读 Linux 源码之前，先要知道用户态看到的抽象是什么：进程、文件、地址空间、信号、socket、线程、epoll。内核源码就是这些抽象的实现。

## 1. 进程、线程和执行上下文

层级：`L1 OS 基础`

你需要掌握：

- process。
- thread。
- address space。
- file descriptor table。
- signal。
- context switch。
- kernel stack。
- user stack。

参考资料：

- 入门：Operating Systems: Three Easy Pieces。
- 深入/黑皮书：The Linux Programming Interface。
- 源码参考：Linux Kernel Development。

用户态 API：

- `fork`
- `clone`
- `execve`
- `wait`
- `pthread_create`

源码入口：

- `kernel/fork.c`
- `kernel/exit.c`
- `fs/exec.c`
- `include/linux/sched.h`

练习：

- 写一个 mini shell。
- 用 `strace -f` 观察 `fork + execve`。

## 2. 文件描述符和 Unix 一切皆文件

层级：`L1 OS 基础`

你需要掌握：

- file descriptor。
- open file description。
- inode。
- dentry。
- pipe。
- socket。
- device file。
- procfs、sysfs、debugfs。

参考资料：

- 入门：APUE。
- 深入/黑皮书：The Linux Programming Interface。
- 源码参考：Understanding the Linux Kernel。

用户态 API：

- `open`
- `read`
- `write`
- `close`
- `dup`
- `pipe`
- `fcntl`

源码入口：

- `fs/open.c`
- `fs/read_write.c`
- `fs/file.c`
- `include/linux/fs.h`

练习：

- 写一个程序演示 `dup2` 和 shell 重定向。

## 3. 虚拟内存模型

层级：`L1` 到 `L3`

你需要掌握：

- virtual address。
- physical address。
- page。
- page table。
- VMA。
- mmap。
- page fault。
- copy-on-write。
- demand paging。

参考资料：

- 入门：OSTEP virtual memory。
- 深入/黑皮书：Understanding Linux Virtual Memory Manager。
- 系统视角：CSAPP。

用户态 API：

- `mmap`
- `munmap`
- `brk`
- `mprotect`

源码入口：

- `mm/mmap.c`
- `mm/memory.c`
- `mm/page_alloc.c`
- `include/linux/mm_types.h`

练习：

- 用 `mmap` 映射文件并观察 `/proc/<pid>/maps`。

## 4. 并发和同步模型

层级：`L1` 到 `L3`

你需要掌握：

- race。
- deadlock。
- condition variable。
- futex。
- blocking 和 non-blocking。
- wait queue。
- completion。

参考资料：

- 入门：OSTEP concurrency。
- 深入/黑皮书：The Art of Multiprocessor Programming。
- Linux 实践：Linux Kernel Development。

用户态 API：

- pthread mutex。
- pthread cond。
- futex。

源码入口：

- `kernel/futex/`
- `include/linux/wait.h`
- `kernel/locking/`

练习：

- 写一个生产者消费者程序。
- 用 `perf sched` 观察线程阻塞和唤醒。

## 5. IO 多路复用

层级：`L1` 到 `L4`

你需要掌握：

- blocking IO。
- non-blocking IO。
- select。
- poll。
- epoll。
- readiness notification。
- edge-triggered vs level-triggered。
- io_uring 基本思想。

参考资料：

- 入门：The Linux Programming Interface。
- 深入/黑皮书：UNIX Network Programming。
- 现代接口：Lord of the io_uring。

用户态 API：

- `select`
- `poll`
- `epoll_wait`
- `io_uring_enter`

源码入口：

- `fs/eventpoll.c`
- `io_uring/`

练习：

- 写一个 epoll echo server。
- 对比阻塞 IO、epoll、io_uring 的编程模型。

## 6. Unix 网络编程

层级：`L1` 到 `L3`

你需要掌握：

- socket。
- bind/listen/accept。
- connect。
- send/recv。
- TCP。
- UDP。
- socket buffer。
- poll/epoll with socket。

参考资料：

- 入门：Beej's Guide to Network Programming。
- 深入/黑皮书：UNIX Network Programming。
- 内核网络：Understanding Linux Network Internals。

源码入口：

- `net/socket.c`
- `net/ipv4/`
- `include/linux/skbuff.h`

练习：

- 写 TCP echo server/client。
- 用 tcpdump 观察三次握手。

## 7. 权限、安全和隔离

层级：`L1` 到 `L4`

你需要掌握：

- user/group。
- capability。
- namespace。
- cgroup。
- seccomp。
- LSM。
- SELinux/AppArmor。

参考资料：

- 入门：The Linux Programming Interface。
- 深入/黑皮书：Linux Kernel Programming。
- 容器：Container Security。

源码入口：

- `kernel/cgroup/`
- `kernel/seccomp.c`
- `security/`
- `kernel/nsproxy.c`

练习：

- 用 `unshare` 创建 namespace。
- 用 seccomp 限制进程系统调用。

## 阶段验收

完成本阶段后，你应该能：

- 用用户态 API 解释进程、文件、内存、网络、同步。
- 知道每个用户态抽象大致对应内核哪个子系统。
- 能用 strace/perf/procfs 观察程序行为。
- 为源码阅读选择合适入口，而不是盲读。

