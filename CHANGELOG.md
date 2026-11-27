# Changelog

All notable changes to **OPEN-SUSFS Kernel** for the OnePlus Open (`SM8550` / `kalama`).
Release tags follow `<SUSFS version>-r<N>`; download builds from [Releases](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS/releases).

## Unreleased

### Added
- Credits to **WildKernels** (fatalcoder524 & contributors), the original project this is based on: README credits and release notes.

### Changed
- Release pages are now compact: a one-line summary, the changelog and a credits line (build config, feature list, manager links and install steps removed).

### Changed
- OnePlus has discontinued OxygenOS: builds now target **ColorOS 17** going forward, and all "ColorOS / OxygenOS 17" wording is now "ColorOS 17" (installer, README, release notes, issue template).
- Release title renamed to *OPEN-SUSFS Kernel for OnePlus Open (ColorOS 17)*.

### Fixed
- Release notes credits showed empty names (e.g. `KernelSU Next Team ()`) because backticks were run as shell commands.

## v2.4.0-r2 — 2026-11-27 — ColorOS 17

### Added
- **ColorOS 17 build** (`OPEN-COS17-5.15.197`, now the default target): `android13-5.15.197` built from [Enawba/android_kernel_common_oneplus_sm8550](https://github.com/Enawba/android_kernel_common_oneplus_sm8550/tree/oneplus/sm8550_c_17.0.0_oneplus_open) (`sm8550_c_17.0.0_oneplus_open`).
- New **OPEN-SUSFS** AnyKernel3 installer: OPEN banner (device, ROM, kernel version), kernel string `OPEN-SUSFS Kernel by Enawba`, and a footer with the project repository and credits.
- `CHANGELOG.md`.

### Changed
- Build targets renamed: `OPEN-5.15.197` → `OPEN-COS17-5.15.197`, `OPEN-5.15.180` → `OPEN-COS16-5.15.180` (old names still accepted).
- 5.15.197 config and manifest moved to `configs/a17` / `manifests/a17` (`os_version` A17); release zips are now named `AK3_OP-OPEN_A17_…`.
- Releases are now published directly (no longer drafts), titled *OPEN-SUSFS Kernel for OnePlus Open (ColorOS 17)*.
- Release tag numbering also counts existing releases (including drafts), so tags never collide.
- README, release notes, credits and issue templates rebranded to this project; third-party manager links point to KernelSU / KernelSU-Next.

### Removed
- WildKernels / WildKSU branding from the installer, README, release notes and issue templates.
- WildKernels toolchain-cache fallback (this repository's own `toolchain-cache` release is used).

## v2.4.0-r1 — 2026-11-24 (draft, never published — removed; superseded by v2.4.0-r2)

- Initial OnePlus Open KernelSU-Next + SUSFS v2.4.0 builds for `android13-5.15.197` and `android13-5.15.180`.
