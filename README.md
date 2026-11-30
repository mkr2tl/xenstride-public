# Xenstride

[![Pre-release](https://img.shields.io/github/v/release/mkr2tl/xenstride-public?include_prereleases)](https://github.com/mkr2tl/xenstride-public/releases) [![Publication checks](https://github.com/mkr2tl/xenstride-public/actions/workflows/tests.yml/badge.svg)](https://github.com/mkr2tl/xenstride-public/actions/workflows/tests.yml) [![Runtime release validation](https://github.com/mkr2tl/xenstride-public/actions/workflows/runtime-release.yml/badge.svg)](https://github.com/mkr2tl/xenstride-public/actions/workflows/runtime-release.yml) [![Issues](https://img.shields.io/github/issues/mkr2tl/xenstride-public)](https://github.com/mkr2tl/xenstride-public/issues)

Experimental Windows x64 compatibility runtime, based on
[fxceless/victory-fork](https://github.com/fxceless/victory-fork) and
[VIctory](https://github.com/Marvisak/VIctory).

**[runtime-v0.5.0 — experimental prerelease](https://github.com/mkr2tl/xenstride-public/releases/tag/runtime-v0.5.0)** is the current
published runtime. Corresponding source, locked dependency sources and SHA-256
checksums are separate release assets. No game files or private tables are supplied.

## What's new in V25

- Cache D3D12 descriptor views to avoid repeated creation.
- Reclaim idle GPU pools under memory pressure.
- Add synthetic GPU tests and reorganise the host implementation.

Compute prewarming, stall diagnostics and external BCPack loading carry over from V21.

## Validation

| Scope | Evidence |
| --- | --- |
| Public rebuild | 704 tests passed, 0 failed, 54 ignored (reported in release provenance; not yet rerun by the public CI). The published executable's SHA-256 matches its build provenance. |
| Internal V25 | Synthetic AMD/WARP validation reported; not a public-build interactive result. |
| Gameplay / other hardware | Not validated for the public binary. |

The public v0.5.0 archive contains an inherited upstream README; its performance
claims do not describe Xenstride. See [v0.5.0 notes and errata](docs/releases/runtime-v0.5.0.md),
[provenance](PROVENANCE.md) and [build documentation](docs/RUNTIME.md).
The `runtime/` directory is the historical XCL workspace, not the v0.5.0 source.

## Install and run

1. Download `Xenstride-runtime-0.5.0-windows-x64.zip` and `SHA256SUMS.txt` from the [release](https://github.com/mkr2tl/xenstride-public/releases/tag/runtime-v0.5.0). Verify the archive with `Get-FileHash -Algorithm SHA256` against `SHA256SUMS.txt`, then extract it.
2. Use Windows x64 with a compatible D3D12 GPU and driver, the Microsoft Visual C++ x64 runtime, and Windows D3D12/DXGI/D3DCompiler components. The archive does not bundle Microsoft DLLs. Optional shader validation and title-specific imports may require additional components.
3. Copy and edit the supplied configuration. Use only executable files and supporting data you are authorised to use.

```powershell
Copy-Item '.\victory.example.toml' '.\victory.toml'
# Edit victory.toml for your authorised files and private cache/data folders.
.\victory-v20.exe config
$env:VICTORY_BVH_BUILDER = '0'
# Required only when your workload needs BCPack; provide your own authorised file.
$env:VICTORY_BCPACK_TABLES = 'C:\YourPrivateData\bcpack-tables.bin'
.\victory-v20.exe run 'C:\YourGame\program.exe' --execute
```

The executable keeps its historical filename for driver-cache continuity. For compute prewarming, use your own private shader containers with the same runtime settings and cache configuration:

```powershell
.\victory-v20.exe prewarm 'C:\YourPrivateData\shader-containers' --jobs 4
```

[Build instructions](docs/RUNTIME.md) explain the separate source and dependency-source archives.

Previous versions: [V21 release notes](docs/releases/runtime-v0.4.0.md) and [changelog](CHANGELOG.md).

## Contribute

Report issues with the exact runtime hash, Windows and driver versions, hardware, settings, reproduction steps and a short redacted log. State whether measurements cover loading, menus or gameplay, how long the run lasted and whether caches were warm. Do not attach game executables, extracted shaders, saves, credentials or personal paths.

Small, focused pull requests with synthetic reproductions and clear provenance are welcome. [Issues](https://github.com/mkr2tl/xenstride-public/issues) — [Discord](https://discord.gg/V7Ss2GYFZ5)

## Credits and licences

VIctory by Marvisak and contributors supplies the runtime foundation; fxceless and contributors provide the upstream fork used by V21 and V25. The source preserves upstream notices and credits, including myokex, Spexivus, joroyt, tightfall and Joshua Odom. See [provenance](PROVENANCE.md).

The current runtime is **GPL-3.0-or-later**. Earlier XCL-derived components remain **GPL-2.0-only**; independent tools retain their existing licences. [Component licences](LICENSE.md). BCPack tables are external private input and are not relicensed or distributed. Development used Claude Code and OpenAI Codex.

No affiliation with Microsoft, Rockstar Games or Take-Two Interactive.
