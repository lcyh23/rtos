# 05 Linux 内存管理

内存管理是 Linux 最难也最核心的子系统之一。它连接 MMU、页表、进程地址空间、物理页分配、slab、页缓存、缺页异常、回收、NUMA、cgroup 和性能。

## 1. 虚拟地址空间和 VMA

层级：`L3`

你需要掌握：

- user virtual address space。
- kernel virtual address space。
- `mm_struct`。
- `vm_area_struct`。
- VMA 合并和拆分。
- `/proc/<pid>/maps`。

参考资料：

- 入门：OSTEP virtual memory。
- 深入/黑皮书：Understanding Linux Virtual Memory Manager。
- 系统书：Professional Linux Kernel Architecture。

源码入口：

- `include/linux/mm_types.h`
- `mm/mmap.c`
- `mm/vma.c`

练习：

- 用 `mmap` 创建不同类型映射，观察 VMA 变化。

## 2. 页表和地址转换

层级：`L3`

你需要掌握：

- page table levels。
- PGD/P4D/PUD/PMD/PTE。
- TLB。
- huge page。
- page table walk。
- user/kernel mapping。

参考资料：

- 入门：CSAPP。
- 深入/黑皮书：Intel SDM memory management chapters。
- Linux：Linux Kernel Labs memory labs。

源码入口：

- `arch/x86/include/asm/pgtable.h`
- `include/linux/pgtable.h`
- `mm/pagewalk.c`

练习：

- 手算虚拟地址拆分。
- 阅读 `/proc/<pid>/pagemap` 相关资料。

## 3. 缺页异常 page fault

层级：`L3`

你需要掌握：

- major/minor page fault。
- demand paging。
- copy-on-write。
- anonymous page。
- file-backed page。
- fault handler。

参考资料：

- 入门：OSTEP。
- 深入/黑皮书：Understanding the Linux Virtual Memory Manager。

源码入口：

- `arch/x86/mm/fault.c`
- `mm/memory.c`
- `mm/filemap.c`

练习：

- 用 perf 统计 page fault。
- 追踪一次匿名页 fault 和文件映射 fault。

## 4. 物理页分配：伙伴系统

层级：`L3`

你需要掌握：

- page frame。
- zone。
- node。
- order。
- buddy allocator。
- fragmentation。
- GFP flags。
- watermarks。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Professional Linux Kernel Architecture。

源码入口：

- `mm/page_alloc.c`
- `include/linux/mmzone.h`
- `include/linux/gfp.h`

练习：

- 阅读 `/proc/buddyinfo`。
- 观察不同压力下 buddy 状态变化。

## 5. slab/slub 分配器

层级：`L3`

你需要掌握：

- object cache。
- slab、slub、slob。
- kmalloc。
- kfree。
- cache coloring。
- per-cpu cache。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Understanding Linux Virtual Memory Manager。

源码入口：

- `mm/slub.c`
- `mm/slab_common.c`
- `include/linux/slab.h`

练习：

- 写内核模块使用 `kmalloc` 和 `kmem_cache_create`。

## 6. 页缓存 page cache

层级：`L3` 到 `L4`

你需要掌握：

- file-backed cache。
- address_space。
- folio。
- readahead。
- writeback。
- dirty page。
- page cache 和 buffer cache。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Professional Linux Kernel Architecture。

源码入口：

- `mm/filemap.c`
- `mm/readahead.c`
- `mm/page-writeback.c`
- `include/linux/pagemap.h`

练习：

- 用 `vmtouch` 或 `/proc/meminfo` 观察文件读写对 page cache 的影响。

## 7. 内存回收

层级：`L4`

你需要掌握：

- LRU。
- active/inactive list。
- kswapd。
- direct reclaim。
- shrinker。
- swap。
- OOM killer。
- memory pressure。

参考资料：

- 入门：Linux Kernel Development。
- 深入/黑皮书：Systems Performance。
- 内核文档：mm documentation。

源码入口：

- `mm/vmscan.c`
- `mm/oom_kill.c`
- `mm/swap.c`

练习：

- 制造内存压力，观察 kswapd、reclaim、OOM。

## 8. NUMA 和内存策略

层级：`L4`

你需要掌握：

- NUMA node。
- local/remote memory。
- memory policy。
- NUMA balancing。
- CPU affinity。

参考资料：

- 入门：Systems Performance。
- 深入/黑皮书：Computer Architecture: A Quantitative Approach。
- 工具：numactl documentation。

源码入口：

- `mm/mempolicy.c`
- `kernel/sched/fair.c`

练习：

- 用 `numactl` 绑定 CPU 和内存，观察性能差异。

## 9. cgroup memory

层级：`L4 现代内核工程`

你需要掌握：

- memory cgroup。
- limit。
- reclaim。
- OOM in cgroup。
- container memory。
- pressure stall information。

参考资料：

- 入门：cgroup v2 documentation。
- 深入：Container Security、Systems Performance。

源码入口：

- `mm/memcontrol.c`
- `kernel/cgroup/`

练习：

- 用 cgroup 限制进程内存，观察 OOM 行为。

## 10. 现代变化：folio、MGLRU、THP

层级：`L4` 到 `L5`

你需要掌握：

- folio 为什么出现。
- THP。
- Multi-Gen LRU。
- zswap/zram。
- memory tiering。

参考资料：

- 内核文档：mm docs。
- LWN articles。
- patch series discussion。

源码入口：

- `include/linux/folio.h`
- `mm/huge_memory.c`
- `mm/vmscan.c`

练习：

- 阅读一篇 folio 或 MGLRU 的 LWN 文章并总结。

## 阶段验收

完成本阶段后，你应该能：

- 解释进程虚拟地址空间和 VMA。
- 追踪一次 page fault。
- 理解 buddy 和 slab 的分工。
- 解释 page cache、writeback 和 reclaim。
- 能分析内存压力、OOM、cgroup memory 的基本行为。

