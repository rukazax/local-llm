# Acceptance criteria and first-start trigger (16.12.2026)

Covers the Phase 2 gate before production use; measurements go to `bench/results.md`.

| # | Criterion | Target | How |
|---|---|---|---|
| A1 | TP4 / NVLink | 4× V100 32GB in one pool; 24/24 links Active; `nvlink -e` = 0 | `00-check-gpu.sh`, `nvidia-smi topo -m` |
| A2 | RAM | 256 GB (8×32 REG ECC) seen by BIOS/OS, no errors | POST, `free -g`, `dmidecode -t memory` |
| A3 | Decode | **≥70 tok/s** TG, single stream | `40-bench.sh`, Qwen3.8-27B Q4_K_M, llama.cpp, TP4, ctx 8K, temp 0; median of 3 |
| A4 | Prefill | **≥841 tok/s** PP 2K | same run |
| A5 | Fit | weights+KV fully in 128 GB; HBM ≤31 GB/card; no OOM/offload errors | `nvidia-smi` memory query, server log |
| A6 | Thermals | GPU ≤80 °C, CPU ≤85 °C, no throttle; 250 W/card; 700–800 W at wall | `nvidia-smi dmon`, wall meter |
| A7 | Stability | 1 h of 8K generation, no Xid/ECC errors, NVLink stable | dmesg/nvidia-smi logs; `gpu-burn 300` first |
| A8 | Function | `/v1/chat/completions` answers; model passed `12-audit-model.sh`; services bound to 127.0.0.1 | curl, script, `ss -ltnp` |

70/841 tok/s are the card acceptance numbers from the seller tests (PLAN); if the benchmark model
differs, record it and change the threshold only by an explicit owner decision.

## First-start trigger (all at once)

G0 4× V100 32GB installed in the carrier (4×32 pool) · G1 256 GB RAM POSTs with RDIMM ·
G2 Huananzhi board fits the case/bench; Square ILM and 305×330 confirmed · G3 24 h loop leak test
passed · G4 BIOS: UEFI only, Above 4G, ReBAR, Node Interleaving off, PCIe Gen3 · G5 driver 580.x
and CUDA 12.8 · G6 llama.cpp built at pinned commit `f294bd8880b7f462fc6b184375d33c9bca070901`
(b13334) · G7 `00-check-gpu.sh` exit 0; GT 710 + PicoKVM console works.

Only with G0–G7: first boot → `gpu-burn 300` → `40-bench.sh` → results → Phase 3 (1Cat-vLLM, models).
On failure: record, fix, rerun; never silently lower thresholds.
