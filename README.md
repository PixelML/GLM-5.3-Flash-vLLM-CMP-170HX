# GLM-5.3-Flash vLLM-native quantization on CMP 170HX — redirect only

**Status: SUPERSEDED SHELL.** This repository is retained only so links do not break. It holds no plan, no candidate matrix, and no benchmark evidence, and it will not receive any.

Per the canonical publication topology, PixelML/GLM-5.3-Flash-CMP-170HX is the single home for every GLM-5.3-Flash attempt on CMP 170HX, including vLLM-native quantization candidates, successes, and failures. That repository''s AGENTS.md (scope) forbids runtime-specific CMP repositories.

- Candidate matrix and vLLM W4A16 lane plan: [PixelML/GLM-5.3-Flash-CMP-170HX docs/vllm-w4a16-plan.md](https://github.com/PixelML/GLM-5.3-Flash-CMP-170HX/blob/main/docs/vllm-w4a16-plan.md)
- Canonical evidence repository: [PixelML/GLM-5.3-Flash-CMP-170HX](https://github.com/PixelML/GLM-5.3-Flash-CMP-170HX)
- Hardware club: [PixelML/club-170hx](https://github.com/PixelML/club-170hx)
- Tracking: [seanphan/pixelml#66](https://github.com/seanphan/pixelml/issues/66)

Operating constraints that still bind any work in this namespace: model weights and large caches only under the canonical shared model storage, never in the repository; published evidence sanitized (no private addresses, hostnames, or process IDs); conventional commits with no AI attribution.
