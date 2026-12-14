# vivo Kernel Module Gate — Analysis Notes

Technical analysis of the kernel-side module loading gate found on several vivo / iQOO devices shipping Android 17 (OriginOS 7).

**This repository contains analysis only. No exploit code, no tooling, no binaries.**

It documents the existence and behaviour of a bypass-relevant mechanism. It does not provide a means to bypass it — but it does describe where the mechanism's own design leaves room, because that is what the mechanism is interesting for.

---

## What this is

A set of observations and notes about `/sys/kernel/bsp_security/` — a sysfs attribute group registered by vivo's `hooks_defend` kernel module, which enforces a content-hash allowlist for `init_module` / `finit_module`.

The purpose of writing this down is to consolidate scattered public information (issue threads, adjacent project READMEs, one now-deleted analysis post) into a single reference with reproducible read-only observations.

## What this is not

- Not a root tool
- Not a ready-to-run bypass — no working kernel addresses are given, no call sequences are given as steps
- Not a vulnerability disclosure — the CVEs referenced here are public and independently documented; nothing here is a new vulnerability
- Not affiliated with vivo or iQOO

## Scope

| Item | Value |
|---|---|
| Affected ecosystem | vivo / iQOO, OriginOS 7 (Android 17), kernels `6.6.127` and `6.12.58` |
| Observed on | X200 Pro (PD2405M), X200s, X200 Ultra (PD2454), Pad5 Pro (PA2573), X300 series, iQOO 13, Neo10 Pro+ (PD2463) |
| Not present on | OriginOS 6 generation (e.g. `g468e81627094`) |

## Documents

| File | Content |
|---|---|
| [`docs/ANALYSIS.zh-CN.md`](docs/ANALYSIS.zh-CN.md) | Full technical analysis: mechanism, attribute semantics, SELinux domain requirements, risk matrix, literature priorities |
| [`docs/RAW-FINDINGS.zh-CN.md`](docs/RAW-FINDINGS.zh-CN.md) | Raw attribute readings and the original 17 open questions |
| [`docs/SOURCES.md`](docs/SOURCES.md) | Prior public work this draws on, with what each contributes |

## Summary of findings

**The gate is an allowlist, not a blanket block.**

```
allow = binary_search(sorted_u64_table, sha256(module_image)[0:8])
        && table[0] == 0xCAFEBABE
```

- The comparison is on **module file bytes**, not package name, not vermagic, not SELinux context
- Entry count is exposed as `khs_num` (observed: 442)
- The publish interface is `khs_num` + `write_hash`, present by design

**Three layers exist, they are independent:**

```
1  CONFIG_MODULE_SIG_PROTECT      unsigned modules
2  bsp_security / hooks_defend    everything, allowlist by content hash
3  vr.ko                          already-loaded processes, tag + kill
```

**Interception point is a notifier, not a kprobe.** Clearing `load_module`'s kprobe `pre_handler` alone still yields `-EPERM`.

**Access to the attribute group is gated by SELinux, not DAC.** With `uid=0`, `u:object_r:unlabeled:s0` gets `Permission denied`; `u:r:shell:s0` can read all 13 attributes.

## What is unresolved

| Question | Status |
|---|---|
| What sets the three `*_dfd_on` flags | Two competing hypotheses, no public record |
| Where the three flag values come from at boot | **Unknown.** Their mtime equals boot time exactly, so they are written during module init. Whether the value is computed, hardcoded, or read from storage is undetermined |
| Whether writing `khs_num` resets the table | **Unknown** |
| Official reset path | Only "reboot" and "kernel write" documented |
| Whether factory reset / full flash resets it | Unverified |

**The risk of writing `khs_num` cannot be assessed without doing it, and doing it may corrupt the 442-entry table irreversibly. That is why this repository stops at read-only analysis.**

The natural next experiment requires no writes at all: cold-boot twice and record `insko_dfd_on` together with its mtime. If the value and the boot-aligned mtime reproduce, the flag is set at init; if the value varies across boots with identical firmware, it is read from somewhere. That distinction is currently missing and is what blocks any risk assessment.

## Reproducing the read-only observations

Requires any means of obtaining `uid=0` on the target device, then:

```sh
# requires an existing ability to setcon (typically a su context);
# a normal app domain cannot write /proc/self/attr/current
echo u:r:shell:s0 > /proc/self/attr/current
ls  /sys/kernel/bsp_security/
cat /sys/kernel/bsp_security/def_on
cat /sys/kernel/bsp_security/insko_dfd_on
cat /sys/kernel/bsp_security/khs_num
```

All of the above are reads. Nothing in this repository asks you to write anything.

## Prior work

This analysis does not claim original discovery. The mechanism was documented earlier by others; see [`docs/SOURCES.md`](docs/SOURCES.md). What is added here is a machine-specific attribute snapshot, the SELinux domain comparison, and mtime-based evidence about when the flags were set.

## Disclaimer

For security research and interoperability study on devices you own. Modifying kernel state can cause crashes, data loss, or an unbootable device. Nothing here is a recommendation to modify anything.

## Responsible disclosure

If the vendor considers any part of this material sensitive, contact details for the maintainer are in the repository metadata. The intent is documentation, not exploitation; every mechanism described here is already public elsewhere (see [`docs/SOURCES.md`](docs/SOURCES.md)).

## License

Documentation: CC BY 4.0. No code is included.
