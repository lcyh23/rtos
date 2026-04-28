# 04 启动、系统调用、中断、进程与调度

这是 Linux 内核源码阅读的主干之一：机器如何启动，用户态如何进入内核，中断如何打断执行，进程如何创建和切换，调度器如何选择下一个任务。

## 1. 启动流程

层级：`L2` 到 `L3`

你需要掌握：

- BIOS/UEFI。
- bootloader。
- compressed kernel。
- head code。
- `start_kernel`。
- initcall。
- init process。

参考资料：

- 入门：Linux Kernel Labs boot labs。
- 深入/黑皮书：Linux Kernel Development。
- 深入：Professional Linux Kernel Architecture。

源码入口：

- `arch/x86/boot/`
- `arch/x86/kernel/head_64.S`
- `init/main.c`
- `init/do_mounts.c`

练习：

- 在 `start_kernel` 加日志。
- 画出从 bootloader 到第一个用户态进程的路径。

## 2. 系统调用路径

层级：`L2` 到 `L3`

你需要掌握：

- syscall ABI。
- 用户态到内核态切换。
- syscall table。
- pt_regs。
- copy_from_user/copy_to_user。
- errno。
- audit/security hooks。

参考资料：

- 入门：The Linux Programming Interface。
- 深入/黑皮书：Understanding the Linux Kernel。
- 源码辅助：Linux syscall tables。

源码入口：

- `arch/x86/entry/entry_64.S`
- `arch/x86/entry/common.c`
- `include/linux/syscalls.h`
- `kernel/sys.c`
- `fs/read_write.c`

练习：

- 用 `strace` 和 ftrace 对照一次 `write()`。
- 阅读 `SYSCALL_DEFINE` 宏展开。

## 3. 中断、异常和软中断

层级：`L3`

你需要掌握：

- interrupt。
- exception。
- trap。
- IDT。
- hardirq。
- softirq。
- tasklet。
- workqueue。
- interrupt context。
- bottom half。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Understanding the Linux Kernel。
- 驱动方向：Linux Device Drivers。

源码入口：

- `arch/x86/kernel/irq.c`
- `kernel/irq/`
- `kernel/softirq.c`
- `kernel/workqueue.c`
- `include/linux/interrupt.h`

练习：

- 写一个使用 workqueue 的内核模块。
- 用 `/proc/interrupts` 观察中断计数。

## 4. 进程创建：fork / clone

层级：`L3`

你需要掌握：

- `task_struct`。
- `copy_process`。
- thread group。
- clone flags。
- copy-on-write。
- pid。
- namespaces 初步。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Professional Linux Kernel Architecture。

源码入口：

- `kernel/fork.c`
- `include/linux/sched.h`
- `include/linux/sched/task.h`
- `kernel/pid.c`

练习：

- 阅读 `copy_process`。
- 比较 `fork`、`vfork`、`clone`。

## 5. exec 和程序加载

层级：`L3`

你需要掌握：

- `execve`。
- binary format。
- ELF loader。
- argv/envp。
- user stack setup。
- credential change。

参考资料：

- 入门：The Linux Programming Interface。
- 深入/黑皮书：CSAPP + Linux Kernel Development。

源码入口：

- `fs/exec.c`
- `fs/binfmt_elf.c`
- `include/linux/binfmts.h`

练习：

- 用 gdb 观察进程 exec 前后地址空间变化。
- 阅读 ELF 加载路径。

## 6. 进程退出和 wait

层级：`L2` 到 `L3`

你需要掌握：

- exit state。
- zombie。
- reparent。
- signal。
- wait。
- resource cleanup。

参考资料：

- 入门：APUE。
- 深入/黑皮书：The Linux Programming Interface。

源码入口：

- `kernel/exit.c`
- `kernel/signal.c`

练习：

- 制造 zombie 进程并观察 `/proc`。

## 7. 调度器基础

层级：`L3`

你需要掌握：

- scheduler class。
- CFS。
- vruntime。
- runqueue。
- scheduling entity。
- context switch。
- preemption。
- load balancing。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Professional Linux Kernel Architecture。
- 现代参考：kernel scheduler documentation。

源码入口：

- `kernel/sched/core.c`
- `kernel/sched/fair.c`
- `kernel/sched/rt.c`
- `kernel/sched/deadline.c`
- `include/linux/sched.h`

练习：

- 用 `perf sched` 观察调度。
- 阅读 `pick_next_task_fair`。

## 8. 实时调度和 deadline

层级：`L4`

你需要掌握：

- SCHED_FIFO。
- SCHED_RR。
- SCHED_DEADLINE。
- priority。
- priority inversion。
- RT throttling。

参考资料：

- 入门：man sched。
- 深入：Linux RT documentation。
- 研究：Real-Time Systems 相关教材。

源码入口：

- `kernel/sched/rt.c`
- `kernel/sched/deadline.c`

练习：

- 写程序设置不同调度策略，观察调度行为。

## 9. 信号

层级：`L2` 到 `L3`

你需要掌握：

- signal delivery。
- signal handler。
- blocked mask。
- pending signal。
- real-time signal。
- kill。

参考资料：

- 入门：APUE。
- 深入/黑皮书：The Linux Programming Interface。

源码入口：

- `kernel/signal.c`
- `arch/x86/kernel/signal.c`

练习：

- 跟踪 `kill(pid, SIGTERM)` 的内核路径。

## 阶段验收

完成本阶段后，你应该能：

- 解释 Linux 从启动到第一个用户态进程的流程。
- 追踪一个系统调用从用户态到内核态再返回。
- 解释中断、软中断和 workqueue 的区别。
- 读懂 `fork`、`execve`、`exit` 的主路径。
- 解释 CFS 如何选择下一个任务。

