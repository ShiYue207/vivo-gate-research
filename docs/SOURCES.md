# Sources

This analysis builds on publicly available work. Nothing below is original to this repository; the contribution here is consolidation plus a device-specific read-only snapshot.

Ordered by how directly each one addresses the `bsp_security` mechanism.

---

## Directly on the mechanism

### 1. `kpgc10kai/Shark-Moto`

<https://github.com/kpgc10kai/Shark-Moto>

The only public implementation that reads and writes `/sys/kernel/bsp_security/`. Relevant files:

- `exploit/src/t66127_binder.inc` — `write_raw()` against `khs_num` / `write_hash`, the allowlist publish sequence, `add_kh_entry()`
- `exploit/src/plant_core.inc` — scanner for the parallel switch / permutation arrays; writes the gate field in kernel memory
- `ports/pd2454-66127/` — same-silicon-family port notes

What it establishes:

- `write_raw()` is a plain `open(O_WRONLY)` + `write()` — no special mechanism
- The publish channel is used in the order "declare entry count → submit digest → load" (as recorded by that implementation)
- The gate field sits inside the module's `.data`; locating it requires both the runtime module base and the boot-time permutation, i.e. kernel read access
- `def_on == 0` means fail-open on the auth-bit checksum

### 2. `tiamo1990/CVE-2026-98260` (deleted; snapshot below)

<https://sploitus.com/exploit?id=D4A86761-C70A-579E-86A2-2520FA9FBF2A>

The original write-up that named the 13 attributes and described their roles. Repository is gone; the Sploitus snapshot is the surviving copy.

What it establishes:

- 13 attributes, matching the observed set exactly
- `khs_num` / `write_hash` are the allowlist publish interface, constrained by `insko_dfd_on`
- Allowlist compares `SHA256(module)[0:8]` against a table in `.data._ka` bracketed by `0xCAFEBABE`
- `vusb_msg` is a vendor-signed message channel (`aec()`)

### 3. `kailashrs/pd2454-kernelsu-runner`

<https://github.com/kailashrs/pd2454-kernelsu-runner>

Same silicon family (PD2454). `docs/FINDINGS.md` and `docs/ARCHITECTURE.md` cover the chain structure and symbol binder. Independent confirmation of the 442-entry table size.

### 4. Issue threads

- `LSPosed/LSPrivilege#936` — <https://github.com/LSPosed/LSPrivilege/issues/936>
- `xiaohj233/ghostlock-x200-root#4` — <https://github.com/xiaohj233/ghostlock-x200-root/issues/4>

Both contain the "clearing the kprobe pre_handler still returns EPERM" observation, which is what points at the notifier as the real interception point.

---

## Adjacent work on the same device family

### 5. `aoxzh/cve-2026-98260-vivo-temproot`

<https://github.com/aoxzh/cve-2026-98260-vivo-temproot>

Temporary root on X200 Ultra / iQOO 13. `docs/THEORY.md` (750+ lines) covers the leak chain, cross-cache reclaim, and the `ksud load_module()` path that bypasses `CONFIG_MODULE_SIG_PROTECT`.

Notably: this project covers kernels `gd489d4ad2a70` only, and explicitly refuses `g24b70dd1cb81`. It does not mention `bsp_security` at all — which is itself informative, since it means the gate either was not present or was not a blocker on those builds.

### 6. `longg66/cve-2025-21479_iqooneo7speed`

<https://github.com/longg66/cve-2025-21479_iqooneo7speed>

iQOO Neo7 (PD2232, 5.10). `docs/EXPERIENCE_SUMMARY.md` documents:

- `vivo_daemon` as an anti-root watchdog with a `sysrq-trigger` fallback — this is the likely cause of unexplained reboots during exploitation, not a kernel panic from the exploit itself
- `vr.ko` disable via the `apanic` partition version string
- The `u:r:ksu:s0` domain requirement in ReSukiSU's `allowlist.c`

No mention of `bsp_security` — that generation predates it.

### 7. `Romk-a/CVE-2026-43499-ghostlock-vivo-x100-ultra-root`

<https://github.com/Romk-a/CVE-2026-43499-ghostlock-vivo-x100-ultra-root>

X100 Ultra (PD2366, 6.1.145). The most detailed public study of `vr.ko` probe neutralization, and the clearest statement of the `rb_erase` collateral-write constraint:

> Each PI-write round uses `rb_erase` Case 2, which writes **two** 8-byte values: the target and `target+8`.

Again no `bsp_security` — 6.1 generation.

### 8. Others

- `janewas/cve-2026-98260-vivo-gki-research` — <https://github.com/janewas/cve-2026-98260-vivo-gki-research> — BTF offsets, reclaim behaviour on vivo GKI 6.6.127
- `mlc727/CVE-2026-99490` — <https://github.com/mlc727/CVE-2026-99490> — vivo family wacom UAF
- `zhubaohe123/ghostlock-kit-v2` — <https://github.com/zhubaohe123/ghostlock-kit-v2> — seccomp 142 analysis, `ksushimd`
- `AuroraMythweaver/iqoo-neo9-ghostlock-pc` — <https://github.com/AuroraMythweaver/iqoo-neo9-ghostlock-pc> — dual-payload strategy, `vrpatch.ko`
- `hmascs/KSuRoot` — <https://github.com/hmascs/KSuRoot>
- `Escosis/V2463A-LPE` — <https://github.com/Escosis/V2463A-LPE> — same model number as the observation device
- `hybLOVE/iqoo-temp-root` — <https://github.com/hybLOVE/iqoo-temp-root>
- `JerryTse-OSS/VIVO-OTA-Tracker` — <https://github.com/JerryTse-OSS/VIVO-OTA-Tracker> — OTA package tracking

---

## Upstream

- `tiann/KernelSU` — <https://github.com/tiann/KernelSU> — `load_module()` implementation, uapi version history
- `ReSukiSU/ReSukiSU` — <https://github.com/ReSukiSU/ReSukiSU> — `kernel/policy/allowlist.c`, the `is_ksu_domain()` requirement for uid 0
- `YuKongA/CVE-2026-98260` — <https://github.com/YuKongA/CVE-2026-98260> — original PoC
- NVD `CVE-2026-98260` — <https://nvd.nist.gov/vuln/detail/CVE-2026-98260>
- NVD `CVE-2026-43499` — <https://nvd.nist.gov/vuln/detail/CVE-2026-43499>
- vivo Open Source — <https://opensource.vivo.com/> — GPL kernel releases

---

## Search coverage note

Searches performed across GitHub issues, code search, and general web for the strings `insko_dfd_on`, `bsp_security`, `vivo_bsp_security`, `hks-dfd`, `hooks_defend`, `khs_num`, `kptr_dfd_on`, `def_on`, `vroot_authed`, `write_hash`, `vusb_msg`.

Result: the full string `insko_dfd_on` appears in exactly 2 GitHub issues globally (same author, two repos, same content). The path `/sys/kernel/bsp_security` appears in public code only in the `Shark-Moto` repository, across 3 files.

Two full-text searches of the largest adjacent project docs (`aoxzh` THEORY.md, 56 KB; `longg66` EXPERIENCE_SUMMARY.md, 16.8 KB) for all of the above tokens returned zero matches.
