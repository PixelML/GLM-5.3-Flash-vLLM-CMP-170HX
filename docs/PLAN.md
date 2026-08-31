# Candidate matrix — GLM-5.3-Flash on 4x CMP 170HX (vLLM-native)

Status of this document: planning only. **Nothing has been downloaded and nothing has been run.** Every number below is labeled `inferred` or `externally reported`; there are no `measured-on-CMP` results. All candidates are **UNTESTED**.

Source origin: https://github.com/PixelML/GLM-5.3-Flash-vLLM-CMP-170HX (this repo). Evidence repo: https://github.com/PixelML/GLM-5.3-Flash-CMP-170HX. Tracking issue: https://github.com/seanphan/pixelml/issues/66.

## GPU work gate

GPU work is hard-gated until **both** hold:

1. PixelML/GLM-5.3-Flash-CMP-170HX **PR 7** merges.
2. The four-card lease is explicitly released on https://github.com/seanphan/pixelml/issues/64.

Until then: no downloads, no loads, no node access.

## Execution rules

- One candidate at a time. No co-tenancy of the node or of `/library`.
- Storage gate per [AGENTS.md](../AGENTS.md): `/library/models` only; verify rw mount, capacity, and identity/revision/size/hashes before any download or load; reuse verified bytes.

## Benchmark gates (per candidate, in order)

1. Storage/pin inventory — verify `/library` rw + capacity; record candidate revision, per-file sizes, hashes; reuse verified bytes.
2. Cheapest smoke — smallest viable load check on one card before any multi-card step.
3. One fair 4-card round per viable candidate — throughput, latency, quality, reliability, thermal, energy.
4. Publish redacted receipts/CSV/charts (sanitization per AGENTS.md).
5. Review.
6. Merge-or-close decision.

## Runtime gate context

- `Glm5Next` architecture support exists only via vLLM **PR 53906** (open/blocked at time of writing; head `7cf764c53ace7d83e1d237d87e8d3a1d9aac7b58` at time of writing).
- Known open risks: vLLM **#54317** and **#54458**.
- Re-check PR 53906 merge state and both risk issues **at pin time**, before any run.

## Candidates

### Candidate 1 — wtdcode/GLM-5.3-Flash-AWQ-W4A16 — UNTESTED

- HF revision: `abd7b07719111f137e1de8a0c1b7e01c11b74d1a`
- URL: https://huggingface.co/wtdcode/GLM-5.3-Flash-AWQ-W4A16/tree/abd7b07719111f137e1de8a0c1b7e01c11b74d1a
- Format: compressed-tensors W4A16 symmetric INT4, group size 128; routed experts quantized; attention, shared experts, vision, and MTP tensors at higher precision.
- Size (externally reported): 190.81 GB / 177.71 GiB total; ~44.43 GiB weights/card ideal TP4 (inferred).
- Planned runtime: `wtdcode/vllm-backport` v0.11.0, commit `6048dbd07209a8fa8b24aeb761652af7143e31d8` (SM80 images; publisher reports GLM testing on 8xA6000 TP8 — externally reported). Our 4x CMP SM80 topology: UNTESTED.
- Source ticket receipt: https://github.com/seanphan/pixelml/issues/47#issuecomment-5473024876

### Candidate 2 — cyankiwi/GLM-5.3-Flash-AWQ-INT4 — UNTESTED

- HF revision: `3999f9bf2c3e3064790af5a2d12d19090fc97f4d`
- URL: https://huggingface.co/cyankiwi/GLM-5.3-Flash-AWQ-INT4/tree/3999f9bf2c3e3064790af5a2d12d19090fc97f4d
- Size (externally reported): 212,721,952,636 bytes = 198.11 GiB; ~49.53 GiB/card ideal TP4 (inferred).
- Scope: labeled **fit candidate only**; serving not yet proven on CMP.
- Source ticket receipt: https://github.com/seanphan/pixelml/issues/47#issuecomment-5472937387

### Candidate 3 — PixelML mixed W4A16-expert / W8A16-dense — UNTESTED, NOT public, NOT built

Produced by us. Does not exist yet; nothing built, nothing published.

- Scheme: routed MoE experts W4A16 AWQ g128; non-expert linears W8A16 g128; BF16 activations.
- Kept unquantized: norms, biases, embeddings/output ties, routers, KDA state, unsupported tensors.
- Estimated weight footprint: ~171.2 GB (~159.4 GiB) — inferred arithmetic, not measured; ~9% above the measured 146.05 GiB UD-IQ4_XS GGUF baseline (that baseline is the only measured-on-CMP figure referenced here).
- Static-fit citations:
  - PixelML/GLM-5.3-Flash-CMP-170HX PR 8: https://github.com/PixelML/GLM-5.3-Flash-CMP-170HX/pull/8
  - vLLM PR 53906 (Glm5Next; open/blocked)
  - vLLM PR 48918 (CT WNA16 MoE; merged)
  - llm-compressor #2940 (mixed-precision MoE precedent)
- Build prerequisite: vLLM-side support must be re-confirmed at build time (see Runtime gate context).

## Order of operations

1. Wait out the GPU work gate.
2. Re-check vLLM PR 53906 merge state + #54317/#54458 at pin time.
3. Candidates in order 1 -> 2 -> 3, one at a time, through the full benchmark gate chain; skip to the next only after merge-or-close of the current one.
