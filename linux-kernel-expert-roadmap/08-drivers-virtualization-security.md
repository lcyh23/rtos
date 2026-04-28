# 08 驱动、虚拟化、容器与安全

内核专家不仅要懂调度、内存和网络，还要理解设备驱动如何和硬件交互，虚拟化如何实现，容器如何依赖 namespace/cgroup，以及安全框架如何保护系统边界。

## 1. 内核模块

层级：`L2`

你需要掌握：

- module init/exit。
- symbol export。
- module parameters。
- printk。
- taint。
- out-of-tree module。

参考资料：

- 入门：Linux Device Drivers。
- 深入：Linux Kernel Programming。
- 实验：Linux Kernel Labs modules。

源码入口：

- `kernel/module/`
- `include/linux/module.h`
- `samples/`

练习：

- 写 hello kernel module。
- 添加 module parameter。

## 2. 字符设备驱动

层级：`L3`

你需要掌握：

- major/minor。
- cdev。
- file_operations。
- ioctl。
- copy_to_user/copy_from_user。
- blocking read。
- poll。

参考资料：

- 入门：Linux Device Drivers。
- 深入：Linux Kernel Programming。

源码入口：

- `drivers/char/`
- `include/linux/cdev.h`
- `include/linux/fs.h`

练习：

- 写一个简单字符设备，支持 read/write/ioctl。

## 3. 设备模型

层级：`L3`

你需要掌握：

- device。
- driver。
- bus。
- class。
- sysfs。
- udev。
- probe/remove。
- device tree。

参考资料：

- 入门：Linux Device Drivers。
- 深入：Linux Device Model documentation。

源码入口：

- `drivers/base/`
- `include/linux/device.h`
- `drivers/of/`

练习：

- 阅读一个 platform driver。
- 观察 `/sys/devices` 和 `/sys/class`。

## 4. PCI、USB、块设备和网络设备

层级：`L3` 到 `L4`

你需要掌握：

- PCI probe。
- DMA。
- interrupt。
- MMIO。
- block device driver。
- net_device。
- NAPI。

参考资料：

- 入门：Linux Device Drivers。
- 深入：PCI/USB kernel docs。
- 网络：Understanding Linux Network Internals。

源码入口：

- `drivers/pci/`
- `drivers/usb/`
- `drivers/block/`
- `drivers/net/`
- `include/linux/netdevice.h`

练习：

- 阅读一个简单网卡驱动的 probe 和 transmit 路径。

## 5. KVM 和虚拟化

层级：`L4`

你需要掌握：

- hardware virtualization。
- VM exit/entry。
- KVM。
- QEMU。
- virtio。
- vhost。
- nested virtualization。

参考资料：

- 入门：KVM documentation。
- 深入：Systems Performance、QEMU/KVM internals articles。
- 课程：MIT 6.S081 virtual machines materials。

源码入口：

- `virt/kvm/`
- `arch/x86/kvm/`
- `drivers/virtio/`
- `drivers/vhost/`

练习：

- 启动 KVM 虚拟机，观察 KVM 模块和 virtio 设备。

## 6. namespace

层级：`L4 现代内核工程`

你需要掌握：

- pid namespace。
- mount namespace。
- network namespace。
- user namespace。
- uts/ipc/cgroup namespace。
- `clone` flags。
- container isolation。

参考资料：

- 入门：The Linux Programming Interface。
- 深入：Container Security。
- 实验：man namespaces、unshare。

源码入口：

- `kernel/nsproxy.c`
- `kernel/pid_namespace.c`
- `fs/namespace.c`
- `net/core/net_namespace.c`
- `kernel/user_namespace.c`

练习：

- 用 `unshare` 手动创建简易容器。

## 7. cgroup

层级：`L4`

你需要掌握：

- cgroup v1 vs v2。
- cpu controller。
- memory controller。
- io controller。
- pids controller。
- pressure stall information。
- systemd cgroup。

参考资料：

- 入门：cgroup v2 documentation。
- 深入：Container Security、Systems Performance。

源码入口：

- `kernel/cgroup/`
- `kernel/sched/core.c`
- `mm/memcontrol.c`
- `block/blk-cgroup.c`

练习：

- 手动创建 cgroup 限制 CPU 和内存。

## 8. LSM、SELinux、AppArmor

层级：`L4`

你需要掌握：

- Linux Security Module。
- hook。
- credential。
- capability。
- SELinux policy。
- AppArmor profile。
- Landlock。

参考资料：

- 入门：Linux security module docs。
- 深入：SELinux Notebook。
- 安全：Linux Kernel Programming。

源码入口：

- `security/`
- `security/selinux/`
- `security/apparmor/`
- `security/landlock/`
- `include/linux/lsm_hook_defs.h`

练习：

- 阅读 file open 相关 LSM hook。
- 写一个 Landlock 示例。

## 9. seccomp 和系统调用沙箱

层级：`L4`

你需要掌握：

- seccomp strict mode。
- seccomp BPF。
- syscall filter。
- container sandbox。
- browser sandbox。

参考资料：

- 入门：man seccomp。
- 深入：Container Security。

源码入口：

- `kernel/seccomp.c`

练习：

- 写一个程序禁止自身调用 `execve`。

## 10. 内核漏洞和防护

层级：`L4` 到 `L5`

你需要掌握：

- use-after-free。
- double free。
- race。
- integer overflow。
- TOCTOU。
- KASLR。
- SMEP/SMAP。
- KASAN、KMSAN、KCSAN。
- fuzzing。

参考资料：

- 入门：Linux kernel security docs。
- 深入：A Guide to Kernel Exploitation。
- 工具：syzkaller documentation。

源码入口：

- `lib/Kconfig.kasan`
- `kernel/kcsan/`
- `tools/testing/`

练习：

- 启用 KASAN 编译内核。
- 运行简单 syzkaller 示例或阅读 syzbot 报告。

## 阶段验收

完成本阶段后，你应该能：

- 写基本内核模块和字符设备。
- 理解 Linux 设备模型和驱动 probe。
- 解释 KVM、virtio、namespace、cgroup 的基本机制。
- 理解 LSM、capability、seccomp 的安全边界。
- 知道常见内核漏洞类型和调试工具。

