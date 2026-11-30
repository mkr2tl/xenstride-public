# Xenstride runtime 0.5.0 — V25 public rebuild

[Published experimental release](https://github.com/mkr2tl/xenstride-public/releases/tag/runtime-v0.5.0), 2026-11-29.
The corresponding source is the named source archive, **not** GitHub's
automatically generated tag archive. Locked dependency sources and checksums
are separate assets. The Windows x64 binary needs compatible D3D12 hardware
and the Microsoft Visual C++ Runtime. Private tables and game files are excluded.

## Origin

Upstream base: fxceless/victory-fork `9a9091d180f044726463d3db819808086daeebae`
(VIctory lineage). Internal Xenstride reference: `d7ba5e775d696275901367adcc2cdb38e6e17e05`.
See [provenance and errata](../../PROVENANCE.md) for the file-level comparison
with upstream and with v0.4.0.

## Changes by evidence level

| Evidence level | Scope |
| --- | --- |
| Announced | Texture memory handling, shader translation and fidelity fixes, CPU preparation optimisations: individual commits not yet attributed. |
| Developed (present in the source) | New since v0.4.0: descriptor view cache (`descriptor/view_memo.rs`), memory-pressure bounds for idle pools (`host/pressure.rs`), host module split and synthetic labs (`host/*`, `draw/heap_lab.rs`, `descriptor/mirror_lab.rs`, `pipeline/placed_uav_tests.rs`). Carried from v0.4.0: compute prewarming (now `pipeline/prewarm.rs`), GPU stall watch (`stall.rs`), external BCPack table loading. |
| Tested (reported) | 704 workspace tests passed, 0 failed, 54 ignored, per `BUILD-PROVENANCE.json`; internal AMD/WARP synthetic validation. Not yet rerun by the public CI. |
| Validated interactively | None for the public build. No hardware compatibility claim. |

<!-- OWNER INPUT REQUIRED: commit attribution for the announced items, test report and reasons for the 54 ignored tests. -->

## Verification performed on 2026-11-30

- The three release archives were downloaded and hashed; each matches
  [SHA256SUMS](runtime-v0.5.0-SHA256SUMS.txt).
- `victory-v20.exe` in the Windows archive hashes to the `binarySha256` recorded
  in `BUILD-PROVENANCE.json`.
- No `bcpack-tables.bin` is present in the source or Windows archives.
- An offline rebuild and the test suite were not rerun here (Windows MSVC required).

## Known documentation errata

The archive's root README is the upstream fxceless README and does not describe
Xenstride results. `BUILD-PROVENANCE.json` declares Rust 1.100.0 while the binary
was built with the pinned 1.98.1. The dependency-source archive has no top-level
folder. Details are in [PROVENANCE.md](../../PROVENANCE.md). Existing assets,
tags and signed files are not altered.
