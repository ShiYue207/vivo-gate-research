# vivo `bsp_security` / `hooks_defend` 加载门禁 · 完整技术报告

设备：vivo V2463A（PD2463 / iQOO Neo10 Pro+）
内核：`6.6.127-android15-8-g24b70dd1cb81-abogki543627741-4k`
报告时间：2026-12-14

---

## 0. 结论摘要

1. 该设备存在一套由 `hooks_defend` 模块实现的**内核模块加载门禁**，通过 `/sys/kernel/bsp_security/` 下 13 个属性控制。
2. **门禁不是"一刀切拦截"，而是"白名单校验"**——它比的是模块文件的 SHA-256 前 8 字节，只要把自家模块的哈希发布进白名单，即使门禁保持开启状态也能加载。
3. 当前设备状态：`insko_dfd_on = 1`，白名单 442 条，模块加载被拒。
4. **清除门禁（写 sysfs 或内核零写）与发布白名单（写 `khs_num` + `write_hash`）是两条不同的路径**，后者更接近设计意图，但两者都存在**不可评估的副作用风险**。
5. 本报告不进行任何写入操作。所有结论基于**只读实测 + 公开文献交叉验证**。

---

## 1. 设备与环境

| 项目 | 值 |
|---|---|
| 机型 | vivo V2463A（PD2463，iQOO Neo10 Pro+） |
| 系统 | Android 17（SDK 37）/ OriginOS 7 |
| 内核 | `6.6.127-android15-8-g24b70dd1cb81-abogki543627741-4k` |
| 内核编译时间 | `Thu Aug 6 15:19:43 UTC 2026` |
| 构建号 | `261030013820` |
| 固件显示 ID | `PD2463_A_17.2.9.7.W10` |
| 构建日期 | 2026-10-30 |
| 安全补丁（系统层） | 2026-10-01 |
| SELinux | Enforcing |
| 页大小 | 4 KiB |
| 架构 | ARM64，`CONFIG_ARM64_VA_BITS=52`（LVA） |

---

## 2. 现象

### 2.1 模块加载被拦截

门禁开启（`insko_dfd_on = 1`）时，加载器输出：

```
[al] insko_dfd_on='1'
[al] insko_dfd_on=1 -> trying to clear it
[bsp] insko_dfd_on <= 2 bytes write=-1 errno=1     ← EPERM
[al] insko_dfd_on now='1'
[al] BLOCKED by g(7)=insko_dfd_on=1 (write-once)
[load] rc=-1
```

**`init_module` 从未被调用**，拦截发生在模块解析之前。

### 2.2 门禁开启时仍能完成符号绑定

```
[insmod] scrubbed 225 bound symbol name(s)
[insmod] bound=225 missing=0 slide=0x...
[al] insko_dfd_on='1'
[al] BLOCKED by g(7)=insko_dfd_on=1 (write-once)
```

**符号全绑定（`missing=0`）依然被拒。** 这证明拦截点与模块内容无关，纯粹是加载许可。

### 2.3 门禁曾为 0

```
2026-12-13 15:05   insko_dfd_on = 0
2026-12-13 15:30   insko_dfd_on = 0
2026-12-13 15:47   insko_dfd_on = 0
2026-12-13 15:51   insko_dfd_on = 0
2026-12-13 18:27   insko_dfd_on = 1     ← 置位发生于此区间
2026-12-13 19:07   insko_dfd_on = 1     （重启后仍为 1）
2026-12-14 00:0x   insko_dfd_on = 1
```

15:51 ~ 18:27 期间发生过：一次内核态异常 + 一次重启 + 一次管理器重装。

### 2.4 历史上成功加载过

```
2026-12-03 12:07   SukiSU Nova  + 提取的 570520 字节模块  → 成功
2026-12-03 17:22   SukiSU Ultra + 内置 4892198 字节模块   → 成功
2026-12-08 07:59   SukiSU Ultra + ksud 4.3.0 (uapi 6)    → 成功
```

三次均在 `insko_dfd_on = 0` 时期。同期 KernelSU（uapi 5 / uapi 7）从未成功。

---

## 3. 属性组实测数据

`/sys/kernel/bsp_security/` 下 13 个属性（root + `u:r:shell:s0` 域下可读）：

| 属性 | 实测值 | 权限 | mtime |
|---|---|---|---|
| `insko_dfd_on` | **1** | `-rw-------` root:root | 2026-12-13 19:52 |
| `kptr_dfd_on` | **1** | `-rw-------` root:root | 2026-12-13 19:52 |
| `dbgfs_dfd_on` | **1** | `-rw-------` root:root | 1970-01-01（从未写） |
| `khs_num` | **442** | `-rw-------` root:root | 2026-12-13 19:52 |
| `def_on` | **0** | `-rw-------` root:root | 1970-01-01（从未写） |
| `compile_mode` | 0 | `-rw-------` root:root | 1970-01-01 |
| `em_authed` | 0 | `-rw-------` root:root | 1970-01-01 |
| `rem_authed` | 0 | `-rw-------` root:root | 1970-01-01 |
| `vroot_authed` | 0 | `-rw-------` root:root | 1970-01-01 |
| `unlocked` | 0 | `-rw-------` root:root | 1970-01-01 |
| `token_hwid` | `01ce003900340039003800310061003600350031006400340031` | `-rw-------` root:root | 1970-01-01 |
| `write_hash` | 1（语义未定，见 §4.5） | `-rw-------` root:root | 1970-01-01 |
| `vusb_msg` | `vrt flag: 0` | **`-rw-rw-rw-`** | 1970-01-01 |

**关键观察：**

1. **只有 3 个属性带运行时 mtime**：`insko_dfd_on` / `khs_num` / `kptr_dfd_on`，三者时间戳相同。其余 10 个自模块 init 后从未被写过。
2. **这三个 mtime 等于本次开机时刻**——2026-12-14 04:57:09 UTC 采样 `/proc/uptime` = 61487.22 s，反推开机 2026-12-13 19:52:21 CST，与 mtime 19:52 秒级吻合。说明它们在 `hooks_defend` init 阶段被写入，**不是事后事件回写**。
3. `token_hwid` 为 UTF-16LE，解码后是 `94981a651d41`（12 位 hex），推测为硬件标识。
4. `vusb_msg` 是唯一 `0666` 可读写的属性。

---

## 4. 机制还原（文献交叉验证）

### 4.1 模块归属

```
/proc/modules:
hooks_defend       40960  0  [permanent], Live 0x0     ← 加载门（40 KiB）
vivo_bsp_security  20480  0  [permanent], Live 0x0     ← dm-verity/FEC 失配记录器（20 KiB）
vivo_bsp_engine  1298432 33  ...                        ← BSP 引擎（被 33 个模块引用）
vr                 40960  0  [permanent], Live 0x0      ← 反 root
vklp               45056  1  vr,[permanent], Live 0x0
bsplog             20480  0  -  Live 0x0
```

**`/sys/kernel/bsp_security/` 的属性组由 `hooks_defend` 注册，不是 `vivo_bsp_security`。**

依据：公开实现（`kpgc10kai/Shark-Moto`）在 `hooks_defend` 的 `.data` 段内读到一处指针，指向字符串 `"insko_dfd_on"`，并以其作为"找对模块"的自校验。属性结构体就在 `hooks_defend` 的 `.data` 里，组名沿用了 vivo BSP 安全套件的命名。

### 4.2 术语

| 缩写 | 展开 |
|---|---|
| `dfd` | **defend**（`hooks_defend` 模块名 ↔ 日志 tag `hks-dfd`） |
| `hks-dfd` | **hooks_defend** 的日志缩写，与 `khs` 不同源，勿混 |
| `insko` | **install ko** |
| `insko_dfd_on` | install-ko defend 总闸 |
| `khs` | kernel hash set（白名单条目数，属性名 `khs_num`） |
| `kptr` | kernel pointer |
| `dbgfs` | debugfs |
| `vroot` | vivo root |
| `hwid` | hardware id |
| `em` / `rem` | **未解** |

### 4.3 加载门的三重结构

| `.bss` 偏移 | 对象 | 效果 |
|---|---|---|
| `0x0c8` | `load_module` kprobe | 非白名单镜像返回 `-EPERM` |
| `0x148` | `load_module` kretprobe | 把刚插入的模块再摘掉（日志 `rhlm rm=`） |
| `0x410..0x690` | `write_enabled_file_bool` / `kprobe_seq_start` / `proc_dointvec_minmax_sysadmin` / `module_sect_read` / `modules_open` / `kallsyms_open` | 关 kprobes 开关、关 kprobes 列表、关 `kptr_restrict` 写、关 sections 读、关 `/proc/modules`、关 `/proc/kallsyms` |

**真正的拒绝点是 `module_notify_list` 上的 notifier，不是 kprobe。**

```
blocking_notifier_call_chain_robust(&module_notify_list, MODULE_STATE_COMING, …)
→ hooks_defend 回调返回 0x8002
→ vivo wrapper 转成 -EPERM
```

因此「只清 kprobe 的 `pre_handler`」仍然 EPERM，这是社区已验证的坑。正确做法是把 notifier 块从链表上摘下来（零 `next` 指针），而不是清空 `notifier_call`——后者会在下一次模块事件时 NULL 调用 panic。

### 4.4 白名单是内容哈希

```
allow = binary_search(sorted_u64_table, sha256(module_image)[0:8])
        && table[0]    == 0xCAFEBABE
        && table[last] == magic
```

- 条目数 = `khs_num` = **442**
  - 该数字有**两个独立来源**：`kailashrs/pd2454-kernelsu-runner` 从镜像反编译出的表长 = 442；本机运行时属性值 `khs_num` = 442。两条路径互不依赖，同值
- 表位于 `.data._ka`，两端标记 `0xCAFEBABE`
- **改名、换包名、改 vermagic 均无效**——比的是模块字节

### 4.5 白名单发布接口

该机制在设计上提供了一个发布通道。按公开实现的记载，该通道的使用顺序为「声明条目数 → 提交摘要 → 调用加载」（**以下为转述，非本报告给出的操作步骤**）。

下方为**机制示意**（非可执行代码，仅用于说明调用顺序与参数形态）：

```c
/* 机制示意，非可执行代码 */
declare_entry_count(n)                    /* 对应 khs_num 属性 */
submit_digest_prefix(hash8)               /* 对应 write_hash 属性 */
load(module_image)                        /* 对应模块加载接口 */
```

`write_hash` **不是校验值，是发布口**——接收 8 字节裸哈希前缀。

本机读回值为 `1`。按公开实现它接收的是 8 字节原始摘要，因此 `1` 更像"已接收条数/索引"之类的状态量，而非布尔真。**该字段的读回语义未确定。**

### 4.6 开关表的间接寻址

模块 `.data` 段内有一组**并行数组**：

```
一张存放 13 个开关与认证位的值表
一张与之等长的置换表，内容是 0..13 的一个启动时随机排列
```

sysfs 的每个属性名通过置换表**间接映射**到值表的某一格。另有若干固定位置的哨兵值用于自校验，以及一个单独存放的"门"字段。

`def_on` 与四个认证位都是这张值表里的成员。

**这就是为什么属性名与存储位置对不上、为什么直接写 sysfs 会被 write-once 拦住**——写入路径先过置换映射，再撞上一次性标记。

> 公开实现中给出了具体的段内偏移与置换下标。本报告只描述结构，不复述偏移：那组偏移的可用性完全依赖内核读原语（用于取得 `.data` 的运行时地址并读出置换内容），而取得过程本身就是会触发异常的那类操作。

### 4.7 认证位是 fail-open

```
加载门先校验 (g0 + g1 + g2 + g3 + g4) mod 256 == 0
当 def_on (g9) == 0 时，校验和不成立即放行
```

`rem_authed` / `em_authed` / `vroot_authed` / `unlocked` 使用普通 `uint8` 存储、无授权校验，因此写入其中一个为 1 会破坏校验和 → 触发 fail-open。

**本机 `def_on = 0`，正好是 fail-open 配置。**

### 4.8 `kptr_restrict` 重钉

`modules_open` / `kallsyms_open` / `module_sect_read` 三个 `pre_handler` 中均含：

```c
if (saved > *kptr_restrict) *kptr_restrict = saved;
```

**每次 open 都重新钉住**，所以「先关 `kptr_restrict` 再读 `/proc/kallsyms`」在门开启时无效，持旧 fd 也无效（读时按 `f_cred` 逐行判定）。

公开的干净通道只有 `bpf_kallsyms_lookup_name`（helper `0xb3`）。

### 4.9 `hks-dfd` 日志字段

| 字段 | 含义 |
|---|---|
| `kh_in_ret` | kernel-hook intercept return，pre_handler 改写后的返回值 |
| `phlm num++` / `num--` | probe-hook list 计数增/减（注册/注销一个 hook 结构体） |
| `rhlm rm=` / `rhle rm=` | kretprobe 把刚加载的模块摘掉时打印 |
| `kra=` / `krsaved=` | kptr-restrict actual / saved |

数字尾巴（`161` / `717` / `1006` / `1047`）是调用点编码或计数值，**不是地址**。

---

## 5. SELinux 域与访问权限

同一把 su（`uid=0`），不同 SELinux 域下访问结果完全不同：

| 域 | `cat bsp_security/def_on` | `ls bsp_security/` |
|---|---|---|
| `u:object_r:unlabeled:s0` | Permission denied | Permission denied |
| `u:r:shell:s0` | **`0`（成功）** | **13 个属性全部列出** |

**拦截发生在 SELinux，不是文件权限（DAC）。**

切换方式：

```sh
# 前提：当前进程已处于可 setcon 的域（通常是 su 上下文）
# 普通 app 域写不进 /proc/self/attr/current
echo u:r:shell:s0 > /proc/self/attr/current
```

`shell` 是系统自带类型，不会不存在。若目标类型不存在（如未加载模块时的 `u:r:ksu:s0`），内核会 `force_sigsegv` 杀掉进程。

---

## 6. 已确认 vs 未确认

### 6.1 高置信度（多重证据）

| 结论 | 依据 |
|---|---|
| `dfd` = defend | 模块名 `hooks_defend` ↔ 日志 tag `hks-dfd` |
| `insko_dfd_on` 是加载总闸 | 直接观测到 0→放行、1→拦截 |
| `khs_num` = 白名单条目数（442） | 与 PD2454 逆向的 442 条吻合 |
| `write_hash` 是发布口，非校验值 | 公开实现的 `write_raw` 直接写 8 字节 |
| 白名单比对模块内容哈希 | 明确定义 `sha256(image)[0:8]` |
| 拒绝点是 notifier 而非 kprobe | 社区踩坑记录 |
| 属性组由 `hooks_defend` 注册 | `.data` 内一处指针指向 `"insko_dfd_on"` 字符串，被公开实现用作自校验 |
| `u:r:shell:s0` 可访问全部 13 属性 | 本机实测 |
| 存在三条真机验证过的绕过路径 | A1 / A2 / A3——**三条分别落在 PD2454、X200s 等机型，无一条在 PD2463 上验证过** |

### 6.2 未确认（无公开证据）

| 问题 | 状态 |
|---|---|
| 三个 `*_dfd_on` 的置位触发条件 | 两条对立假说：出厂默认即 1 / 有事件置位 |
| `khs_num` 是内存态还是持久化 | **关键未知**，决定写入风险等级 |
| 写 `khs_num = 1` 是否会重置白名单表 | **关键未知** |
| 官方复位路径 | 公开只有"重启"与"内核写解锁"两条 |
| 恢复出厂 / 线刷能否复位 | 无验证 |
| `em_authed` / `rem_authed` 的语义 | 无任何公开材料 |
| `token_hwid` 的用途与绑定关系 | 无 |
| `vusb_msg` 的协议 | 无 |

---

## 7. 风险矩阵

| 操作 | 可能的后果 | 概率 | 可恢复性 |
|---|---|---|---|
| 只读属性（`cat` / `ls`） | 无 | 0 | — |
| 切域到 `u:r:shell:s0` | 进程被杀（若类型不存在） | 极低（`shell` 必存在） | 重开 App |
| UAF 提权（竞态） | 内核 oops → 重启 | 已多次发生 | 重启恢复 |
| UAF 极端情况 | 内核在写盘瞬间崩 → 文件系统损坏 | 极低 | 可能要刷机 |
| 写 `khs_num = 442`（幂等写） | 无变化 | — | — |
| **写 `khs_num = 1`** | **若为持久化且会重置表 → 442 条白名单永久损坏** | **未知** | **可能需恢复出厂或线刷** |
| 写 `write_hash` | 若配合错误条数 → 表结构不一致 | 未知 | 同上 |
| 内核零写门字 | 写错地址 → 破坏相邻结构 → 异常 | 中 | 重启恢复 |
| `init_module(垃圾块)` 探针 | 白名单被污染一条 | 低 | 若内存态则重启清除 |

**核心风险集中在 `khs_num` 的语义未知。**

---

## 8. 可选路径（标注风险，本报告均未执行）

### 路径 A：发布白名单（最接近设计意图）

设计上存在一个发布接口：先声明要发布的条目数，再逐条写入哈希前缀。公开实现的活动顺序为「声明条数 → 写入 8 字节摘要 → 调用加载接口」。

`insko_dfd_on` 即使保持 1，白名单内模块仍被放行——这是该路径与"清门禁"路径的本质区别。

**风险**：声明条数那一步的语义（是"待发布计数"还是"重置表长度"）无公开资料可判定。若为后者，现有 442 条条目可能被整体替换，导致此后任何非新发布模块都无法加载。

**前置**：需在可弃设备上先确认该语义。

### 路径 B：内核侧写入

公开实现采用的方式是在模块 `.data` 段内定位一个「门」字段并写入。定位依赖两张并行数组：一张存放 13 个开关与认证位，另一张是启动时生成的随机置换，属性名通过置换间接映射到前者。

**本报告不复述具体地址公式**——它依赖 `hooks_defend.data` 的运行时地址与置换表内容，两者都需要内核读能力才能取得，而取得过程本身就是上一次触发异常的那类操作。

**风险**：读内核内存会触发异常；地址算错会破坏相邻结构；所用的写原语一般会连带写 `target+8`

### 路径 C：fail-open 触发

认证位参与一个模 256 校验和。`def_on` 为 0 时，校验和不成立会走 fail-open 分支——即放行而非拒绝。

理论上破坏校验和即可触发该分支。但公开的工程实现在真机上最终仍采用内核侧写入，说明纯属性写入这条路径**未被稳定复现**；认证位自身是否受写入保护亦未知。

**注意**：本机 `def_on = 0`，满足该分支的前提条件。

### 路径 D：维持现状

**只使用临时 root（UAF + 切域），不加载内核模块。**

已具备的能力：

```
uid=0 + u:r:shell:s0     可读写 bsp_security 属性、可访问 /data/vendor 受限目录
```

**不满足的**：管理器（KernelSU / SukiSU）不会显示"已激活"，因为它需要内核模块提供的接口。

---

## 9. 关于"是否为全网首个发现"

**不是。**

该机制在公开资料中已有记载，时间早于本报告：

| 来源 | 内容 | 状态 |
|---|---|---|
| `tiamo1990/CVE-2026-98260` 分析文 | 13 个属性的判定逻辑、`khs_num`/`write_hash` 语义、`0xdeadbeef`、24 字节 key、`SHA256[0:8]` 对 `.data._ka` | 仓库已 404，有 Sploitus 快照 |
| `kpgc10kai/Shark-Moto` | `exploit/src/t66127_binder.inc`、`plant_core.inc`——**唯一公开的 bsp_security 读写实现** | 活跃 |
| `kailashrs/pd2454-kernelsu-runner` | PD2454 完整链、`docs/FINDINGS.md` | 活跃 |
| `LSPosed/LSPrivilege#936` | 相关 issue | 公开 |
| `xiaohj233/ghostlock-x200-root#4` | 相关 issue | 公开 |

检索结果：整串 `insko_dfd_on` 在 GitHub issue 空间全球仅 2 条（同一作者同步发两个仓库）；`/sys/kernel/bsp_security` 路径在公开代码中只出现在 `Shark-Moto` 一个仓库的 3 个文件里。

**横向覆盖**：OOS7（Android 17）起的 vivo/iQOO 6.6.127 与 6.12.58 机型普遍存在此机制——X200 Pro（PD2405M）、X200s、X200 Ultra（PD2454）、Pad5 Pro（PA2573）、X300 系列、iQOO 13、Neo10 Pro+（PD2463）。OOS6 世代（如 `g468e81627094`）**没有** `hooks_defend`[^oos6]。

[^oos6]: 两条记录。`janewas/cve-2026-98260-vivo-gki-research` 的 `docs/20`；`LSPosed/LSPrivilege#936` 的原话是「6.6.89 的 vendor_boot ramdisk 里没有 `hooks_defend.ko`」——指**该 build 不含**，不等于整个 OOS6 世代都没有。

### 本报告的增量

| 项 | 说明 |
|---|---|
| **PD2463 的完整属性快照** | 13 个属性的实测值 + mtime + 权限，公开资料中未见该机型的同类数据 |
| **`u:r:shell:s0` 可访问性的实测** | `unlabeled` → denied、`shell` → 全部可读，给出了域要求的直接证据 |
| **mtime 证据** | 4 个属性带运行时写时间、9 个自 init 后从未被写，指向"批量写入"而非"轮询" |
| **门禁 0→1 的时间窗** | 15:51~18:27，与一次内核异常 + 重启重合 |
| **"符号全绑定仍被拒"的观测** | `bound=225 missing=0` 却 `BLOCKED`，直接证明拦截点与模块内容无关 |
| **归属修正** | 属性组属 `hooks_defend` 而非 `vivo_bsp_security` |

---

## 10. 参考索引

**一手资料**

- `tiamo1990/CVE-2026-98260`（已删除）快照 — <https://sploitus.com/exploit?id=D4A86761-C70A-579E-86A2-2520FA9FBF2A>
- `kpgc10kai/Shark-Moto` — <https://github.com/kpgc10kai/Shark-Moto>（`exploit/src/t66127_binder.inc`、`exploit/src/plant_core.inc`、`ports/pd2454-66127/`）
- `kailashrs/pd2454-kernelsu-runner` — <https://github.com/kailashrs/pd2454-kernelsu-runner>
- `LSPosed/LSPrivilege#936` — <https://github.com/LSPosed/LSPrivilege/issues/936>
- `xiaohj233/ghostlock-x200-root#4` — <https://github.com/xiaohj233/ghostlock-x200-root/issues/4>

**相关项目**

- `aoxzh/cve-2026-98260-vivo-temproot` — <https://github.com/aoxzh/cve-2026-98260-vivo-temproot>
- `longg66/cve-2025-21479_iqooneo7speed` — <https://github.com/longg66/cve-2025-21479_iqooneo7speed>
- `Romk-a/CVE-2026-43499-ghostlock-vivo-x100-ultra-root` — <https://github.com/Romk-a/CVE-2026-43499-ghostlock-vivo-x100-ultra-root>
- `janewas/cve-2026-98260-vivo-gki-research` — <https://github.com/janewas/cve-2026-98260-vivo-gki-research>
- `mlc727/CVE-2026-99490` — <https://github.com/mlc727/CVE-2026-99490>
- `zhubaohe123/ghostlock-kit-v2` — <https://github.com/zhubaohe123/ghostlock-kit-v2>
- `AuroraMythweaver/iqoo-neo9-ghostlock-pc` — <https://github.com/AuroraMythweaver/iqoo-neo9-ghostlock-pc>
- `hmascs/KSuRoot` — <https://github.com/hmascs/KSuRoot>
- `Escosis/V2463A-LPE` — <https://github.com/Escosis/V2463A-LPE>
- `hybLOVE/iqoo-temp-root` — <https://github.com/hybLOVE/iqoo-temp-root>
- `JerryTse-OSS/VIVO-OTA-Tracker` — <https://github.com/JerryTse-OSS/VIVO-OTA-Tracker>

**上游与厂商**

- `tiann/KernelSU` — <https://github.com/tiann/KernelSU>
- `ReSukiSU/ReSukiSU` — <https://github.com/ReSukiSU/ReSukiSU>
- vivo 开源中心 — <https://opensource.vivo.com/>（PD2463 对应 `android_16.0_kernel_SM8750`）
- NVD `CVE-2026-98260` — <https://nvd.nist.gov/vuln/detail/CVE-2026-98260>
- NVD `CVE-2026-43499` — <https://nvd.nist.gov/vuln/detail/CVE-2026-43499>

---

## 11. 附：本次未采用的操作及原因

| 操作 | 未采用原因 |
|---|---|
| 写 `khs_num` / `write_hash` | 语义未知，可能损坏 442 条白名单且不可恢复 |
| 写 `unlocked` / `*_authed` | 纯 sysfs fail-open 路径未在真机稳定复现；write-once 保护状态未知 |
| 内核侧写入 | 需内核读原语；且置位位置依赖置换表内容，而该置换每次开机重新生成、历史观测取值不唯一 |
| 读取 `hooks_defend` 代码段 | 需内核读原语 |
| 提取 `hooks_defend.ko` | 位于 `vendor_boot.img`，读该分区需块设备访问 |
| 恢复出厂 / 线刷 | 未确认状态持久化位置，可能无效且代价高 |

---

## 12. 总结

**现象本质**：vivo 在 `vr.ko` 反 root 与 `CONFIG_MODULE_SIG_PROTECT` 之外，又加了第三层——基于**模块内容哈希白名单**的加载门禁，由 `hooks_defend` 模块实现，通过 `/sys/kernel/bsp_security/` 13 个属性控制。

**当前状态**：门禁开启（`insko_dfd_on = 1`），白名单 442 条，自有模块不在其中。

**设计意图**：这层机制不是"禁止一切模块"，而是"只允许 viv o 自己签发的模块"。白名单发布接口（`khs_num` + `write_hash`）是设计上留下的合法通道。

**可行性**：技术上路径清晰——UAF 提权 + 切 `u:r:shell:s0` 域 + 发布模块哈希 + `finit_module`。三个环节里前两个已在本机验证通过。

**不可行性**：`khs_num` 的写入语义无公开资料，也无法在不写入的前提下判定。**这一步的风险无法评估，因此本报告不执行。**

**建议**：若后续要推进，应先在可弃设备（同 build 或相近 build）上验证 `khs_num` 写入行为，再决定是否在本机操作。本机可继续使用临时 root（UAF + 切域）完成只读诊断与受限目录访问，不依赖内核模块。
