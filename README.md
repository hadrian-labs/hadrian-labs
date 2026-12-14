# Hadrian Labs

Inference engines, quantization, and evaluation tooling for open-weight models on local hardware.

### Releases

- [**Inkling-2-Mini-Hadrian-Compact**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Compact-GGUF) — 11.97 GiB universal GGUF (`llama.cpp`, Ollama, LM Studio) that fits completely in 16 GB VRAM with full 1M context intact.
- [**Qwen4-35B-A3B-Hadrian-Compact-IQ4**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF) — 29.91 GiB universal GGUF (`llama.cpp`, Ollama, LM Studio) with full 20B Engram table and 1M context intact.
- [`hadrian-labs/evals`](https://github.com/hadrian-labs/evals) — OpenAI-compatible evaluation harness (GPQA Diamond, HumanEval, MATH-500) and public benchmark ledger.

### Upstream

- [`jesdga95/basalt#2392`](https://github.com/jesdga95/basalt/pull/2392) — Fix CUDA 13.2 `cicc` miscompilation in `IQ1_S` MMQ/MMVQ kernels (+22.1% prefill).
- [`jesdga95/basalt#2395`](https://github.com/jesdga95/basalt/pull/2395) — Cap Windows WDDM host-VMM pinning at 50% of system RAM to prevent OOMs.
- [`ikawrakow/ik_llama.cpp#3155`](https://github.com/ikawrakow/ik_llama.cpp/pull/3155) — Work around CUDA 13.2 `cicc` bug in `IQ{1..3}_S` kernels via shift-and-mask (+1.5% TG, +0.5% PP).
