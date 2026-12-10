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
- Branch inventory: GitHub branch search returned exactly two branches: `exynos9610-port` and `audit/5.15.211-inventory`; pagination completed with no further branches.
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
| DTBO build selection | PARTIAL / BOOT-CHAIN MAPPING REQUIRED | The six listed A50 SWA-open DTS sources are `/plugin/` overlays and `dtbo_exynos.cfg` maps their custom revision values. The Samsung Makefile lists those six DTBO targets but no base DTB. This alone is not a defect: the ROM may provide a vendor base DTB. Identify the exact SM-A505F base DTB and overlay selection from the target ROM/boot image before changing the Makefile. |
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


## 9. Detailed integration audit — 2026-12-09 continuation

### Live repository/branch recheck
- Repository metadata confirms default branch `exynos9610-port`, with admin/maintain/push permissions available to the connected GitHub account.
- Branch search and its continuation cursor returned exactly two branches: `exynos9610-port` and `audit/5.15.211-inventory`. The earlier statement that only one branch existed was incomplete and is corrected here.
- The audit branch contains the migration record and README update. No kernel-source files were changed in this continuation.

### Exynos9610 CAL/clock/pinctrl integration
- A50 defconfig enables `CONFIG_SOC_SAMSUNG=y`, `CONFIG_CAL_IF=y`, `CONFIG_CMUCAL=y`, `CONFIG_PMUCAL=y`, `CONFIG_SOC_EXYNOS9610=y`, and `CONFIG_ACPM_DVFS=y`.
- `drivers/soc/Kconfig` sources `drivers/soc/samsung/Kconfig`; `drivers/soc/Makefile` includes Samsung SoC objects when `CONFIG_SOC_SAMSUNG` is enabled.
- `drivers/soc/samsung/Makefile` includes `cal-if/` when `CONFIG_CAL_IF` is enabled.
- `drivers/soc/samsung/cal-if/Makefile` includes the Exynos9610 CAL data object under `CONFIG_SOC_EXYNOS9610`; generic CMUCAL/PMUCAL/ACPM objects are controlled by their corresponding symbols.
- Exynos9610 directory inventory includes `cal_data.c`, CMUCAL node/QCH/SFR/VCLK/VCLK-LUT sources and headers, clock-output implementation and Exynos9610 PMUCAL headers. Presence and Kbuild reachability are verified; compilation and runtime behavior are not.
- `drivers/clk/samsung/Makefile` references `clk-exynos9610.o` under `CONFIG_EXYNOS_ARM64_COMMON_CLK`; A50 defconfig enables that symbol. The source includes Exynos9610 CAL/CMUCAL definitions.
- Samsung pinctrl Kconfig/Makefile exposes the generic Samsung and Exynos ARM64 implementations; A50 defconfig enables `CONFIG_PINCTRL_EXYNOS_ARM64=y`. DTS-to-driver matching and runtime GPIO behavior remain unverified.

### A50 DTBO integration clarification
- `arch/arm64/boot/dts/samsung/Makefile` lists six SWA-open DTBO outputs: revisions 00, 01, 02, 03, 04 and 06.
- `dtbo_exynos.cfg` contains custom0/custom1 values for those six outputs.
- The inspected `exynos9610-a50_swa_open_00.dts` begins with `/dts-v1/;` and `/plugin/;`, and includes the shared A50 common, battery, fingerprint, sensorhub, NFC and GPIO descriptions.
- The parent ARM64 DTS Makefile includes the Samsung directory.
- No standalone base DTB target is present in this Samsung Makefile. Because the A50 files inspected are overlays, do not label this a defect until the Android 17 ROM's base-DTB source and DTBO selection/packaging contract are established.
- Exact SM-A505F regional/hardware overlay selection remains UNKNOWN. Do not assume SWA-open 00 is correct from the model number alone.

### KernelSU-Next and build infrastructure
- Repository code search for `KernelSU` and `kernelsu next` returned no matches. This is not conclusive proof of absence because repository code-search indexing is not confirmed.
- Root tree inventory shows a full kernel source tree and no visible `.github/workflows/` directory. The earlier workflow-run query returned no runs. Recheck after creating a workflow; no workflow has been added in this audit.
- The recursive tree endpoint reported truncation at 75,300 entries. Treat its output as partial and do not use it to claim a complete all-path inventory.

### Updated technical conclusions
1. CAL/CMUCAL/PMUCAL have meaningful Kconfig and Makefile integration and are enabled by the current A50 defconfig; compile validation remains outstanding.
2. Exynos9610 clock support is explicitly referenced and selected in the defconfig; compile/probe validation remains outstanding.
3. Samsung Exynos ARM64 pinctrl integration is selected; actual A50 pinctrl/GPIO coverage remains outstanding.
4. Six A50 SWA-open DTBO targets and their config entries exist. The missing base-DTB target in this directory is not independently a failure; boot-chain mapping is required.
5. The 4.14.194 generated defconfig header remains a provenance/configuration warning. Run `make olddefconfig` against this exact 5.15.211 tree in a controlled build environment and review the full config diff before using it.
6. No source, defconfig, DTS, driver or workflow implementation was changed during this audit pass.

### Next audit sequence
- Complete Samsung driver/Kconfig/Makefile reachability inventory, prioritizing regulator, power-domain, PMU, cpufreq/devfreq, thermal, MMC/UFS, USB, display, camera, audio, sensorhub, NFC, fingerprint and modem interfaces.
- Trace important compatible strings from A50 DTS/DTSI files to the actual driver implementations.
- Identify the target ROM's stock boot image, base DTB/DTBO table and expected boot image format; establish exact SM-A505F board/revision mapping.
- Compare the imported source tree and Samsung changes against authoritative source provenance; current commit history is too short to prove upstream/vendor ancestry.
- Only after audit: prepare a dedicated compile-only GitHub Actions workflow and run defconfig normalization plus kernel/DTBO builds. Do not package or flash until build artifacts and boot image layout are verified.


## 10. Detailed integration audit — 2026-12-10 continuation

### Exynos9610 pinctrl binding confirmed
- `drivers/pinctrl/samsung/pinctrl-exynos-arm64.c` contains Exynos9610-specific bank layouts for ALIVE, CMGP, DISPAUD, FSYS, TOP and SHUB controller instances and exports `exynos9610_of_data`.
- `drivers/pinctrl/samsung/pinctrl-samsung.c` maps the exact DT compatible `samsung,exynos9610-pinctrl` to `exynos9610_of_data`.
- `arch/arm64/boot/dts/exynos/exynos9610.dts` declares six pin-controller nodes with that compatible. The generic binding-to-driver path is therefore present in source. A50 GPIO interrupt, suspend/resume and board pin configuration still need compile/runtime validation.

### Base DTB and A50 overlays — corrected finding
- `arch/arm64/boot/dts/exynos/Makefile` selects `exynos9610.dtb` when `CONFIG_ARCH_EXYNOS` is enabled.
- `exynos9610.dtb` is built from `exynos9610.dts`; `dtb_exynos.cfg` packages it with custom0 `0x00000000` and custom1 `0x000000ff`.
- `arch/arm64/boot/Makefile` builds `dtb_exynos.img` from the Exynos DTB output directory and `dtbo_exynos.img` from Samsung DTBO outputs. `scripts/Makefile.lib` defines the `mkdtbimg` command and points it at `arch/arm64/boot/dts/exynos/dtb_exynos.cfg`.
- The previous uncertainty statement that no base-DTB target was visible is refined: the repository does build a generic Exynos9610 base DTB. What remains UNKNOWN is whether this generic base plus the selected A50 overlay is the exact pair expected by the target Android 17 / One UI 9 boot chain.
- The Samsung DTS Makefile currently lists only six SWA-open A50 DTBOs (00, 01, 02, 03, 04, 06), although the directory also contains CIS/SER, Korean, Latin American and US A50 board DTS variants. This is a coverage/mapping risk, not yet a confirmed defect. Determine the user's stock device DTBO table, hardware revision and region before changing the target list.

### Confirmed ARM64 boot Makefile syntax defect
- In `arch/arm64/boot/Makefile`, recipe lines for `Image-dtb`, `Image.gz-dtb` and `dtb_exynos.img` begin with eight literal spaces instead of a tab.
- The same file's other recipes use tabs. GNU Make's default recipe prefix is a tab, so these three lines are expected to cause a `missing separator` parse error when this Makefile is parsed.
- Classification: **BROKEN — source-level Makefile syntax defect, pending controlled reproduction**. No source edit has been made. Reproduce in GitHub Actions before correcting the indentation in a separately reviewed commit.

### Build configuration observations
- The A50 defconfig enables `CONFIG_ARCH_EXYNOS`, `CONFIG_SOC_EXYNOS9610`, `CONFIG_CAL_IF`, `CONFIG_CMUCAL`, `CONFIG_PMUCAL`, `CONFIG_ACPM_DVFS`, `CONFIG_COMMON_CLK_SAMSUNG`, `CONFIG_EXYNOS_ARM64_COMMON_CLK`, `CONFIG_PINCTRL_SAMSUNG` and `CONFIG_PINCTRL_EXYNOS_ARM64`.
- The Exynos9610 clock object is selected by the ARM64 Samsung clock Kbuild path and its implementation includes the Exynos9610 CMUCAL node/QCH/VCLK definitions. Kbuild reachability is visible; compilation and probe are untested.
- `drivers/soc/samsung/cal-if/Makefile` includes generic CAL/CMUCAL/PMUCAL/ACPM objects under their config symbols and adds `exynos9610/cal_data.o` under `CONFIG_SOC_EXYNOS9610`. This confirms source-level object selection, not successful linking or correct firmware/PMU interaction.

### Updated findings and validation
1. Base Exynos9610 DTB generation is present; exact A50/ROM base-DTB and overlay pairing is still unknown.
2. Exynos9610 pinctrl compatible-to-data mapping is present in source.
3. The ARM64 boot Makefile contains three space-indented recipes and is a probable build blocker. Confirm with an isolated GitHub Actions parser/build job.
4. Only six SWA-open A50 overlays are currently in the Samsung DTBO build list; regional variant coverage must be compared with the target device's stock DTBO metadata.
5. Defconfig normalization, all driver builds, DTB/DTBO packaging, KernelSU-Next, Android 17 boot image compatibility and physical device boot remain untested.
6. No kernel source, defconfig, DTS, driver or workflow file was modified in this audit continuation. Only audit documentation is being updated.

### Next actions
- Add a compile-free GitHub Actions check that runs GNU Make parsing far enough to expose the boot Makefile syntax issue; then make a dedicated, minimal whitespace correction only after capturing the failing log.
- Inspect `scripts/Makefile.lib` and image targets in the context of the exact build invocation; verify generated `dtb_exynos.img` and `dtbo_exynos.img` contents against their config files.
- Obtain/inspect the target stock SM-A505F boot image and DTBO metadata to identify the correct board overlay and hardware revision.
- Continue the compatible-string-to-driver audit across PMU/regulators, thermal, UFS/MMC, USB, display, camera, audio, sensorhub, NFC, fingerprint and modem-related nodes.


## 11. Samsung PMU / power-domain / PMIC compatibility audit — 2026-12-10

### Exynos9610 PM-domain compatible is not matched by the generic driver
- `arch/arm64/boot/dts/exynos/exynos9610-pm-domains.dtsi` declares several power-domain nodes using `compatible = "samsung,exynos-pd"` (CAM, ISP, VIPX, G2D, G3D, DISPAUD and MFC).
- `drivers/soc/samsung/pm_domains.c` only lists `samsung,exynos4210-pd` and `samsung,exynos5433-pd` in its OF match table. No Exynos9610 match is present in this driver.
- `drivers/soc/samsung/Makefile` selects this generic driver under `CONFIG_EXYNOS_PM_DOMAINS`, which is enabled in the A50 defconfig. That config selection alone does not provide a match for the Exynos9610 node compatible.
- Classification: **HIGH-PRIORITY UNMATCHED DT COMPATIBLE**. Search other driver subsystems and vendor-specific binding paths before concluding the provider is absent. If no other driver matches, the power-domain provider integration is missing.

### Exynos9610 PMU / chip-ID compatible mismatches
- The Exynos9610 base DTS contains `samsung,exynos-pmu` and `samsung,exynos9-chipid` nodes.
- `drivers/soc/samsung/exynos-pmu.c` has OF entries for older Exynos PMU variants (including 5433 and Exynos7), but no `samsung,exynos-pmu` or Exynos9610-specific match.
- `drivers/soc/samsung/exynos-chipid.c` has only `samsung,exynos4210-chipid` in its inspected OF match table; it does not match `samsung,exynos9-chipid`.
- The base DTS separately declares a `samsung,exynos9610-pmu` syscon node. That syscon-compatible fallback does not itself establish that the distinct `samsung,exynos-pmu` platform node has a bound driver.
- Classification: **HIGH-PRIORITY UNMATCHED DT COMPATIBLES** pending repository-wide driver tracing. Do not assume the generic `CONFIG_EXYNOS_PMU` and `CONFIG_EXYNOS_CHIPID` options bind these nodes.

### Samsung A50 PMIC / charger driver integration gap
- The A50 common DTS describes Samsung PMIC/charger devices including `samsung,s2mpu09mfd`, `samsung,s2mpb03pmic` and `siliconmitus,sm5713mfd`.
- The A50 defconfig contains `CONFIG_MFD_S2MPU09=y`, `CONFIG_MFD_SM5713=y`, `CONFIG_REGULATOR_S2MPU09=y` and `CONFIG_REGULATOR_S2MPB03=y`.
- The inspected `drivers/mfd/Kconfig` and `drivers/mfd/Makefile` do not define/select those named MFD options or corresponding S2MPU09/SM5713 source objects. The inspected `drivers/regulator/Kconfig` and `drivers/regulator/Makefile` do not define/select the S2MPU09/S2MPB03 regulator options or corresponding objects.
- The in-tree `drivers/mfd/sec-core.c` device-ID table includes S2MPA01, S2MPS11/13/14/15 and S2MPU02, but not S2MPU09. Its MFD child tables likewise have no S2MPU09 entry.
- The in-tree `drivers/regulator/s2mps11.c` supports S2MPU02 in addition to S2MPS variants; it is not a substitute for S2MPU09 or S2MPB03.
- `drivers/mfd/` contains the generic SEC core but no obvious dedicated `s2mpu09` or `sm5713` MFD source file; `drivers/regulator/` contains S2MPA01/S2MPS11 regulators but no obvious S2MPU09/S2MPB03 regulator source file.
- The exact symbols are present in the inherited defconfig, but were not found in the inspected subsystem Kconfig/Makefile definitions. They are therefore **UNRESOLVED / LIKELY STALE CONFIG ENTRIES**, and may be silently dropped by `olddefconfig` unless definitions are supplied elsewhere.
- Classification: **CRITICAL HARDWARE INTEGRATION GAP TO RESOLVE**. Search the remaining repository (including Samsung-specific power, MUIC, charger and battery subtrees) and source provenance before writing or importing replacements. Preserve original PMIC sequencing and regulator mappings; do not substitute S2MPU02 or generic PMIC drivers.

### Updated risk ranking
1. **Build parsing:** three space-indented recipes in `arch/arm64/boot/Makefile`; controlled GNU Make reproduction still required.
2. **PMIC/charger:** A50 DTS and defconfig reference S2MPU09, S2MPB03 and SM5713, but matching MFD/regulator Kconfig/object/OF integration is not visible in the inspected subsystem paths.
3. **Power domains:** Exynos9610 DTS uses `samsung,exynos-pd`; generic PM-domain driver does not match it.
4. **PMU/chip-ID:** DTS compatibles do not match the inspected generic PMU/chip-ID OF tables.
5. **DTBO selection:** only SWA-open A50 variants are listed; the exact stock SM-A505F region/revision remains unknown.
6. **Defconfig provenance:** generated header still says 4.14.194; normalization and full diff remain outstanding.

### Next audit actions
- Search all remaining driver/Kconfig/Makefile locations for Samsung S2MPU09, S2MPB03, SM5713, MUIC, charger and battery implementations. Confirm whether each defconfig symbol is defined and whether its object is selected.
- Trace every `samsung,exynos-pd` node to a registered platform driver and verify the CAL/PMUCAL power on/off sequence.
- Trace `samsung,exynos-pmu` and `samsung,exynos9-chipid` to actual match tables and confirm whether the syscon-only fallback is sufficient.
- Do not normalize or rewrite the defconfig until these undefined/stale options are catalogued; preserve a before/after config diff in the eventual GitHub Actions audit artifact.
- No source, defconfig, DTS, driver or workflow files have been changed in this pass; this section records findings only.

### Additional PMIC / charger / MUIC coverage check
- The `drivers/mfd/` directory inventory contains `sec-core.c` but no `s2mpu09` or `sm5713` MFD source file. The full `drivers/mfd/Kconfig` text contains no definitions for `MFD_S2MPU09` or `MFD_SM5713`, and `drivers/mfd/Makefile` has no corresponding object entries.
- The `drivers/power/supply/` inventory contains no SM5713-specific charger implementation. The inspected `drivers/extcon/` and `drivers/usb/typec/` inventories contain no SM5713 MUIC implementation; there is no top-level `drivers/muic/` directory in the root drivers inventory.
- This supports the unresolved-driver finding: `CONFIG_MFD_S2MPU09`, `CONFIG_MFD_SM5713` and `CONFIG_MUIC_SM5713` in the inherited defconfig do not currently have visible definitions/object paths in the conventional MFD, charger or MUIC subsystems inspected. `CONFIG_REGULATOR_S2MPU09` and `CONFIG_REGULATOR_S2MPB03` likewise lack definitions/object entries in the inspected regulator Kconfig/Makefile.
- These findings are stronger than a filename-only check, but remain scoped to the inspected subsystem trees. Search any remaining vendor-specific directories and all Kconfig include chains before final classification. A Kconfig normalization run will be required to capture exactly which inherited symbols are dropped.

## 12. GitHub Actions audit validation workflow — 2026-12-10

### Workflow added
- Added `.github/workflows/a50-5.15-audit.yml` on `audit/5.15.211-inventory`.
- Workflow commit: `df47343e3be2fb49353f04ea753627e7eef5701d`.
- The workflow is scoped to the existing Linux 5.15.211 source; it does not import a new kernel tree or modify kernel source.
- Job 1 runs a controlled GNU Make parse probe against `arch/arm64/boot/Makefile`. It expects the known `missing separator` diagnostic and uploads the log as evidence. This is a baseline-defect reproduction check, not a kernel build.
- Job 2 generates the existing A50 defconfig using the 5.15.211 Kconfig, runs `olddefconfig`, and uploads the before/after config and normalization diff.
- Workflow supports manual dispatch and push-triggered validation on the audit branch when relevant files change.
- No kernel source, defconfig, DTS, driver, packaging or boot image files were changed.

### Validation status at workflow creation
- GitHub Actions did not yet return a run for the workflow commit when queried immediately after creation. Treat both jobs as **PENDING / NOT VERIFIED** until a run and its logs are inspected.
- The Makefile parse probe is designed to pass only when it reproduces the expected `missing separator` text. A passing probe therefore confirms the baseline defect; it does not mean the Makefile is fixed.
- The defconfig job has not yet produced an artifact. Do not infer which symbols will be removed or changed until the uploaded diff is inspected.

### Next steps
1. Confirm that GitHub Actions recognizes and starts the new workflow.
2. Inspect both job results and download/read the parse log and defconfig normalization artifact.
3. If the parse probe confirms the indentation defect, make a separate minimal three-line tab correction, document it, and rerun the workflow to prove the parser check no longer sees the defect. Change no other source lines in that fix.
4. Review every defconfig normalization change before accepting any configuration cleanup.
5. Continue the Samsung driver/compatible audit before attempting a full kernel build or flashable package.
