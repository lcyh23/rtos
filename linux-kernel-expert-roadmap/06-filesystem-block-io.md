# 06 文件系统、页缓存与块 IO

Linux 文件和 IO 子系统连接用户态文件 API、VFS、具体文件系统、页缓存、块层、设备驱动和存储硬件。读懂这一层，才能理解数据库、容器镜像、日志系统和 IO 性能问题。

## 1. VFS 抽象

层级：`L3`

你需要掌握：

- super_block。
- inode。
- dentry。
- file。
- address_space。
- file_operations。
- inode_operations。
- dentry_operations。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Understanding the Linux Kernel。
- 文件系统：Linux Kernel Labs filesystem labs。

源码入口：

- `include/linux/fs.h`
- `fs/open.c`
- `fs/read_write.c`
- `fs/namei.c`
- `fs/inode.c`
- `fs/dcache.c`

练习：

- 追踪 `open()` 的路径名解析过程。
- 解释 inode、dentry、file 的区别。

## 2. 路径名解析和 dcache

层级：`L3`

你需要掌握：

- path lookup。
- dentry cache。
- mount namespace。
- symlink。
- hard link。
- RCU path walk。

参考资料：

- 入门：The Linux Programming Interface。
- 深入：内核 path lookup 文档。
- 文章：LWN path lookup series。

源码入口：

- `fs/namei.c`
- `fs/namespace.c`
- `include/linux/dcache.h`

练习：

- 追踪一次打开软链接文件的路径。

## 3. read/write 和 page cache

层级：`L3`

你需要掌握：

- buffered IO。
- direct IO。
- page cache。
- readahead。
- dirty page。
- writeback。
- fsync。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Systems Performance。
- 源码：Professional Linux Kernel Architecture。

源码入口：

- `fs/read_write.c`
- `mm/filemap.c`
- `mm/readahead.c`
- `mm/page-writeback.c`

练习：

- 对比 buffered IO 和 O_DIRECT。
- 用 `strace`、`perf`、`iostat` 观察文件读写。

## 4. ext4 和日志文件系统

层级：`L3` 到 `L4`

你需要掌握：

- superblock。
- block group。
- inode table。
- extent。
- journal。
- metadata consistency。
- delayed allocation。

参考资料：

- 入门：Linux Kernel Development。
- 深入：ext4 kernel documentation。
- 文件系统：Design and Implementation of the FreeBSD Operating System 可作类比。

源码入口：

- `fs/ext4/`
- `fs/jbd2/`

练习：

- 用 `debugfs` 查看 ext4 文件系统结构。
- 阅读 ext4 创建文件的大致路径。

## 5. procfs、sysfs、debugfs、tmpfs

层级：`L2` 到 `L3`

你需要掌握：

- pseudo filesystem。
- 内核状态暴露。
- 设备模型。
- debug interface。
- memory-backed filesystem。

参考资料：

- 入门：Linux Device Drivers。
- 深入：Linux Kernel Labs。

源码入口：

- `fs/proc/`
- `fs/sysfs/`
- `fs/debugfs/`
- `mm/shmem.c`

练习：

- 写一个 debugfs 示例模块。
- 阅读 `/proc/meminfo` 的生成路径。

## 6. 块层 block layer

层级：`L4`

你需要掌握：

- bio。
- request。
- request queue。
- blk-mq。
- IO scheduler。
- merge。
- plug。
- completion。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Linux Device Drivers。
- 现代参考：blk-mq kernel docs。

源码入口：

- `block/`
- `include/linux/blkdev.h`
- `block/blk-mq.c`
- `block/bio.c`

练习：

- 用 `blktrace` 或 `bpftrace` 观察块 IO。

## 7. IO 调度和存储性能

层级：`L4`

你需要掌握：

- noop、deadline、cfq、bfq、mq-deadline。
- HDD 和 SSD 差异。
- queue depth。
- latency vs throughput。
- fsync cost。
- write amplification。

参考资料：

- 入门：Systems Performance。
- 深入：Linux block layer documentation。
- 存储：Database Internals 相关章节。

练习：

- 用 fio 测试顺序读写、随机读写、不同 queue depth。

## 8. overlayfs 和容器文件系统

层级：`L4 现代内核工程`

你需要掌握：

- union mount。
- lowerdir、upperdir、workdir。
- copy-up。
- whiteout。
- 容器镜像层。

参考资料：

- 入门：Docker storage driver docs。
- 深入：overlayfs kernel docs。

源码入口：

- `fs/overlayfs/`

练习：

- 手动挂载 overlayfs，观察 copy-up。

## 9. io_uring

层级：`L4 现代内核工程`

你需要掌握：

- submission queue。
- completion queue。
- SQPOLL。
- registered buffers。
- fixed files。
- async worker。
- 与 epoll/AIO 的差异。

参考资料：

- 入门：Lord of the io_uring。
- 深入：io_uring 官方文档、LWN articles。

源码入口：

- `io_uring/`

练习：

- 写一个 io_uring 文件读写程序。
- 对比 read/write、epoll、io_uring。

## 阶段验收

完成本阶段后，你应该能：

- 解释 VFS 的核心对象。
- 追踪 `open/read/write/fsync` 的大致路径。
- 理解 page cache、dirty page 和 writeback。
- 解释 ext4 journal 的意义。
- 用 fio/perf/bpftrace 分析 IO 性能。
- 了解 overlayfs 和 io_uring 的现代应用。

