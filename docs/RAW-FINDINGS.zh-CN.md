# vivo 内核模块加载门禁机制 · 完整技术分析报告

> 供外部查证使用。本文所有数据均来自设备实测，事实与推断已明确标注。

---

## 一、设备与环境

| 项目 | 值 |
|---|---|
| 机型 | vivo V2463A（PD2463） |
| 系统 | Android 17（SDK 37）/ OriginOS |
| 内核 | `6.6.127-android15-8-g24b70dd1cb81-abogki543627741-4k` |
| 构建号 | `261030013820` |
| 固件显示 ID | `PD2463_A_17.2.9.7.W10` |
| 构建日期 | 2026-10-30 |
| 安全补丁（系统层） | 2026-10-01 |
| SELinux | Enforcing |
| 页大小 | 4 KiB |
| 页表 | ARM64 |

---

## 二、核心现象

内核中存在一组厂商安全开关，位于 sysfs：

```
/sys/kernel/bsp_security/
```

当前状态（全部由 root 读取，实测值）：

| 属性 | 值 | 备注 |
|---|---|---|
| `insko_dfd_on` | **1** | 模块加载限制（开启） |
| `kptr_dfd_on` | **1** | 内核地址泄露限制（开启） |
| `dbgfs_dfd_on` | **1** | debugfs 限制（开启） |
| `def_on` | **0** | **默认值 = 0** |
| `khs_num` | **442** | 数值型 |
| `compile_mode` | 0 | |
| `em_authed` | 0 | 认证位 |
| `rem_authed` | 0 | 认证位 |
| `vroot_authed` | 0 | 认证位 |
| `unlocked` | 0 | 解锁状态 |
| `token_hwid` | `01ce003900340039003800310061003600350031006400340031` | UTF-16LE，解出 `94981a651d41`（12 位 hex） |
| `write_hash` | 1 | |
| `vusb_msg` | `vrt flag: 0` | 字符串 |

三者的文件修改时间**完全相同**（2026-12-13 19:52）。

~~当时的推断是「同一次批量写入」。~~ **该推断已作废**：2026-12-14 04:57:09 UTC 采样 `/proc/uptime` 得 61487.22 s，反推开机时刻为 2026-12-13 19:52:21 CST，与 mtime 秒级吻合。这三个属性是 `hooks_defend` **init 阶段**写入的，不是任何事后事件。其余 10 个属性停留在 kernfs 默认值（1970 纪元，即"从未被写过"本身，不是任何 init 时刻）。

---

## 三、模块加载被拦截的表现

调用内核模块加载接口时，加载器输出：

**限制开启时（`insko_dfd_on = 1`）：**

```
[al] insko_dfd_on='1'
[al] insko_dfd_on=1 -> trying to clear it
[bsp] insko_dfd_on <= 2 bytes write=-1 errno=1     ← EPERM
[al] insko_dfd_on now='1'
[al] BLOCKED by g(7)=insko_dfd_on=1 (write-once)
[load] rc=-1
```

**关键：`init_module` 从未被调用。** 拦截发生在模块解析之前。

**限制关闭时（曾观测到 `insko_dfd_on = 0`）：**

```
[al] insko_dfd_on='0'
[al] calling init_module len=<n>
[al] init_module rc=-1 errno=2                     ← ENOENT（符号解析失败）
```

即：`0` 时放行到模块解析阶段，`1` 时直接拒绝。

---

## 四、创建这组属性的模块

```
/proc/modules (2026-12-14 复核后)：
bsplog              20480  0  -              Live
vr                 40960  0  [permanent]    Live      ← 初记 36864，已更正
vivo_bsp_engine   1298432 33  deps…         Live
vklp               45056  1  vr,[permanent] Live      ← 初版遗漏
hooks_defend       40960  0  [permanent]    Live
vivo_bsp_security  20480  0  [permanent]    Live
```

> `vr` 在同一 `uname -r` 下尺寸由 36864 变为 40960，且新增 `vklp`。可能是 A/B slot 切换、静默模块更新或崩溃后回滚所致。本报告未记录当时的 `ro.boot.slot_suffix`，因此无法确认两次观测是否来自同一份 vendor 镜像——这一项会影响「数据来自同一 build」的可复现性声明。

`vivo_bsp_security` 元信息：

```
coresize     20480
initsize     0          （init 段已释放）
initstate    live
refcnt       0
taint        （空）
holders/     （空目录，无依赖）
```

**该模块 20 KiB，`[permanent]`（无 exit 函数，`rmmod` 返回 EBUSY）。**

模块文件位置：`/vendor/lib/modules`、`/vendor_dlkm/lib/modules`、`/system/lib/modules` 三个目录下均**不存在**对应的 `.ko`。推测打包在 `vendor_boot.img` 的 ramdisk 中。

已获取其 build-id（`/sys/module/vivo_bsp_security/notes/.note.gnu.build-id` 有内容）。

---

## 五、厂商 hook 框架的日志特征

内核日志中反复出现：

```
hks-dfd: kh_in_ret=1, 161
hks-dfd: phmdop num++, kra=2, krsaved=2, 717
hks-dfd: phlm num++=1006
hks-dfd: rhlm rm=1047
```

字段推测（未证实）：

- `kh_in_ret` — kernel hook intercept return
- `phmdop` — 与 module operation 相关
- `krsaved=2` — 状态已保存
- `phlm` / `rhk` — hook 列表管理

`hks-dfd` 与 `bsp_security` 的命名同为 `dfd`，推测属同一防护体系。

---

## 六、关键实验记录

### 6.1 门禁曾为 0，被某事件置为 1

```
2026-12-13 15:05   insko_dfd_on = 0
2026-12-13 15:30   insko_dfd_on = 0
2026-12-13 15:47   insko_dfd_on = 0
2026-12-13 15:51   insko_dfd_on = 0
2026-12-13 18:27   insko_dfd_on = 1     ← 置位发生在此区间
2026-12-13 19:07   insko_dfd_on = 1     （重启后仍为 1）
2026-12-13 19:49   insko_dfd_on = 1
2026-12-14 00:0x   insko_dfd_on = 1
```

**15:51 ~ 18:27 期间发生过：一次内核态崩溃 + 一次设备重启 + 一次 KernelSU 管理器重装。**

### 6.2 内核写入后门禁未变

同一轮操作中：

```
③ kread_g7    FOUND mod=0xffffffdad7c5de00
              ZERO_TARGET=0xffffffdad7c5d850
④ 零写        [+] s2 zero OK                ← 写入返回成功
⑤ 加载        [al] insko_dfd_on='1'         ← 但读回仍是 1
              BLOCKED
```

~~此后三个属性 mtime 同时更新，`khs_num` 从 1 恢复为 442，推测存在实时回写机制。~~

**该推断已作废**（mtime 实为开机时刻，见 §一）。

收窄后的结论：**写入调用返回成功，但随后读回值未变。** 是被立刻覆盖、写入未落到该字段、还是该值不控制此处，**三者均未确定**。

`khs_num` 当前读数为 `442`，而加载器日志显示它曾把该值写成 `1`——若写入确实生效过，则说明存在恢复；若从未生效，则 `442` 一直未变。**现有数据无法区分。**

### 6.3 历史对照：曾成功加载过模块

```
2026-12-03 12:07   SukiSU Nova  + 提取的 570520 字节模块  → 加载成功
2026-12-03 17:22   SukiSU Ultra + 内置 4892198 字节模块   → 加载成功
2026-12-08 07:59   SukiSU Ultra + ksud 4.3.0 (uapi 6)    → 加载成功
```

三次成功均发生在 `insko_dfd_on = 0` 时期。同期 KernelSU（uapi 5 / uapi 7）从未成功。

---

## 七、已排除的假设

| # | 假设 | 排除依据 |
|---|---|---|
| 1 | 反复加载失败导致计数溢出后锁死 | 历史记录中单次会话 158 条 `hks-dfd` 记录时仍能成功加载 |
| 2 | 模块符号缺失是主因 | 符号全绑定（`bound=225 missing=0`）时仍被拦截，且 `init_module` 未被调用 |
| 3 | 零写地址固定偏移可推算 | 三次成功记录的偏移在 `-0x5A8` / `-0x5B0` 间浮动，同一次运行内 `G6_TARGET` 与 `ZERO_TARGET` 还相差 8 字节 |
| 4 | `hooks_defend` 模块 sections 被清空 | 实为权限遮蔽（`-?????????`），同类模块 `common_hooks` 表现相同 |
| 5 | 系统 OTA 更新导致行为变化 | 构建日期 2026-10-30，安全补丁 2026-10-01，事发前 5 天未更新 |
| 6 | 门禁状态在 `/data/vendor/bspservice/` | 该目录为空（只有 `.` 和 `..`） |

---

## 八、需要外部查证的问题

### 8.1 属性语义

1. `insko_dfd_on` 中的 `insko` 是否为 `install ko` 的缩写？`dfd` 展开是什么（Data Flow Detection / Dynamic Fault Detection / 其他）？
2. `def_on` 是否为 `default on`？其值 `0` 是否代表"三个限制项的默认状态为关闭"？
3. `khs_num` 的含义？当前值 `442`。历史记录显示该值曾被加载器改为 `1` 以绕过某项校验，随后被恢复为 `442`。
4. `kptr_dfd_on` 与 `dbgfs_dfd_on` 是否分别对应 `kptr_restrict` 与 `debugfs` 的厂商侧开关？
5. `em_authed` / `rem_authed` / `vroot_authed` / `unlocked` 四个认证位的语义与写入条件？
6. `write_hash` 的校验算法？是否与 `token_hwid` 绑定？

### 8.2 机制查证

7. `vivo_bsp_security` 模块（20 KiB，`[permanent]`）的职责与实现？源码或反汇编资料是否存在？
8. `hks-dfd` 框架的拦截逻辑？`kh_in_ret` / `phmdop` / `krsaved` 字段含义？
9. 三个限制项的**置位触发条件**是什么？是内核 oops / panic / watchdog 复位，还是其他事件？
10. 置位后是否有官方复位路径（如厂商售后工具、特定 sysfs 写入序列、特定启动模式）？
11. 该状态持久化在哪一层？persist 分区、TEE、还是其他？
12. 恢复出厂设置（清除 `/data`）能否复位？官方线刷（全分区）能否复位？

### 8.3 绕过路径查证

13. 是否存在已知的针对此机制的公开绕过方法？
14. 回写机制的触发频率（定时轮询 / 写入回调 / 其他）？若为定时轮询，窗口期多长？
15. 认证位（`*_authed` / `unlocked`）若置 1，是否会使整组限制失效？写入的校验条件是什么？

### 8.4 机型横向对照

16. 其他 vivo 机型（PD2454 / PD2366 / PD2232 / PD2339 等）是否也存在 `/sys/kernel/bsp_security/`？
17. 若存在，其 `def_on` / `insko_dfd_on` 出厂值是多少？是否默认即为 1？

---

## 九、已查阅但未找到相关内容的资料

以下资料均由公开渠道获取并全文检索过 `dfd` / `insko` / `bsp_security` / `khs_num` / `kptr_dfd` / `unlocked` / `vroot_authed` / `def_on`，**均无匹配**：

| 资料 | 体量 | 内容 |
|---|---|---|
| `longg66/cve-2025-21479_iqooneo7speed` docs/EXPERIENCE_SUMMARY.md | 16.8 KB | iQOO Neo7 持久 root 实战总结（10 章） |
| `aoxzh/cve-2026-98260-vivo-temproot` docs/THEORY.md | 56 KB | vivo 临时 root 移植档案（750+ 行） |
| `Romk-a/CVE-2026-43499-ghostlock-vivo-x100-ultra-root` README 全文 | 62 KB | X100 Ultra vr.ko 反 root 研究 |

上述项目涉及的 vivo 机型只有 `vr.ko` 与 `CONFIG_MODULE_SIG_PROTECT=y` 两层防护，**没有 `bsp_security` 这一套**。

GitHub 代码搜索需认证，grep.app 被安全校验拦截，均无法完成字符串检索。

---

## 十、相关公开项目索引

| 项目 | 相关性 |
|---|---|
| `aoxzh/cve-2026-98260-vivo-temproot` | vivo 临时 root + KernelSU LKM late-load，含 `ksud load_module()` 绕过签名强制的说明 |
| `longg66/cve-2025-21479_iqooneo7speed` | iQOO Neo7 持久 root，含 `vivo_daemon` 行为、`vr.ko` 禁用、`u:r:ksu:s0` 域切换判据 |
| `Romk-a/CVE-2026-43499-ghostlock-vivo-x100-ultra-root` | X100 Ultra，`vr.ko` 反 root 完整研究、PI-write 原语的连带写入约束 |
| `mlc727/CVE-2026-99490` | vivo 家族 wacom UAF |
| `kailashrs/pd2454-kernelsu-runner` | PD2454 完整链、符号绑定器 |
| `janewas/cve-2026-98260-vivo-gki-research` | vivo GKI 6.6.127 的 BTF 偏移研究 |
| `zhubaohe123/ghostlock-kit-v2` | seccomp 142 根因分析 |
| `AuroraMythweaver/iqoo-neo9-ghostlock-pc` | iQOO Neo9 双载荷策略、`vrpatch.ko` |
| `tiann/KernelSU` | `load_module()` 实现、uapi 版本演进 |
| `ReSukiSU/ReSukiSU` | `kernel/policy/allowlist.c` 域判定逻辑 |

---

## 十一、术语与缩写对照

| 缩写 | 可能含义（未证实） |
|---|---|
| `insko` | install ko |
| `dfd` | 日志中 `hks-dfd` 与属性名共用，具体展开不明 |
| `khs` | kernel hook system? |
| `kptr` | kernel pointer |
| `dbgfs` | debugfs |
| `bsp` | board support package |
| `vroot` | vivo root |
| `em` / `rem` | 不明 |
| `hwid` | hardware id |
| `kmi` | kernel module interface |
| `uapi` | userspace API |

---

## 十二、核心疑问（一句话总结）

**这套 `bsp_security` 开关组是 vivo 在 `vr.ko` 与模块签名强制之外新增的一层机制，其置位条件、持久化位置、复位路径均无公开资料。当前唯一确定的是：`def_on = 0` 表明三个限制项本应是关闭状态，而它们现在全部为 1。**
