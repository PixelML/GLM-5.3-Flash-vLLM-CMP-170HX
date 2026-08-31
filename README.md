# GLM-5.3-Flash vLLM-native quantization benchmarking — 4x CMP 170HX

## TL;DR

**Current verdict — UNTESTED:** no vLLM candidate in this repository has been measured on the 4x CMP 170HX system yet. Candidate 1 (`wtdcode` W4A16) is first because its compressed-tensors path can test whether an Ampere-optimized kernel removes the existing llama.cpp dequantization ceiling.

| Candidate (pinned revision) | Result status | Prefill, aggregate prompt tok/s | Decode, aggregate output tok/s | Decode, output tok/s/request | TTFT p50 / p95 | ITL p50 / p95 | Request success |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [wtdcode W4A16](https://huggingface.co/wtdcode/GLM-5.3-Flash-AWQ-W4A16/tree/abd7b07719111f137e1de8a0c1b7e01c11b74d1a) @ `abd7b077` | **UNTESTED** | Pending | Pending | Pending | Pending | Pending | Pending |
| [cyankiwi AWQ INT4](https://huggingface.co/cyankiwi/GLM-5.3-Flash-AWQ-INT4/tree/3999f9bf2c3e3064790af5a2d12d19090fc97f4d) @ `3999f9bf` | **UNTESTED** | Pending | Pending | Pending | Pending | Pending | Pending |
| PixelML mixed W4A16-expert / W8A16-dense | **UNTESTED — not built** | Pending | Pending | Pending | Pending | Pending | Pending |

### What we know so far

- **Prior baseline context, not a result from this repository:** the llama.cpp UD-IQ4_XS lane measured 17.73 output tok/s median for one stream and approximately 17.5–17.7 aggregate output tok/s at concurrency 1, 2, and 4.
- Flat aggregate decode throughput as concurrency increased points to a compute-bound dequantization-kernel ceiling, not proof of a CMP 170HX hardware ceiling.
- Candidate 1 is the highest-leverage first test because it changes the runtime/kernel class. Candidate comparisons must use both structured and prose prompts.
- No vLLM speed winner will be named until throughput, latency, quality, reliability, thermal behavior, and energy are measured together.

Baseline interpretation and source links: [tracking receipt](https://github.com/seanphan/pixelml/issues/66#issuecomment-5474766658) and [detailed baseline PR](https://github.com/PixelML/GLM-5.3-Flash-CMP-170HX/pull/7).

### How to read the numbers

- **Prefill throughput** is prompt ingestion speed. Report aggregate **prompt tok/s**, prompt length, context length, concurrency, and cold versus warm state.
- **Decode throughput** is generated-output speed. Report both aggregate **output tok/s** across all requests and **output tok/s/request**; never label either one simply “tok/s.”
- **TTFT** is time to first token. **ITL** is inter-token latency during decode. Report p50 and p95 for both.
- Token counts come from the runtime's final usage record. Each headline result records output length, runtime/topology, concurrency, warmups, and measured repetitions.
- Every result is labeled **MEASURED**, **INFERRED**, **EXTERNALLY REPORTED**, or **UNTESTED** and links to its recipe, run manifest, redacted raw results, summary CSV, and methodology.

Scope: benchmark vLLM-native quantized checkpoints of GLM-5.3-Flash on a 4x NVIDIA CMP 170HX (SM80) topology, and publish reproducible results with sanitized evidence.

This repository holds the working plan and agent policies only. It contains no model weights, no benchmark code, and no measured results yet.

## Related repositories

- [PixelML/GLM-5.3-Flash-CMP-170HX](https://github.com/PixelML/GLM-5.3-Flash-CMP-170HX) — detailed evidence repository (measurements, receipts, per-step logs).
- [PixelML/club-170hx](https://github.com/PixelML/club-170hx) — hardware club repository (4x CMP 170HX node details and access constraints).
- [seanphan/pixelml#66](https://github.com/seanphan/pixelml/issues/66) — tracking issue for this effort.

## Status

- No candidate has been downloaded or run.
- All candidate checkpoints and runtime pins are UNTESTED; see [docs/PLAN.md](docs/PLAN.md).
- GPU work is hard-gated: see the gate conditions in [docs/PLAN.md](docs/PLAN.md#gpu-work-gate).

## Operating constraints (summary)

- Weights and large caches live only under `/library/models` (canonical shared storage). See [AGENTS.md](AGENTS.md) for the storage gate.
- Published evidence must be sanitized: no private IPs, no hostnames, no PIDs.
- Conventional commits; no AI attribution in commits, PRs, files, or comments.
