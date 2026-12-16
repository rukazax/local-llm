# 02 · Roadmap: build and setup

**EN** · [Русский](../ru/02-roadmap.md) · [← README](../../README.md)

```mermaid
gantt
    title local-llm project stages
    dateFormat X
    axisFormat %s
    section Hardware
    S0. Lots check              :0, 1
    S1. Bench: base, blocks, loop :1, 2
    section Software
    S2. OS + BIOS + driver + CUDA :2, 3
    S3. Acceptance (NVLink, ECC)  :3, 4
    S4. llama.cpp + GGUF queue    :4, 5
    S5. 1Cat-LLM + NVFP4 + bench  :5, 6
    section Operations
    S6. API/UI + NAS integration  :6, 7
    S7. Models in production      :7, 8
    S8. Upgrades (RAM, NVMe, B-rig):8, 9
    section Creative
    S9. TTS service + book acceptance :9, 10
```

**S0 — Lots check.** *Status 2026-12-08: the rig is still being bought; two positions short of assembly.*
Bought: a **4-slot SXM2 NVLink carrier PCB** (with 2× 16 GB V100 for bring-up and spares),
**three V100 SXM2 32GB** cards (3 of 4 sockets, 96 GB in the pool; one arrived on an SXM2→PCIe
adapter), **Atermiter X99 Dual X99**, **2× Xeon E5-2695 v4**, 2 TB NVMe, the 12 V “2000 W” PSU with
two Pico boards, the **Ginzzu V503** case, the water loop (two 360 mm radiators, 24 fittings),
2× LGA2011-3 coolers and a metering smart socket.
Still to buy: the **fourth V100 SXM2 32GB** (~63 046 RUB) and **RAM 8× 32 GB DDR4-2400 REG ECC 2Rx4**
(~111 614 RUB in two kits). After that — 128 GB as one pool, 523 950 RUB turnkey.
Count washers/springs; haggle (sellers expect 10–20% off). Acceptance: all four 32 GB cards and all
RAM present, photos of every board taken.

**Update 2026-12-16:** 3×32 on hand, 4th card is the blocker; RAM — one 128 GB (4×32) kit ordered
15.12, a second kit is needed; board replaced with Huananzhi X99-F8D PLUS + TPM2.0 (ordered 13.12,
12 466 RUB), Atermiter is a spare. Acceptance and first-start trigger — [10-acceptance](10-acceptance.md),
details — [11-status-2026-12-16](11-status-2026-12-16.md).

**S1 — Bench assembly.** SXM2 seating per spec; X-pattern paste; 5 mm VRM pads; 24 h leak test.
Acceptance: 4 modules visible in lspci, no leaks.

**S2 — OS & stack.** UEFI + Above 4G + ReBAR; driver 580.x (frozen); CUDA 12.8 in PATH;
Python 3.12 + uv. Acceptance: `nvidia-smi -L` lists 4 GPUs.

**S3 — Hardware acceptance.** Run the acceptance script: 4 GPUs, `nvidia-smi nvlink -s` active
links, topo -m; 30-min stress → ECC counters still zero; wall-power 900–1100 W at a 250 W/card cap;
temps < 85 °C. Full checklist: [07-build-and-launch](07-build-and-launch.md).

**S4 — llama.cpp.** Build with `GGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=70`; serve GGUF with
`-ngl all --tensor-split 1,1,1,1 -fa on -ctk q8_0 -ctv q8_0`. Tune in order: offload → quant →
context → KV → FA → batch → speculation. Benchmark with llama-bench (PP and TG separately).

**S5 — 1Cat-LLM.** Run the installer `--check`, then install; target the reference numbers:
27B NVFP4 **425 tok/s single (DFlash2), 1139–1264 aggregate @8×8K** (±15%). DFlash2 for code, MTP4 for prose.

**S6 — Serving layer.** OpenAI-compatible API + token auth, web UI, task routing to the NAS/DSH
agents (code → Coder-30B, agentics → GLM-Air, vision → VL-30B).

**S7 — Operations.** Monitor temps/ECC/watts; the download schedule (01:30–19:00) is already in cron;
every new model goes through llama-bench into the models database.

**S8 — Upgrades.** Second socket + 256 GB RAM first (unlocks Flash Next and hybrid tier 2,
see [06](06-hybrid-mode.md)); NVMe as needed; an optional 2-card
“instance B” when parallel workloads appear; a 192–256 GB platform only when 128 GB is truly not enough.

**S9 — Creative layer.** *(Blocked until the rig is built: board 29 Nov, RAM not bought. Placed here so it is not forgotten; quality can be measured on any GPU/CPU, Volta only affects RTF/VRAM and fp16 stability.)* Writing and voicing sit on the finished rig ([09](09-books-writing-and-voicing.md)), but the stack is PyTorch on Volta, not only GGUF. Build a service, not a script: `POST /tts {text, voice|ref, instruct, seed}` → 48 kHz wav, and a `/health` that synthesises a real phrase — an empty `ok` lies. One venv per engine (VoxCPM2 and Qwen3-TTS want different torch builds), because breaking a working TTS mid-render is the costliest regression. Before downloading weights check Volta: `torch.cuda.get_device_capability()` → `(7, 0)` plus one short synthesis; no bf16 on Volta, fp16 everywhere and watch for NaN. Download order: VoxCPM2 → Qwen3-TTS-1.7B → TeraTTSv2 (stress + CPU fallback) → whisper-large-v3 (WER gate); F5-RU is non-commercial and stays out of the main build. Acceptance: 3–5 Russian sentences, WER < 5 %, plus RTF and VRAM; if VoxCPM2 does not run on V100, report it and fall back. A book render is a separate systemd unit (7–12 h per volume) with a block cache and a watchdog that synthesises, not one that asks `/health`.
- **23 Nov, CPU baseline:** TeraTTSv2 — RTF **0.34–0.67**, WER **1.8 %**, 2.5 GB RAM,
  automatic stress marks (checked via `normalize_text`). Measurement: [teratts-cpu-acceptance-2026-11-23](../research/teratts-cpu-acceptance-2026-11-23.md).
  TeraTTSv2 measured at RTF 0.47 with WER 1.8 % on CPU; VoxCPM2 measured on a 2080 Max-Q at
  RTF **2.20** (peak VRAM 5.46 GB, a volume ≈ 31 h) — it copes, but costs 4.7× TeraTTSv2, so the
  base engine for volumes stays TeraTTSv2 and VoxCPM2 goes to samples and trailers. The first run
  reported RTF 18.8 and that number was invalid (transformers 5.20 with torch 2.5.1 disabled
  PyTorch, and XTTS held the card so Windows spilled). It also reads digits in English and only
  understands English voice descriptions. Measurement: [voxcpm2-rtx2080-acceptance-2026-11-23](../research/voxcpm2-rtx2080-acceptance-2026-11-23.md).
**Criterion:** `/tts` returns 48 kHz wav for a Russian sentence, WER < 5 %, `/health` proves synthesis,
a chapter render runs as a unit and survives a dsh-web restart.

### `/tts` contract (agreed before any code)

`POST /tts`, JSON body:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `text` | string 1–4000 | yes | normalised text: numbers spelled out, abbreviations expanded; `<ru>` tags accepted and stripped |
| `voice` | string | no | name from `cast/voices.json`; mutually exclusive with `ref` |
| `ref` | base64 wav 6–20 s | no | cloning; legal recordings only |
| `instruct` | string ≤200 | no | Voice Design description |
| `seed` | int | no | same seed + voice + text = same wav (cache key) |
| `format` | `wav` | no | wav by default, flac optional |

Response: `200 audio/wav`, PCM s16le **48 kHz mono**, headers `X-Sample-Rate`, `X-Rtf`, `X-Engine`,
`X-Seed`. Errors: `400` — empty/oversized text or both `voice` and `ref`; `422` — engine rejected the
text (Latin in an RU field, unsupported character); `503` — model not loaded; `504` — synthesis
exceeded the timeout (120 s default).

`GET /health` synthesises "Проверка связи." through the same path and returns
`{status, engine, sample_rate, rtf, vram_mb, checks:{synth_ok, wav_bytes}}`; a bare `ok` is never
returned, `500` when synthesis fails. `GET /voices` — `[{name, engine, f0_hz, gender, notes}]`.

Units: audio 48 kHz mono s16le; RTF = synthesis seconds / audio seconds; VRAM in MB.

---
#local-llm #roadmap #setup #v100
