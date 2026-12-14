# Attribute snapshot — PD2463

Read on 2026-12-14 with `uid=0`, SELinux domain `u:r:shell:s0`.

Kernel: `6.6.127-android15-8-g24b70dd1cb81-abogki543627741-4k`
Build: `261030013820` / `PD2463_A_17.2.9.7.W10`
Android 17 (SDK 37), SELinux Enforcing, 4 KiB pages

## `/sys/kernel/bsp_security/`

| Attribute | Value | Mode | Owner | mtime |
|---|---|---|---|---|
| `insko_dfd_on` | `1` | `-rw-------` | root:root | 2026-12-13 19:52 |
| `kptr_dfd_on` | `1` | `-rw-------` | root:root | 2026-12-13 19:52 |
| `dbgfs_dfd_on` | `1` | `-rw-------` | root:root | 1970-01-01 |
| `khs_num` | `442` | `-rw-------` | root:root | 2026-12-13 19:52 |
| `def_on` | `0` | `-rw-------` | root:root | 1970-01-01 |
| `compile_mode` | `0` | `-rw-------` | root:root | 1970-01-01 |
| `em_authed` | `0` | `-rw-------` | root:root | 1970-01-01 |
| `rem_authed` | `0` | `-rw-------` | root:root | 1970-01-01 |
| `vroot_authed` | `0` | `-rw-------` | root:root | 1970-01-01 |
| `unlocked` | `0` | `-rw-------` | root:root | 1970-01-01 |
| `token_hwid` | `01ce003900340039003800310061003600350031006400340031` | `-rw-------` | root:root | 1970-01-01 |
| `write_hash` | `1` | `-rw-------` | root:root | 1970-01-01 |
| `vusb_msg` | `vrt flag: 0` | `-rw-rw-rw-` | root:root | 1970-01-01 |

`token_hwid` decodes as UTF-16LE to `94981a651d41`.

## Related modules

```
/proc/modules (selected):
bsplog             20480  0  -           Live 0x0
vr                 40960  0  [permanent] Live 0x0
vivo_bsp_engine  1298432 33  deps…       Live 0x0
vklp               45056  1  vr,[permanent] Live 0x0
hooks_defend       40960  0  [permanent] Live 0x0
vivo_bsp_security  20480  0  [permanent] Live 0x0
```

`vivo_bsp_security` sysfs metadata:

```
coresize    20480
initsize    0
initstate   live
refcnt      0
taint       (empty)
holders/    (empty)
```

`srcversion` absent. `notes/.note.gnu.build-id` present.

Module files not found in `/vendor/lib/modules`, `/vendor_dlkm/lib/modules`, or `/system/lib/modules`. Presumed packaged inside `vendor_boot.img`.

## SELinux domain comparison

Same `uid=0` su binary, two different domains:

| Domain | `cat bsp_security/def_on` | `ls bsp_security/` |
|---|---|---|
| `u:object_r:unlabeled:s0` | `Permission denied` | `Permission denied` |
| `u:r:shell:s0` | `0` | all 13 listed |

Domain switch:

```sh
echo u:r:shell:s0 > /proc/self/attr/current
```

## What the mtimes mean

Three attributes carry a runtime mtime; the other ten remain at the module's init timestamp.

```
insko_dfd_on   2026-12-13 19:52   (CST)
khs_num        2026-12-13 19:52
kptr_dfd_on    2026-12-13 19:52
```

Cross-check against boot time:

| 项 | 值 |
|---|---|
| `/proc/uptime` 采样时刻 | 2026-12-14 04:57:09 UTC（CST 12:57） |
| `/proc/uptime` 读数 | 61487.22 s |
| 反推开机时刻 | 2026-12-13 19:52:21 CST |
| 属性 mtime | 2026-12-13 19:52 CST |

**The three mtimes equal the boot time to within seconds.** They are written during `hooks_defend` init, not by any later event.

This does *not* establish where the values come from. Two possibilities remain:

1. the init code computes the value from some condition
2. the init code writes back a value read from storage

The init **does** write (the mtime is proof). What is unknown is the *value's origin*: the init reads `0` on some boots and `1` on others, so the value is either computed from some condition or read back from storage before being written. **Which of the two is not known.**

An earlier draft of this document interpreted the identical mtimes as "a batch rewrite after a fault event". That interpretation was wrong — the timestamps track boot, not events.

## Observable state transitions

```
2026-12-13 15:05   insko_dfd_on = 0
2026-12-13 15:30   insko_dfd_on = 0
2026-12-13 15:47   insko_dfd_on = 0
2026-12-13 15:51   insko_dfd_on = 0
2026-12-13 18:27   insko_dfd_on = 1
2026-12-13 19:07   insko_dfd_on = 1   (after reboot)
2026-12-13 19:49   insko_dfd_on = 1
2026-12-14 00:0x   insko_dfd_on = 1
```

Between 15:51 and 18:27: one kernel-state anomaly, one reboot, one manager reinstall.

## Behaviour when the gate is open vs closed

Gate open (`insko_dfd_on = 0`):

```
[al] insko_dfd_on='0'
[al] calling init_module len=<n>
[al] init_module rc=-1 errno=2          ENOENT (symbol resolution)
```

Gate closed (`insko_dfd_on = 1`):

```
[al] insko_dfd_on='1'
[al] insko_dfd_on=1 -> trying to clear it
[bsp] insko_dfd_on <= 2 bytes write=-1 errno=1     EPERM
[al] BLOCKED by g(7)=insko_dfd_on=1 (write-once)
[load] rc=-1
```

`init_module` is never reached in the closed case.

Note the case where all symbols bind successfully but the load is still rejected:

```
[insmod] scrubbed 225 bound symbol name(s)
[insmod] bound=225 missing=0 slide=0x...
[al] BLOCKED by g(7)=insko_dfd_on=1 (write-once)
```

The rejection is independent of module contents.
