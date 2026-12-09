# Linux 5.15.211 Galaxy A50 Bootability — Migration/Audit Record

> Audit snapshot: 2026-12-09. This is an evidence-based initial inventory, not a claim that the full source audit or device port is complete. No kernel source files have been modified in this session.

## 1. Project baseline and repository state

- Repository: https://github.com/crypto143007-ship-it/android_kernel_samsung_exynos9610_a50
- Default branch at audit time: `exynos9610-port`
- Audit/documentation branch: `audit/5.15.211-inventory` (created from the default branch; no source changes)
- Default-branch head at audit time: `ace96fa34c0d8303a23c5518aae751a91274552b`
- Initial source import: `4153065e488fb26bad1e076498773abb99cfd4bb`
- Intermediate repository housekeeping commit: `82dca333b3822c45ee1827da59fdae1c96da6c20`
- Latest commit message: “Revise README for Samsung Galaxy A50 kernel port” (2026-07-24)
- Kernel Makefile: `VERSION = 5`, `PATCHLEVEL = 15`, `SUBLEVEL = 211`.
- Baseline: Linux 5.15.211. Do not change it.
- Branch inventory: GitHub branch listing returned only `exynos9610-port`.
- Tag inventory: GitHub matching-refs returned no tags.
- Recent commit search returned three commits; full older history and all commit diffs still require deeper inspection.
- Actions run query returned zero workflow runs.
- `.github/` and `.github/workflows/` directory lookups returned 404; no workflow files are currently visible at the repository root.
- Root documentation is `README` (not `README.md`). No `KERNEL_5.15_MIGRATION.md` existed in the root listing.

## 2. Audit evidence and classification rules

Status labels:
- **COMPLETE**: implementation and supporting build/device validation are both evidenced.
- **PARTIAL**: relevant implementation exists, but integration/validation is incomplete.
- **MISSING**: required implementation is not present in the inspected locations.
- **BROKEN**: an identified defect is supported by evidence.
- **UNKNOWN**: evidence is insufficient.

A source file's presence alone does not establish that a driver builds, probes, or operates.

## 3. Initial subsystem inventory

| Subsystem | Initial status | Evidence / outstanding verification |
|---|---|---|
| Linux baseline | PARTIAL | Root `Makefile` explicitly declares 5.15.211. Verify provenance and that all source components belong to the intended baseline. |
| ARM64 architecture | PARTIAL | Standard `arch/arm64` tree is present. A complete architecture/build configuration audit is outstanding. |
| Exynos9610 SoC selection | PARTIAL | `CONFIG_ARCH_EXYNOS`, `CONFIG_SOC_EXYNOS9610`, and `CONFIG_ARCH_EXYNOS9` appear in `arch/arm64/configs/exynos9610-a50_core_defconfig`; validate Kconfig dependencies and compile. |
| Samsung CAL / CMUCAL | PARTIAL | `drivers/soc/samsung/cal-if/Makefile` selects `exynos9610/cal_data.o`; Exynos9610 CAL data and CMUCAL node/QCH/SFR/VCLK source/header files exist under `drivers/soc/samsung/cal-if/exynos9610/`. Build integration and API compatibility are unverified. |
| PMUCAL | PARTIAL | Exynos9610 PMUCAL headers exist under `drivers/soc/samsung/cal-if/exynos9610/`; object integration, required implementation coverage and power-sequence correctness are unverified. |
| Samsung SoC driver glue | PARTIAL | `drivers/soc/samsung/Kconfig` and `Makefile` expose CAL_IF/CMUCAL/PMUCAL and include `cal-if/`; dependencies and runtime operation are unverified. |
| Exynos9610 common clock | PARTIAL | `drivers/clk/samsung/Makefile` references `clk-exynos9610.o`; Kconfig selection, implementation dependencies and runtime operation need validation. |
| Samsung pinctrl | PARTIAL | Samsung pinctrl Makefile has generic/Exynos ARM64 objects; actual A50 pinctrl nodes, selected config and probe behavior need audit. |
| Galaxy A50 device tree | PARTIAL | Numerous A50 board DTS/DTSI files exist in `arch/arm64/boot/dts/samsung/`, including `exynos9610-a50_common.dtsi`, camera, sound, fingerprint, sensorhub, battery, GPIO and regional board variants. Binding/driver matching and overlay composition are unverified. |
| DTBO build selection | BROKEN (integration gap) | `arch/arm64/boot/dts/samsung/Makefile` currently lists only six `exynos9610-a50_swa_open_*.dtbo` targets. Determine whether the target SM-A505F variant is one of these and whether required base DTB/overlay outputs are wired through parent Makefiles. Do not change until verified. |
| A50 defconfig | BROKEN (provenance mismatch) | `arch/arm64/configs/exynos9610-a50_core_defconfig` header identifies “Linux/arm64 4.14.194 Kernel” although the tree Makefile is 5.15.211. This is a stale inherited config/provenance warning, not proof that every option is invalid. Must regenerate/validate against 5.15 Kconfig. |
| Android compatibility | PARTIAL | Defconfig contains PSI, cgroups, memcg swap, zsmalloc, module support and other Android-oriented options. Binder/BinderFS, SELinux, device mapper, filesystem, ZRAM and exact Android 17 vendor requirements need explicit config/dependency audit. |
| KernelSU-Next | UNKNOWN / likely missing | No `drivers/kernelsu` directory was found and GitHub code search for KernelSU in this repository returned no results. Check alternate integration paths, patches and external workflow downloads before concluding absent. |
| GitHub Actions | MISSING (visible repository workflows) | `.github/` lookup returned 404; Actions run listing returned zero runs. Need verify Actions settings/permissions separately. |
| Build and packaging scripts | UNKNOWN | Root listing and targeted inspection have not yet established a reproducible build or valid A50 flash package. Continue inventory. |
| Physical boot and hardware validation | UNKNOWN / NOT TESTED | No device-test logs or physical test evidence were found in the inspected repository metadata. |

## 4. Key paths inspected

- `Makefile`
- `README`
- `arch/arm64/configs/exynos9610-a50_core_defconfig`
- `arch/arm64/boot/dts/samsung/Makefile`
- `arch/arm64/boot/dts/samsung/exynos9610-a50_common.dtsi`
- `arch/arm64/boot/dts/samsung/exynos9610-a50_cis_ser_00.dts`
- `drivers/soc/samsung/Kconfig`
- `drivers/soc/samsung/Makefile`
- `drivers/soc/samsung/cal-if/Makefile`
- `drivers/soc/samsung/cal-if/exynos9610/` (directory inventory)
- `drivers/clk/samsung/Makefile`
- `drivers/pinctrl/samsung/Makefile`

The repository is a substantial Linux kernel source tree, not a minimal device-only overlay. The exact upstream/vendor provenance of the imported tree and each Samsung-specific subsystem remains to be established from commit metadata, file headers and comparison against authoritative source trees.

## 5. First technical blockers (ordered)

1. Establish source provenance and full history: inspect the import commit, parent/remote metadata if available, commit diff and kernel release metadata. The visible history is short and does not yet prove the full origin.
2. Resolve defconfig provenance: compare the 4.14.194-generated A50 config against 5.15.211 Kconfig; run `olddefconfig` in a clean GitHub Actions environment and retain the complete diff.
3. Verify A50 DT selection: inspect the six current DTBO entries, parent DTS Makefiles, board compatible strings, overlays and actual SM-A505F variant. Establish whether a base DTB is required and generated.
4. Audit CAL/PMUCAL/CMUCAL build wiring: inspect source includes, Kconfig symbols, object lists, symbol dependencies and compile compatibility.
5. Identify the exact Android 17 boot image/vendor interface contract (boot header, kernel image format, DTB/DTBO placement, modules, vendor modules and required config).
6. Establish a reproducible compile-only workflow on a dedicated branch before creating any flashable package.

## 6. Next audit work (no source edits)

- Inspect all kernel source provenance indicators, release files, top-level config and relevant commit diffs.
- Enumerate the full Samsung/Exynos9610 driver inventory and verify Kconfig/Makefile reachability.
- Inspect A50 DTS includes and overlays; trace each important compatible string to a driver.
- Inspect all Android-related configuration symbols and compare with the target ROM's actual requirements.
- Search all paths for KernelSU/KernelSU-Next integration, patches and build scripts.
- Inspect packaging/build helper scripts and gitignored/generated artifacts.
- Confirm branch/tag pagination and inspect all accessible commit history.
- Re-check workflow runs, artifacts and build logs after confirming Actions endpoint availability.

## 7. Validation state

- Kernel version string in Makefile: **PASS** (source declaration only).
- Repository branch inventory: **PARTIAL** (one branch returned; pagination/history completeness to confirm).
- Tag inventory: **PARTIAL** (no tags returned).
- Kernel compilation: **NOT TESTED**.
- DTB/DTBO compilation: **NOT TESTED**.
- KernelSU-Next compilation: **NOT TESTED**.
- Package validation: **NOT TESTED**.
- Physical Galaxy A50 boot: **NOT TESTED**.
- Hardware functionality: **NOT TESTED**.

## 8. Session change log

### 2026-12-09 — Initial repository inventory
- Created audit branch `audit/5.15.211-inventory` from `exynos9610-port`.
- Added this audit record and updated the main README to point to it.
- No kernel source, defconfig, DTS, driver, workflow or packaging implementation was changed.
- Next objective: complete provenance/configuration/device-tree integration audit, then implement a reproducible compile-only workflow in a separately reviewed change.
