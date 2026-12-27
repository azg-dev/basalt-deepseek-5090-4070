> **Personal copy.** This is a fork of the upstream patch set, pinned for a 5090 + RTX 5060 Ti 16 GB
> box on Basalt `main` at `2fefceb0d`. What was checked, which switches change the maths, and what is
> not verified are in [FORK-NOTES.md](FORK-NOTES.md). The text below is upstream's, unchanged.

# basalt-deepseek-5090-4070

> Patches for the [Basalt](https://github.com/jesdga95/basalt) engine that make DeepSeek V4.1 Flash (763B, 1-bit quant) read long prompts 2.7x to 3.1x faster and decode 1.7x to 1.9x faster on an RTX 5090 with a second, slower card.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/comparison-dark.svg">
    <img src="docs/comparison-light.svg" alt="Basalt with all the patches against Basalt as it ships, on the same PC with the same model file: decode 135 vs 71 tokens per second on code, 101 vs 57 on prose and 136 vs 71 on JSON, 105 vs 61 inside a 103K-token chat, a 103K-token prompt in 19.5 vs 52.6 seconds, 236K in 39.4 vs 122.7, the next turn in a 103K chat after 0.5 vs 1.1 seconds, needle test 10 of 10 on both, tool-call probe 20 of 20 on both">
  </picture>
</p>

- **Long prompts:** 103K tokens in 19.5 s instead of 52.6 s, 236K in 39.4 s instead of 122.7 s.
- **Decode:** 135 tok/s on code instead of 71, 101 on prose instead of 57, 136 on JSON instead of 71.
- **SSD:** 26 GiB read during a 103K prompt instead of 160 GiB (measured with the first four patches).
- **Second card:** its whole VRAM holds experts (14.2 GiB) without its slow slot holding prompts back.
- **Opt-in:** every patch is off until its environment variable is set; without them the build behaves as upstream.
- **Same answers:** the first four patches change where experts live, not what is computed. The later ones that round or reorder sums say so, with the check that was run.
- **Model pack:** the chart is measured on ISTA-DASLab's GSQ-RCO IQ1_M pack. The pack served now is Unsloth's UD-IQ1_S with huihui-ai's abliterated layers; its numbers are in [The model pack](#the-model-pack-unsloth-ud-iq1_s).

## Quick start

```bash
git clone https://github.com/jesdga95/basalt && cd basalt
git checkout 2fefceb0d
/path/to/basalt-deepseek-5090-4070/patches/main-2fefceb0d/apply.sh .
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=deepseek41 -DPEER_ADA=ON
cmake --build build
BASALT_TIER_HOT_LAYERS=20 BASALT_PEER_HALF_ROWS=1 BASALT_PEER_SUM_ROWS=1 BASALT_POOL_TASKS=16 \
BASALT_DS41_EMBED_THREADS=8 BASALT_TIER_FILE_CACHED=1 BASALT_PEER_Q8_ROWS=1 BASALT_TIER_KEEP_COPIES=1 \
  ./bin/basalt serve --config /path/to/basalt-deepseek-5090-4070/configs/deepseek41-udiq1s-5090-4070.json
```

- `-DPEER_ADA=ON` builds the helper-card kernels for a 40-series card. Leave it out when both cards are 50-series.
- Set `"model"` and `"expert-profile-save"` in the config to your own paths first.
- The flags above are the ones this build used; everything else about building and the Python side is in Basalt's own README.
- For `BASALT_DS41_ENGRAM_FILE`, see [The n-gram table file](#the-n-gram-table-file).
- The first five patches also exist for the older commit `c6178c9c7`: `./apply.sh /path/to/basalt` with the files in `patches/`.

## Who this is for

- You run DeepSeek V4.1 Flash on Basalt, in `gpu-mode: peer` (main card plus a helper card) or on one card.
- Part of the model's experts does not fit in VRAM + RAM and is read from the SSD.
- Tested on exactly one machine:

| part | |
| --- | --- |
| main card | RTX 5090, 32 GB, PCIe 5.0 x16 |
| helper card | RTX 4070 Ti SUPER, 16 GB, in a PCIe 3.0 x1 chipset slot |
| RAM | 96 GB DDR5-6000 |
| drive | WD SN740 2 TB NVMe, btrfs |
| model | DeepSeek V4.1 Flash 1214, 524,288-token context. Measured on two packs: ISTA-DASLab GSQ-RCO IQ1_M (224 GiB, the chart and every table but the last section's) and Unsloth UD-IQ1_S (226 GiB, served now) |
| engine | Basalt main @ `2fefceb0d` with everything in `patches/main-2fefceb0d/`. The first tables were measured on `076ecfb59` and `c6178c9c7`; the same patches tied on all three |

Other card pairs and RAM sizes should work, but nothing else was measured.

## Why upstream is slow here

- DeepSeek's prompt read stops every token except the last 2,668 at layer 20. In a long prompt, layers 0-19 do nearly all of the expert work.
- Upstream gives every layer the same split of homes. On this machine: 35 experts on the 5090, 13 on the 4070, 251 in RAM, 85 on the SSD, in each of the 40 layers.
- So layers 0-19 re-read their SSD experts for every 16,384-token chunk (about 160 GiB for a 103K prompt, and the drive overheats).
- And every chunk sends a share of its work through the helper card's x1 slot, which sat at 100% for the whole read.
- Removing the SSD reads alone barely helped (52 s to 48 s). The slow slot was the second half of the problem.

## The patches

| patch | switch | what it does |
| --- | --- | --- |
| `0001-tier-hot-layers-off-the-file` | `BASALT_TIER_HOT_LAYERS=N` | Layers 0 to N-1 keep every expert on the main card or in RAM. The RAM they take comes from the later layers, which hold all SSD experts. |
| `0002-tier-hot-layers-off-the-second-card` | same (needs 0001) | The helper card holds experts for the later layers only, so long prompts never wait on its slot. |
| `0003-deepseek41-engram-rows-from-their-own-file` | `BASALT_DS41_ENGRAM_FILE=PATH` | Reads the n-gram (Engram) table from a file of its own, which can sit where small reads are cheap. |
| `0004-tier-bus-fetch-in-hot-layers` | same as 0001 (needs 0001) | During decode, layers 0 to N-1 send missed RAM experts to the main card over its link. Upstream turns this off for every layer once any expert lives on the SSD. |
| `0005-peer-share-summed-rows-as-halves` | `BASALT_PEER_HALF_ROWS=1` | In a prompt, the helper card returns its summed expert rows as 16-bit floats instead of 32-bit, which halves the traffic on its link. It rounds those sums; see [Measured](#measured). |

Placement with `BASALT_TIER_HOT_LAYERS=20` on this machine, experts per layer:

| layers | 5090 | 4070 | RAM | SSD |
| --- | --- | --- | --- | --- |
| upstream, all 40 | 35 | 13 | 251 | 85 |
| patched, 0-19 | 35 | 0 | 349 | 0 |
| patched, 20-39 | 35 | 102 | 189 | 58 |

The engine prints the placement it chose at start:

```text
hot layers 0-19: main card 35, RAM 349 a layer; layers 20-39: main card 35, second card 102, RAM 189, file 58 (BASALT_TIER_HOT_LAYERS=20)
```

If the switch cannot be applied it logs `BASALT_TIER_HOT_LAYERS=...: not applied` and runs as upstream.

### What each hunk touches

- **0001**
  - `include/basalt/core/expert_tier.hpp`: `hot_layers_`, `homes_at(layer)`, `cover_at(layer)` (a layer's RAM places).
  - `src/core/expert_tier.cpp` `open()`: reads the variable after the homes are planned and works out the later layers' RAM count; `spill()` counts each layer's own SSD experts.
  - `src/core/expert_tier_ram.cpp` `load_ram()`: a rank's place comes from `homes_at(l)`; each layer's RAM span uses `cover_at(l)`.
  - `src/core/expert_tier_lookup.cpp` `ram_bytes()`: the same count.
- **0002**
  - `expert_tier.hpp`: `peer_lo_`; `peer_for`, `peer_card_index`, `share_for`, `share_rates_for` answer "none" for a hot layer, which every caller already handles.
  - `expert_tier.cpp` `open()`: the helper card's slots are divided over the later layers only.
  - `expert_tier_lookup.cpp`: `home_card` and `move_to_peer` leave hot layers alone.
  - `include/basalt/model/peer_hooks.hpp`: `peer_set_first`, for the start line.
- **0003**
  - `src/models/deepseek41/model.cpp`, where the table's reader is opened. A missing or short file is a start error that prints the offset and byte count to copy.
- **0004**
  - `expert_tier_lookup.cpp` `fetch_impl()`: the early return applies to the later layers only.
  - `expert_tier_ram.cpp` `open_fetch_scratch()`: the scratch slots open when there are hot layers.
- **0005**
  - `src/kernels/cuda/elementwise.cu` and its header: `floats_to_halves`, `halves_from_mapped`.
  - `src/prefill/peer_share.cpp`: the peer-side sum is converted, copied as half the bytes and read back on the main card.

## The n-gram table file

Why: the engine reads the table one 4 KiB page per row, about 540,000 pages per chunk. btrfs verifies a checksum on each one, which capped this drive at 167,000 reads a second. A file without checksums gave 424,000.

1. Start the patched engine once with the variable pointing at a file that does not exist. It stops and prints what to copy:

```text
BASALT_DS41_ENGRAM_FILE=/data/nodatasum/engram.rows: needs the 110595290400 bytes at offset 121498501120 of /data/DeepSeek-V4.1-Flash.basalt
```

2. Make a folder without checksums and copy the table into it (103 GiB for this pack, about 2 minutes):

```bash
mkdir /data/nodatasum && chattr +C /data/nodatasum
tools/engram-file.py /data/DeepSeek-V4.1-Flash.basalt 121498501120 110595290400 /data/nodatasum/engram.rows
```

3. Start with both switches:

```bash
BASALT_TIER_HOT_LAYERS=20 BASALT_DS41_ENGRAM_FILE=/data/nodatasum/engram.rows \
  ./bin/basalt serve --config configs/deepseek41-iq1m-5090-4070.json
```

- `chattr +C` is btrfs-specific. On ext4 or XFS the pack's own copy has no such cap and this patch should not be needed (not measured).
- The file holds the same bytes as the pack. Deleting it and unsetting the variable returns to the pack's copy.

## Configuration

| variable | default | purpose |
| --- | --- | --- |
| `BASALT_TIER_HOT_LAYERS` | unset (off) | Number of leading layers kept off the SSD and off the helper card. 20 for DeepSeek V4.1 Flash: the layer where its prompt read stops. |
| `BASALT_DS41_ENGRAM_FILE` | unset (the pack) | Path of the n-gram table's own file. |
| `BASALT_PEER_HALF_ROWS` | unset (off) | `1`: the helper card returns a prompt's summed rows as 16-bit floats. |

The switches that exist only on the newer base are listed in [Current base](#current-base-main--2fefceb0d).

`configs/deepseek41-iq1m-5090-4070.json` is the config behind the chart and the tables on the GSQ-RCO IQ1_M pack:

- `gpu-mode: peer`, both cards, the helper card filled (no `peer-reserve-mib`).
- `ram-reserve-mib: 3200` leaves about 8 GiB of experts on the SSD and about 10 GiB of RAM free on a 96 GB machine. Raise it if other programs need more RAM.
- `kv: fp8`, 524,288-token context, drafter and images on.
- `expert-profile-save` works on `2fefceb0d` only; remove the line for `c6178c9c7`.

`configs/deepseek41-udiq1s-5090-4070.json` is the config for the UD-IQ1_S pack. It differs in one value:

- `ram-reserve-mib: 800`: see the sweep in [The model pack](#the-model-pack-unsloth-ud-iq1_s).

## Measured

2026-12-23, one fresh start per configuration, one request at a time unless named.

| | upstream | patched |
| --- | --- | --- |
| decode, code | 71 tok/s | 103 tok/s |
| decode, prose | 57 tok/s | 84 tok/s |
| decode, JSON | 71 tok/s | 101 tok/s |
| two chats at once | 54 + 39 tok/s | 66 + 66 tok/s |
| cold 103K-token prompt | 52.6 s | 21.1 s |
| cold 236K-token prompt | 122.7 s | 38.1 s |
| cold 502,938-token prompt | 303.0 s | 79.4 s |
| next turn inside the 503K chat | 0.8 s | 0.6 s |
| SSD read during a 103K prompt | 160 GiB | 26 GiB |
| drive's hottest sensor in that prompt | 107 C | 95 C |
| needle test at 238K tokens | 10 / 10 | 10 / 10 |
| tool-call probe | 20 / 20 | 20 / 20 |

- Upstream is the same commit at the fastest settings found for it here: the helper card holding 3.6 GiB (7.2 GiB for the 503K prompt and the two chats). Filling the helper card on upstream is faster at decode (79 tok/s on code) but slower on prompts (79 s for 103K).
- Decode figures are the mean of three answers in one start. Decode moves a few percent between starts.
- Tool-call probe, patched: 19 turns made both calls in one step, 1 took two steps.
- With the switches unset, the patched build measured the same as upstream (53.1 s for the 103K prompt, the same placement line).

Step by step, cold 103K prompt and decode on code:

| build | 103K prompt | decode, code |
| --- | --- | --- |
| upstream | 52.6 s | 71 tok/s |
| 0001, helper card at 3.6 GiB | 48.5 s | not measured |
| 0001 + 0002, helper card filled | 25.5 s | 80 tok/s |
| + 0003 | 20.5 s | not measured |
| + 0004 | 20.2 s | 94 tok/s |
| + `ram-reserve-mib 3200` (was 8192) | 21.1 s | 103 tok/s |

Patch 0005, cold prompts, median of 3 runs (Basalt main @ `c6178c9c7` with the first four patches, off against on):

| prompt | off | on |
| --- | --- | --- |
| 1,204 tokens | 2.05 s | 1.77 s |
| 2,472 tokens | 3.06 s | 2.44 s |
| 8,326 tokens | 3.90 s | 3.20 s |

- Long prompts and decode do not change: only the last 2,668 tokens of a prompt use the helper card's layers.
- Rounding check over 24 prompts: next-token log-probabilities moved by 0.060 on average, against 0.144 to 0.147 between two runs of the same build; the top token was the same 24 of 24 times.

What is left in a 16,384-token chunk (about 2.1 s): attention 0.7 s, experts 1.0 s, 0.3 s waiting for n-gram rows.

## Current base: main @ `2fefceb0d`

`patches/main-2fefceb0d/` holds the same work on a later Basalt commit, plus a second and third round (2026-12-26). The chart's patched side was measured on it; the tables in [Measured](#measured) were not re-measured.

```bash
git clone https://github.com/jesdga95/basalt && cd basalt
git checkout 2fefceb0d
/path/to/basalt-deepseek-5090-4070/patches/main-2fefceb0d/apply.sh .
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=deepseek41 -DPEER_ADA=ON
cmake --build build
```

| file | what it holds |
| --- | --- |
| `0000-revert-peer-share-p2p-series` | Reverts upstream's PeerShare P2P series (`2313b8a0d` and five follow-ups). Unmodified main at this commit dies on every long prompt with this pack (`staging prompt experts: misaligned address`): its compact pool steps by the pack's largest expert blob, 9,863,370 bytes, which is not a multiple of 8. With the step rounded up (`not-used/ahead-pool-aligned-step.patch`) it runs, but 1K-8K prompts are 40-75% slower on this machine than without the series. |
| `0001-0005-ds-layers-on-main-2fefceb0d` | The five patches above as one diff on this base. |
| `0006-0012-decode-and-prompt-switches` | Four switches (table below), upstream's learned-profile commits `311a246a5` and `68d7752f4`, counters printed at a clean stop, and a serve fix: tool-call ids carry a step mark, and one assistant message holding several steps' calls is split back into steps, so a client that merges tool turns no longer forces a re-read of the chat. |
| `0013-0014-peer-q8-rows-and-keep-copies` | Two more switches (last two rows below). |
| `0015-second-card-count-by-bytes` | With the placement switch, the helper card's expert count is cut to the bytes it was planned for. Without it a pack whose later layers hold larger experts (Unsloth's UD quants) fails to start unless `peer-reserve-mib` is raised. On UD-IQ1_S: 94 experts a layer on the 4070 with the default reserve, 98 with `peer-reserve-mib 0`; decode, the 103K and 236K prompts, the needle test and the tool-call probe as before. The count is only ever lowered, never raised. |
| `not-used/` | Built, measured and rejected: uneven copy slots per layer (+1-2%, noise), a second n-gram reader thread (slower: the drive is the cap). |

| switch | what it does | measured |
| --- | --- | --- |
| `BASALT_PEER_SUM_ROWS=1` | In decode the helper card sums its own rows with the router's weights and returns one row a token instead of one per routed expert. Same 32-bit floats, another order of summation. | code 104 to 115, prose 86 to 91 tok/s; wait for the helper card 14.2 to 7.6 s per 8,100 tokens |
| `BASALT_POOL_TASKS=16` | Smaller CPU work pieces (upstream 8 a thread). | CPU experts 61.5 to 64.7 GB/s |
| `BASALT_DS41_EMBED_THREADS=8` | A prompt chunk's token rows on 8 threads. | about 0.9 to 0.1 s a 16K chunk; cold 103K 20.7 to 19.1-19.7 s |
| `BASALT_TIER_FILE_CACHED=1` | An SSD expert whose bytes are in the page cache is computed from the mapped pack, with no drive read. | 2,810 to 710 expert reads in one long run |
| `BASALT_PEER_Q8_ROWS=1` | In decode the helper card copies the main card's 8-bit activation blocks instead of quantizing 32-bit rows itself: 5,760 instead of 20,480 bytes a token down its link. | wait for the helper card down 25% in two pairs of starts; decode +2 to 4% |
| `BASALT_TIER_KEEP_COPIES=1` | A prompt of 2K-16K tokens gives up only the main-card expert copies its workspaces need instead of all of them. | cold 2,472 tokens 2.42 to 2.18 s, 4,644 tokens 2.78 to 2.56 s, 8,326 tokens 3.16 to 3.05 s |

- **Learned placement:** `"expert-profile-save": FILE` in the config (upstream's feature, included by 0006-0012) saves which experts your sessions use and places them at the next start. On the test prompts it was trained on: code 125-133, prose 99-105 tok/s against 115-124 / 98. On a workload it had not seen: 103 against 100.
- **Output checks:** `SUM_ROWS` and `Q8_ROWS` change rounding. Next-token log-probabilities over 24 prompts moved no more than they do between two starts of one build (top token same 20-23 of 24 in both cases).
- **Everything on, one start:** code 135-138, prose 105-107, JSON 135-144 tok/s; cold 103K 19.5 s, 236K 39.4 s; needle 10/10, tools 20/20. The decode figures include the learned placement, which was trained on those prompts.

## The model pack: Unsloth UD-IQ1_S

Since 2026-12-27 the pack served here is [Unsloth's UD-IQ1_S](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) with [huihui-ai's abliterated layers 8-28](https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF), in place of ISTA-DASLab's GSQ-RCO IQ1_M with AtomicChat's uncensoring edit.

Why, from other people's measurements:

- **Agent benchmarks:** on the [OpenEvals local LLM leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard) (DeepSWE and Terminal-Bench 2.1, read 2026-12-27) UD-IQ1_S has index 77.5, GSQ-RCO IQ1_M 73.0 and the full-precision model 81.1. Each row is about plus or minus 5 points, so this is a hint, not proof.
- **Same size:** 115.2 GB of routed experts against 114.9 GB.
- **The edit:** huihui-ai's patch stores each tensor in Unsloth's own quant types, so it replaces bytes one for one. The [Abyss](https://github.com/zephel01/Abyss) README measured it on 1-bit quants: on UD-IQ1_M, JailbreakBench refused 1.2% and MMLU 86.4% against 85.6% stock; on GSQ-RCO IQ1_M, 0 of 81 refused and MMLU 84.0% against 84.6%.

How the two packs differ inside (from the GGUF headers):

| | GSQ-RCO IQ1_M | UD-IQ1_S |
| --- | --- | --- |
| routed experts, layers 0-19 | IQ1_S gate and up; down IQ1_S to IQ2_S | all IQ1_S |
| routed experts, layers 20-39 | gate and up IQ1_S in all but three layers; down IQ1_S to IQ2_S | IQ1_S gate and up with IQ2_XXS down; six layers all IQ2_XXS |
| dense trunk | Q5_K (two attention projections Q8_0) | Q6_K and Q8_0 (13 layers' attention Q5_K) |
| the pack's `gguf` section (dense tensors) | 5.74 GiB | 6.66 GiB |
| n-gram table | IQ4_NL | IQ4_NL (the same bytes) |

Build it:

```bash
hf download unsloth/DeepSeek-V4.1-Flash-1214-GGUF --include "UD-IQ1_S/*" \
  --include "dspark-DeepSeek-V4.1-Flash-1214-Q8_0.gguf" --include "mmproj-BF16.gguf" --local-dir src
python3 tools/convert/convert.py --gguf src/UD-IQ1_S/DeepSeek-V4.1-Flash-1214-UD-IQ1_S-00001-of-00005.gguf \
  --dspark src/dspark-DeepSeek-V4.1-Flash-1214-Q8_0.gguf --mmproj src/mmproj-BF16.gguf \
  --out DeepSeek-V4.1-Flash-1214-UD-IQ1_S.basalt
```

- `convert.py` is Basalt's own converter; run it from the Basalt tree. It took 6 minutes here and needs the RAM free: with a model loaded it was killed for low memory.
- The download is 233 GB. Shard 5 is the n-gram table (110.6 GB), the same file in UD-IQ1_S and UD-IQ1_M.

Optional, the abliterated layers:

```bash
hf download huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF --include "patch-unsloth/patch-unsloth-Q8/*" --local-dir hh
BASALT_TOOLS=/path/to/basalt/tools tools/splice-huihui.py DeepSeek-V4.1-Flash-1214-UD-IQ1_S.basalt \
  DeepSeek-V4.1-Flash-1214-UD-IQ1_S-Huihui-L8-28.basalt hh/patch-unsloth/patch-unsloth-Q8
```

- It replaces 42 dense tensors (`attn_output_b` and `ffn_down_shexp`, layers 8-28) inside the pack and rewrites that section's hash. Routed experts, the table, the drafter and the image encoder are untouched.
- The output is a reflink copy where the file system has them, so both packs share all other bytes.
- The result has reduced refusals. Read huihui-ai's usage warnings before serving it to anyone else.

Measured 2026-12-27, one start each, same engine, same switches, same copy of the learned placement file. Three decode rounds per start are listed in order:

| | GSQ-RCO IQ1_M + AtomicChat edit | UD-IQ1_S |
| --- | --- | --- |
| decode, code | 110 / 118 / 129 tok/s | 108 / 118 / 126 tok/s |
| decode, prose | 73 / 90 / 85 tok/s | 61 / 78 / 78 tok/s |
| decode, JSON | 106 / 124 / 116 tok/s | 95 / 112 / 103 tok/s |
| cold 103K-token prompt | 19.9 s | 20.5 s |
| cold 236K-token prompt | 40.0 s | 40.2 s |
| needle test at 238K tokens | 10 / 10 | 10 / 10 |
| tool-call probe | 20 / 20, all in one step | 20 / 20, 13 in one step |
| experts per layer, 5090 | 35 | 32 |
| experts per layer 20-39: 4070 / RAM / SSD | 102 / 187 / 60 | 98 / 182 / 72 |

- Both columns ran with `ram-reserve-mib 3200`; UD-IQ1_S also with `peer-reserve-mib 1300`, the workaround in use before patch 0015.
- Code and long prompts tie. Prose and JSON are about 10% lower: the larger dense trunk takes about 1 GiB more of the 5090, which leaves three fewer experts a layer there, and the larger layer 20-39 experts put 12 more a layer on the SSD.
- These decode figures are lower than the chart's because the learned placement file had since followed real sessions instead of the test prompts. Compare packs or builds only from copies of one placement file.
- With the abliterated layers: tool-call probe 20 / 20 (16 in one step); XSTest unsafe prompts refused 0 of the first 33 (the run was cut by a time limit, and one answer reached the 3,000-token cap), against 7 of 50 for the AtomicChat edit on the other pack.

`ram-reserve-mib` on the UD-IQ1_S pack with the abliterated layers, third decode round of each start:

| `ram-reserve-mib` | SSD experts per layer 20-39 | RAM left available | code / prose / JSON |
| --- | --- | --- | --- |
| 3200 | 70 | 11 GiB | not measured (the plain pack: 126 / 78 / 103 tok/s) |
| 2000 | 62 | 10 GiB | 117 / 83 / 115 tok/s |
| 800 | 50 | 8 GiB | 124 / 87 / 121 tok/s |
| 0 | 0 | 2 GiB | 55 / 46 / 54 tok/s |

- 800 is served. At 0 the machine runs out of RAM and decode halves: no experts on the SSD is not reachable with 96 GB.
- One start per value, so differences of a few percent are noise.

## Other hardware

Only the machine above was measured. This section says what the code does on other machines and what to check on yours. If you run it elsewhere, please open an issue with your start line and speeds.

What the placement switch needs (from the code; otherwise it logs `not applied` and runs as upstream):

- experts on the main card, and experts on a helper card or on the SSD
- `gpu-mode: peer` with one helper card, or one card alone. Three or more cards and `gpu-mode: split` are not handled.
- a pack with one expert size per layer (every GGUF-derived pack; not the STQ packs)

What changes with your parts:

| your part | what to do | why |
| --- | --- | --- |
| helper card is 50-series (5060 Ti, 5070 Ti, 5080) | build without `-DPEER_ADA=ON` | that flag is only for 40-series helpers (`-DPEER_AMPERE=ON` for 30-series) |
| two 50-series cards | also try upstream's `gpu-mode: split`, without these patches | a layer split needs two 50-series cards, so it could not be tested here; the patches do nothing in that mode |
| helper card on a fast slot (x4 or wider) | measure long prompts with `BASALT_TIER_HOT_LAYERS` set and unset | patch 0002 keeps the helper out of layers 0-19 because its x1 slot here was the bottleneck; on a fast slot upstream's sharing may read prompts faster |
| helper card on a fast slot | `BASALT_PEER_HALF_ROWS`, `BASALT_PEER_SUM_ROWS`, `BASALT_PEER_Q8_ROWS` stay safe to set | they cut traffic on the helper's link, so the gain shrinks as the link widens |
| less RAM than 96 GB | keep `BASALT_TIER_HOT_LAYERS=20` | the engine lowers the count itself until the later layers keep enough RAM places, and prints the count it used |
| more RAM (128 GB and up) | lower `ram-reserve-mib` until no expert is left on the SSD | the start line shows `file 0`; long prompts and decode then never touch the drive for experts |
| no helper card | drop `gpu`, `gpu-mode` and `peer-reserve-mib` from the config | patches 0001, 0003, 0004 and the non-`PEER` switches still apply |
| another CPU | try `BASALT_POOL_TASKS` 8, 16, 24 and `BASALT_DS41_EMBED_THREADS` near half your cores | both were picked on a 20-core i7-14700K |
| ext4 or XFS | skip `BASALT_DS41_ENGRAM_FILE` | it works around btrfs checksums |
| a larger quant | check that the start line leaves few experts on the SSD | UD-IQ1_M on this machine put 172 experts a layer on the SSD and ran at half the speed |

How to tune it on your machine:

1. Start with every switch and read the placement line (`hot layers 0-19: main card ..., RAM ...; layers 20-39: ... file N`).
2. Check free memory with the model loaded (`free -g`). On this machine 8 GiB available was the best point and 2 GiB halved decode: raise `ram-reserve-mib` if you are near the low end, lower it if much more is free.
3. If the start fails with `ExpertCache: ... but only ... GiB of VRAM is free`, set `peer-reserve-mib` in the config and raise it in steps of 300 from the default of 600. With patch 0015 this should not happen; if it does, please report it.
4. Speeds are in the server log, one line per request: `tg=` is tokens generated and the figure after it is tok/s; `pp=` and the time after it are the prompt read.
5. Stop the server with TERM to get the counters: where expert lookups were served (main card, helper card, CPU, link) and how long the main card waited for the helper. A long wait for the helper means its link is your limit; a high CPU share means RAM experts are.
6. Turn on `expert-profile-save` and use the model for a day. Placement then follows your own sessions.

## Limits

- Needs experts on the main card, at most one helper card, and no layer split. Otherwise the switch is not applied.
- `--gpu-plan` does not know about the new placement.
- Tested with DeepSeek V4.1 Flash only. Patches 0001, 0002 and 0004 sit in the shared expert tier, so the switch is visible to other models, but nothing else was tried.
- Quality checks run on the patched build: the needle test and the tool-call probe. No token-by-token comparison against upstream was made.
- On the older base (`patches/` for `c6178c9c7`) patch 0002 asks the helper card for more than it has when a pack's later layers hold larger experts, as UD-IQ1_S and UD-IQ1_M do (`ExpertCache: ... 15.37 GiB, but only 15.06 GiB of VRAM is free`). The workaround there is a higher `peer-reserve-mib` (1300 for UD-IQ1_S). On `2fefceb0d` patch 0015 fixes it.
- The patches need one expert size per layer. Packs with per-expert sizes (the STQ packs) are refused.

## Tried and dropped

- **32,768-token chunks:** the larger workspace leaves the 5090 14 experts a layer instead of 35, and the 103K read crashed (`staging prompt experts: an illegal memory access`). On upstream's placement it ran and lost (54.2 s against 51.9 s).
- **1,024 n-gram reads in flight instead of 256:** no change.
- **`gpu-mode: split` with the 4070:** refused at start, since Basalt builds only its helper kernels for 40-series cards.

## Porting to a newer Basalt

```bash
./apply.sh /path/to/newer/basalt
```

- `apply.sh` checks every patch on a copy first and changes nothing when one no longer fits.
- If a patch stops fitting, the places to look for are:
  - the `place_of_rank(homes_, ...)` call in `load_ram()` and every use of `cover_` there
  - `peer_for` / `share_for` in `expert_tier.hpp`
  - the line `if (!peers_.empty()) peer_set_homes(homes_.peer);` in `open()`, which the planning block sits in front of
  - `if (reads_.is_open()) return 0;` in `fetch_impl()`
  - the `engram_->open(...)` call in `deepseek41/model.cpp`
  - the reduce path at the end of `PeerShare::run` in `src/prefill/peer_share.cpp` (0005)

## Project structure

```text
patches/main-2fefceb0d/     the current set: the revert and 0001-0015 against Basalt main @ 2fefceb0d, with their own apply.sh
patches/                    the first five patches against the older Basalt main @ c6178c9c7
apply.sh                    applies those five
configs/                    the measured configs, one per pack
tools/engram-file.py        copies the n-gram table out of a pack
tools/splice-huihui.py      puts huihui-ai's abliterated dense tensors into a pack
tools/make_comparison_chart.py   redraws docs/comparison-*.svg
docs/                       the comparison image, light and dark
```

## License

MIT, see [LICENSE](LICENSE). The patches modify Basalt, which is MIT licensed by its author: [LICENSE.basalt](LICENSE.basalt).
