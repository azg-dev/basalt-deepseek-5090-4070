# Personal copy: what this is, what was checked, what is not verified

Fork of [ExTV/basalt-deepseek-5090-4070](https://github.com/ExTV/basalt-deepseek-5090-4070) at
`6928ca2a0d` (2026-12-27 11:54:40Z), kept for Ash's rig: RTX 5090 32 GB main card, RTX 5060 Ti 16 GB
helper, 128 GB RAM, DeepSeek V4.1 Flash 1214 on Basalt. The patch files, configs, tools and README are
upstream's, unmodified. Only this file and the banner line at the top of `README.md` were added.

## Base and how it was pinned

| item | value |
| --- | --- |
| engine | upstream `jesdga95/basalt`, commit `2fefceb0dcd50710da6e6532f25b6755dd2859f3` (2026-12-22 15:16:34 -0500, "kernels/cpu: enable selected single-token AVX2 down rows") |
| patch set | `patches/main-2fefceb0d/`, applied in the order `apply.sh` runs them: 0000, 0001-0005, 0006-0012, 0013-0014, 0015 |
| older base | `patches/` (four patches for `c6178c9c7`) is upstream's, kept as-is, not used here |

Checked on 2026-12-27: a clean checkout of `2fefceb0d` takes all five stages of `apply.sh` without a
reject, ending at **61 files changed, 1,218 insertions, 1,715 deletions**. No build and no GPU run
(no CUDA toolchain, and the engine needs CMake 3.24 or newer).

Relationship to the rest of the Basalt work here:

- The production install stays **Basalt 0.6.2**. Nothing in this fork is merged into it, and the patch
  set does not target it; it targets upstream `main` at `2fefceb0d`.
- `azg-dev/basalt` (the existing personal fork, `main` at `2f0ccd71`) is untouched. This is a separate
  build tree on a separate upstream commit, for the DeepSeek 1214 placement problem only.
- DeepSeek 1214 is a different model from the Mistral 5 Nano / Glimmer work in the other forks.

## The revert is not optional

`0000-revert-peer-share-p2p-series.patch` always applies. It reverts upstream's PeerShare P2P series
(`2313b8a0d`, `7e46c9cb8`, `9a1dc16de`, `3b08dabad`, `4921df0fe`, `042045868`) and deletes upstream
files with it, including `tests/prefill/peer_share_parity.cu` (398 lines), `src/prefill/peer_share_bufs.cpp`
and parts of `tests/core/expert_tier_grow_test.cpp`. Only the env-var switches below are opt-in; the
revert is in every build of this tree.

Checked on 2026-12-27: applying `0000` to `2fefceb0d` gives a byte-identical tree to
`git revert -n` of exactly those six commits, in that reverse order. So the largest patch (132 KB)
carries the upstream revert and nothing else. Upstream's own claim that unmodified `main` at this
commit dies on long prompts with this pack (`staging prompt experts: misaligned address`) is **not**
reproduced here; it needs a GPU and the pack.

If a build wants upstream's PeerShare series back, use plain upstream `main`, not this tree.

## Switches: which ones change the maths

All of them are environment variables, all default off, and with none set the build behaves as upstream
(upstream's own check: 53.1 s against 52.6 s for the 103K prompt, same placement line).

| switch | patch | effect on what is computed |
| --- | --- | --- |
| `BASALT_TIER_HOT_LAYERS=N` | 0001, 0002, 0004 | **none**. Moves where experts live and keeps the helper card out of layers 0..N-1 |
| `BASALT_DS41_ENGRAM_FILE=PATH` | 0003 | **none**. Reads the n-gram table from its own file |
| `BASALT_TIER_FILE_CACHED=1` | 0006-0012 | **none**. Page-cache check before a drive read |
| `BASALT_TIER_KEEP_COPIES=1` | 0013-0014 | **none**. Fewer copy slots for 2K-16K prompts |
| `BASALT_POOL_TASKS`, `BASALT_DS41_EMBED_THREADS` | 0006-0012 | **none**. Threading only |
| 0015 | 0015 | **none**. Caps the helper card's expert count by bytes |
| `BASALT_PEER_HALF_ROWS=1` | 0005 | **rounds**. Prompt sums come back as 16-bit floats instead of 32-bit |
| `BASALT_PEER_SUM_ROWS=1` | 0006-0012 | **reorders**. Same 32-bit floats, summed in another order |
| `BASALT_PEER_Q8_ROWS=1` | 0013-0014 | **changes rounding**. Helper reads the main card's 8-bit activation blocks instead of quantizing 32-bit rows |

Upstream's own parity checks for the three rounding ones: `HALF_ROWS` moved next-token log-probabilities
by 0.060 on average over 24 prompts against 0.144-0.147 between two runs of the same build, top token
identical 24 of 24. `SUM_ROWS` and `Q8_ROWS` moved no more than between two starts of one build, top
token identical 20-23 of 24. Both builds scored needle 10/10 and tool calls 20/20 at 238K tokens. These
are the author's numbers on his machine, not reproduced here, and a log-probability check is not a
task-level quality check. For a parity-strict comparison, leave the three rounding switches off and
measure the placement switches alone first.

## On a 5060 Ti helper, not a 4070 Ti Super

Upstream measured one machine only: 5090 at PCIe 5.0 x16 plus a 4070 Ti Super in a **PCIe 3.0 x1**
chipset slot. Patch 0002 exists because that x1 slot was the bottleneck. Per upstream's own table for
other hardware:

- build **without** `-DPEER_ADA=ON`; that flag is for 40-series helpers only.
- the 5060 Ti sits on a wider slot, so measure long prompts with `BASALT_TIER_HOT_LAYERS` set **and**
  unset; upstream's sharing may read prompts faster there.
- two 50-series cards can also use upstream's `gpu-mode: split`, where these patches do nothing. Worth
  one run as the reference point before tuning anything here.
- with 128 GB, lower `ram-reserve-mib` until the start line prints `file 0`; upstream's own advice is
  that this, not a patch, is the biggest lever when the pack still spills experts to the SSD.

## Supply-chain read of the upstream repo (2026-12-27)

25 files, ~111 KB, no binaries (the two SVGs are the comparison chart), MIT (`LICENSE`; `LICENSE.basalt`
is Basalt's own MIT text).

- `apply.sh` runs only `git apply --check`, `git apply`, `patch --dry-run` and `patch`, in a `mktemp -d`
  work area it removes on exit. No `curl`, no downloads, no privilege use.
- No network calls, no `eval`, no obfuscation, no base64 blobs anywhere in the repo.
- `tools/engram-file.py` copies a byte range out of a local pack; `tools/splice-huihui.py` rewrites
  tensors inside a local pack and calls `cp`; `tools/make_comparison_chart.py` writes the SVG. All local.
- The patched engine source adds no `system`, `popen`, `exec*`, `fork` or network code (checked across
  the whole diff).
- One defect, documentation only: upstream's `LICENSE` says the patches modify **Strata** and points at
  `LICENSE.strata`, which is not in the repo. The patches modify Basalt. Left as upstream wrote it.

## Not verified

- No build and no run. Every speed, prompt-time, SSD-traffic and quality number in `README.md` is the
  author's, from one machine, one pack at a time, one request at a time.
- The `misaligned address` crash that motivates the revert is not reproduced.
- Nothing here says how much of the gain survives on a 5060 Ti on a wider slot, on 128 GB of RAM, or on
  the UD-IQ1_S pack with abliterated layers.

## Build (as upstream documents it)

```bash
git clone https://github.com/jesdga95/basalt && cd basalt
git checkout 2fefceb0d
/path/to/this/repo/patches/main-2fefceb0d/apply.sh .
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=deepseek41
cmake --build build
```

Then set `"model"` and `"expert-profile-save"` in `configs/deepseek41-udiq1s-5090-4070.json` and add the
switches you have decided on. Start with the placement switch alone, read the placement line, then add
the traffic switches one at a time.
