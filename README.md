# GLM-5.3-Flash vLLM-native quantization benchmarking — 4x CMP 170HX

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
