# 01 底层基础：C、汇编、体系结构和并发

Linux 内核是 C、汇编、链接脚本、体系结构、并发原语和硬件接口的集合。想读源码，必须先看懂指针、宏、结构体嵌套、内联汇编、内存屏障和 CPU 执行模型。

## 1. C 语言和内核 C 风格

层级：`L0 底层基础`

你需要掌握：

- 指针和指针运算。
- 结构体、联合体、位域。
- 函数指针。
- 宏、条件编译、内联函数。
- `const`、`volatile`、`static`、`extern`。
- `container_of`。
- intrusive data structure。
- 错误码约定。

参考资料：

- 入门：C Programming: A Modern Approach。
- 深入/黑皮书：The C Programming Language。
- 内核风格：Linux kernel coding style 文档。

源码入口：

- `include/linux/list.h`
- `include/linux/kernel.h`
- `include/linux/err.h`
- `include/linux/types.h`

练习：

- 实现一个类似 Linux `list_head` 的双向链表。
- 手写 `container_of` 并解释它为什么成立。

## 2. x86-64 / ARM64 汇编基础

层级：`L0 底层基础`

你需要掌握：

- 寄存器。
- 指令和寻址方式。
- 栈和栈帧。
- 函数调用约定。
- 中断和异常入口的汇编保存现场。
- 内联汇编基本语法。

参考资料：

- 入门：Computer Systems: A Programmer's Perspective。
- 深入/黑皮书：Intel Software Developer's Manual 或 ARM Architecture Reference Manual。
- 课程：CMU 15-213。

源码入口：

- `arch/x86/entry/`
- `arch/x86/kernel/head_64.S`
- `arch/arm64/kernel/entry.S`

练习：

- 用 `objdump -d` 看 C 函数的汇编。
- 解释一次函数调用中参数、返回值、栈帧如何变化。

## 3. ELF、链接和加载

层级：`L0 底层基础`

你需要掌握：

- ELF section 和 segment。
- symbol table。
- relocation。
- static linking 和 dynamic linking。
- loader。
- kernel image。
- linker script。

参考资料：

- 入门：CSAPP。
- 深入/黑皮书：Linkers and Loaders。
- 工具文档：binutils、readelf、objdump。

源码入口：

- `vmlinux.lds.S`
- `arch/x86/kernel/vmlinux.lds.S`
- `scripts/link-vmlinux.sh`

练习：

- 用 `readelf -h -S -l` 分析一个 ELF 文件。
- 阅读内核链接脚本，找出 text/data/bss 段。

## 4. 计算机体系结构

层级：`L0` 到 `L3`

你需要掌握：

- CPU pipeline。
- cache hierarchy。
- TLB。
- MMU。
- interrupt controller。
- DMA。
- NUMA。
- memory ordering。
- atomic instruction。

参考资料：

- 入门：Computer Organization and Design。
- 深入/黑皮书：Computer Architecture: A Quantitative Approach。
- 系统视角：CSAPP。

源码入口：

- `arch/x86/include/asm/`
- `arch/arm64/include/asm/`
- `include/linux/cache.h`
- `include/linux/numa.h`

练习：

- 解释 cache line false sharing。
- 用小程序观察顺序访问和随机访问的性能差异。

## 5. 并发、原子操作和内存屏障

层级：`L3 子系统深入`

你需要掌握：

- race condition。
- atomic operation。
- compare-and-swap。
- spinlock。
- mutex。
- semaphore。
- rwlock。
- seqlock。
- memory barrier。
- acquire/release。
- RCU 初步。

参考资料：

- 入门：OSTEP concurrency chapters。
- 深入/黑皮书：Is Parallel Programming Hard, And, If So, What Can You Do About It?。
- 深入/黑皮书：The Art of Multiprocessor Programming。

源码入口：

- `include/linux/spinlock.h`
- `include/linux/mutex.h`
- `include/linux/atomic/`
- `include/linux/rcupdate.h`
- `Documentation/memory-barriers.txt`

练习：

- 写一个多线程计数器，比较 mutex、atomic、spinlock。
- 阅读 `Documentation/memory-barriers.txt` 的前半部分并做笔记。

## 6. 调试和观察工具基础

层级：`L0` 到 `L2`

你需要掌握：

- gdb。
- objdump。
- readelf。
- strace。
- ltrace。
- perf。
- ftrace。
- printk。
- dmesg。
- QEMU。

参考资料：

- 入门：Linux Kernel Labs。
- 深入/黑皮书：Systems Performance。
- 工具书：BPF Performance Tools。

练习：

- 用 `strace` 跟踪一个简单程序的系统调用。
- 用 `perf top` 观察 CPU 热点。
- 用 QEMU 启动自编译内核。

## 7. Rust for Linux 预备知识

层级：`L4 现代内核工程`

你需要掌握：

- Rust 所有权和生命周期。
- `no_std`。
- unsafe。
- FFI。
- Pin。
- 内核中 Rust 的定位。

参考资料：

- 入门：The Rust Programming Language。
- 深入/黑皮书：Rust for Rustaceans。
- 内核资料：Rust for Linux 官方文档。

源码入口：

- `rust/`
- `samples/rust/`

练习：

- 编译启用 Rust 支持的内核。
- 阅读一个 Rust sample driver。

## 阶段验收

完成本阶段后，你应该能：

- 看懂内核常见宏和链表结构。
- 能读基础汇编和系统调用入口代码。
- 理解 ELF、链接脚本和内核镜像。
- 能解释 cache、TLB、MMU、中断和 DMA。
- 能使用基础调试工具观察程序和内核行为。

