# Provenance

## v0.3.0 Experimental

The main Xenstride runtime for this release starts from
[VIctory](https://github.com/Marvisak/VIctory) at
`13f91caee25f2fdf2c062be5f7a27f058e51cbca`, under GPL-3.0-or-later.
The Windows binary was built from the table-free export of
`195cfec432648e1df2d154ace24f313023bcf16a`. The corresponding source
snapshot is `89b941145590959bd97609737956ac1aafec85c5`. Only documentation
changed between those commits. `docs/VICTORY-UPSTREAM.md` preserves the
upstream README separately from Xenstride's own validation.
The source archive retains the VIctory copyright and license notices.
Depth-bounds support incorporates [VIctory PR #158](https://github.com/Marvisak/VIctory/pull/158)
by r4tedx, with the exact revision recorded in the source archive's
`XENSTRIDE.md`. The separate MIT capture archive uses
`3062a63f36511c97291c2b780bd264082b9e4ece`.

The v0.3.0 runtime is a separate lineage from the GPL-2.0-only XCL sources
below. Its published build and source exclude the upstream BCPack table
file, locally generated caches, private captures and game assets.

## Historical XCL releases

The v0.1.0 export was prepared on 2026-11-24. The v0.2.0 selection was prepared on
2026-11-25 from immutable commits in the P29 lineage. No private Git history is bundled.

| Material | Origin | Licence / decision |
| --- | --- | --- |
| runtime | public ivall/xcl `9aec53df7004bd9018ef3df67532f85d66ee261c` + local P14 commit `fe6a01375f6a5542d77674f7e965960898acc32f` (53 local commits) | GPL-2.0-only; every changed file carries a dated notice; see runtime/XENSTRIDE_CHANGES.md |
| v0.2.0 runtime changes | selected source diffs from the lab lineage applied to the public v0.1.0 tree | GPL-2.0-only; upstream and local source IDs in runtime/XENSTRIDE_CHANGES.md |
| tools-mit | Xenstride tools commit `e7e4024c837657ec5c52bb053e7a2846f44d9fbc` | MIT; existing provenance retained |
| xcl-gpl/before | XCL-derived module at `12ae36a49f587c62f101bfd6ce167f7fb739de08` | GPL-2.0-only |
| priority patch | local `31514c52cea1eab5c7744320fcf40cf09fb43042` | GPL-2.0-only; worker priority change and tests |
| state-key patch / after snapshot | local `fffd4e9c67e85693732df52a55894005677e4ee9` | GPL-2.0-only; state-sensitive prebuild keys and bind-state fix |
| project documentation | written for this preparation | MIT |

XCL provides the compatibility architecture and most of the runtime's code. The runtime keeps
upstream's own files (README, HANDOFF, CONTRIBUTING, AGENTS, CLAUDE, docs) unchanged as
upstream context; they describe XCL, not Xenstride. The local commits were recorded under
MKR-2TL, a lab identity and one upstream contributor's cherry-picked change (see
runtime/XENSTRIDE_CHANGES.md); work was assisted by Claude Code and OpenAI Codex.

The v0.1.0 runtime export (`runtime/XENSTRIDE_EXPORT.txt`) applied only these changes to the local
commit: comments naming the private development lab read `Xenstride`; two byte-string literals
use `\0` escapes instead of raw NUL bytes; one 8-byte binary test fixture is written by its test
harness instead of being stored; a dated notice comment heads each changed file. The exported
tree was built (`cargo build --workspace --release --locked --offline`) and tested on WARP
before the notice comments were added; the release binary is built from the committed tree.

The publishable tree does not contain personal commit email addresses, old Git objects,
raw execution logs, media, game binaries, extracted shaders, dumps, keys, SDKs or caches.
Reviewed false positives of the privacy patterns are listed, bound to exact file contents,
in scripts/publication_allowlist.json. No author identity or development history has been
manufactured. A future public commit records preparation, not the date of the original
development. Copyright and licence obligations remain with each component.

These are locally developed deltas, not claims of first invention. Overlapping upstream work
is credited: the compute build-ahead is a port of XCL PR #889, the CopyFromSubresource fix a
port of XCL PR #684, and XCL PR #1007 addresses the same priority inversion.

The exact upstream module revision, local-base reconstruction and dated distribution
notices of the earlier module package are specified in xcl-gpl/PROVENANCE.json and
xcl-gpl/README.md.

## v0.4.0 — V21 public rebuild

Based exclusively on xenstride-v21 reference 9627946f20c79c786fcfce0a45211bcf5aa352f2, following fxceless base 9a9091d. The public export removes the BCPack table and its policy exemption, loads private tables through VICTORY_BCPACK_TABLES, and applies bounded source-size allowances without bypassing content checks. No V22 work is included.

The Windows executable was built offline from the extracted corresponding source using Rust 1.98.1. Final documentation and licence-notice organisation were updated afterwards; Rust/build inputs were unchanged. See docs/releases/runtime-v0.4.0-build.json for exact source-manifest and binary hashes. The original internal V21 capture uses a different binary and is not a benchmark of the public rebuild. Complete corresponding source and dependency sources are release assets; they are not the historical runtime/ workspace.

The source licence is unchanged. Upstream explicitly excludes its BCPack table from that licence; the public export does not include it. Microsoft silicon-rans provides MIT entropy-model code, but no complete redistribution grant for all upstream table sections was established. Earlier public source/binary assets inspected for v0.1.0–v0.3.0 contained no complete exact V21 table; v0.3.0 explicitly uses external tables by default.

## v0.5.0 — V25 public rebuild

Released 2026-11-29 (release assets uploaded 2026-11-29 22:21 UTC). A comparison
of the published source archive with
[fxceless/victory-fork](https://github.com/fxceless/victory-fork/tree/9a9091d180f044726463d3db819808086daeebae)
identifies `9a9091d180f044726463d3db819808086daeebae` (2026-11-27) as its
upstream base: the archive's root `README.md` is byte-identical to that commit's
README. fxceless/victory-fork at that commit is itself derived from
[Marvisak/VIctory](https://github.com/Marvisak/VIctory). The internal Xenstride
reference is `d7ba5e775d696275901367adcc2cdb38e6e17e05`, following the v0.4.0
reference `9627946f20c79c786fcfce0a45211bcf5aa352f2`.
<!-- OWNER INPUT REQUIRED: verified internal commit list from 9627946 to d7ba5e775, with dates and summaries. -->

### What changed

Against upstream `9a9091d`, the v0.5.0 source archive modifies 28 files, adds
15 files or directories and removes the embedded BCPack table
(`crates/victory-formats/src/bcpack-tables.bin`) and its policy exception.
`Cargo.toml` and `Cargo.lock` are identical to upstream. About 8,200 lines are
added and 2,000 removed, of which about 1,770 lines moved from
`crates/victory-gpu/src/host.rs` to `host/command_list.rs`. These are diff
counts, not an authorship measure.

Against the v0.4.0 source archive, v0.5.0 adds
`descriptor/view_memo.rs` and `descriptor/mirror_lab.rs`, `draw/heap_lab.rs`,
`host/{bounds,cardmem,command_list,direct,direct_lab,mixed_present_lab,pressure,producer_consumer_lab,slots,validation_lab}.rs`
and `pipeline/placed_uav_tests.rs`, all under `crates/victory-gpu/src/`.
Compute prewarming moved from `pipeline.rs` to `pipeline/prewarm.rs`. The GPU
stall watch (`stall.rs`) and compute prewarming already shipped in v0.4.0;
the descriptor view cache (`view_memo.rs`) and memory-pressure bounds for idle
pools (`host/pressure.rs`) are new in v0.5.0.

Both comparisons can be reproduced from public material: the named release
source archives and the upstream commit above.

### Errata for immutable v0.5.0 assets

The assets, tags and checksums stay unchanged. These notes correct their
documentation.

- **README.** The root `README.md` in the v0.5.0 source and Windows archives is
  the upstream fxceless README (also kept as `docs/VICTORY-UPSTREAM.md`). Its
  status and performance statements describe fxceless's test machine, not
  Xenstride. The v0.4.0 archive carried a Xenstride README instead. The public
  v0.5.0 build has no verified interactive gameplay result
  (`"gameplayValidated": false`).
- **Toolchain.** `BUILD-PROVENANCE.json` states `rustc 1.100.0`. The published
  `victory-v20.exe` (SHA-256 `6e77795b45038665baaac31f0820032b89773702c77183450b87194bb048f996`)
  embeds standard-library paths of compiler commit
  `48a229ceaefd4985c50990b14116b6d856af0985`, which is Rust 1.98.1, the version
  pinned by `rust-toolchain.toml` and recorded for v0.4.0. The declared value
  is wrong; the binary is consistent with the pin. The original build log should
  confirm this.
- **Build paths.** The executable embeds absolute paths of the build machine.
  Their values are deliberately not reproduced here. Future builds should remap
  them and compare hashes from independent build directories.
- **Source checksums.** The v0.4.0 source archive included `SOURCE-SHA256SUMS.txt`;
  the v0.5.0 source archive does not. Its integrity rests on the release-level
  `SHA256SUMS.txt`.
- **Dependency archive layout.** The v0.4.0 dependency-source archive contains a
  top-level `dependency-source/` folder; the v0.5.0 one places the crates at the
  archive root. Extract it into a folder named `dependency-source` next to the
  source folder before an offline build (see [docs/RUNTIME.md](docs/RUNTIME.md)).
- **Modification notices.** The changed files carry no dated modification
  notices (GPLv3 section 5a). The file lists above serve as the modification
  record for v0.5.0. The next source export must carry dated notices and keep
  every upstream credit, adding fxceless and its contributors.

See [release documentation](docs/releases/runtime-v0.5.0.md) and
[build record](docs/releases/runtime-v0.5.0-build.json). Documentation prepared
with AI assistance.
