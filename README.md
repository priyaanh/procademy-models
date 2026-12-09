# Procademy models

Files for [Procademy](https://priyaanh.github.io/procademy/)'s on-device tutor, served from this site so the
tutor downloads from the same address as Procademy itself (school networks often block the usual download
sites). Nothing here is changed from its source; each file is a copy, kept at a fixed version.

| Path | What it is | Source | License |
| --- | --- | --- | --- |
| `Qwen3-0.6B-q4f16_1-MLC/resolve/main/` | Qwen3 0.6B, 4-bit, in MLC format (about 350 MB) | [mlc-ai/Qwen3-0.6B-q4f16_1-MLC](https://huggingface.co/mlc-ai/Qwen3-0.6B-q4f16_1-MLC) | Apache 2.0 (Qwen3 by the Qwen team, Alibaba Cloud) |
| `libs/Qwen3-0.6B-q4f16_1_cs1k-webgpu.wasm` | The compiled model program for WebGPU | [mlc-ai/binary-mlc-llm-libs](https://github.com/mlc-ai/binary-mlc-llm-libs) (`web-llm-models/v0_2_84/base`) | Apache 2.0 |
| `lib/web-llm-0.2.85.js` | WebLLM 0.2.85, as one ES module | [@mlc-ai/web-llm](https://github.com/mlc-ai/web-llm) (jsDelivr's `+esm` build) | Apache 2.0 |

The license text is in [LICENSE](LICENSE). The model card from the source is kept as
`Qwen3-0.6B-q4f16_1-MLC/resolve/main/README.md`.
