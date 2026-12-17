<p align="center">
  <img src="assets/hadrian-labs-banner.png" alt="Hadrian Labs" width="100%">
</p>

Independent AI lab in New Zealand building Blackwell-native inference engines, high-retention quantizations, and open evaluation tooling for local hardware.

### Inference Engine & Tooling

- [**`hadrian-labs/aether`**](https://github.com/hadrian-labs/aether) (`v1.0.1`): Open-source Blackwell-native (`sm_120` / `sm_121`) MoE inference engine (`qwen4exp`, `inkling2`, `deepseek41`) with native mixed per-expert `NVFP4 + MXFP8` kernels, register-fused Block-16 Hadamard transforms, multi-GPU peer mode, built-in Web Console, standalone kernel roofline suite, and [prebuilt CUDA 13.3 Windows/Linux binaries](https://github.com/hadrian-labs/aether/releases/tag/v1.0.1).
- [**`hadrian-labs/evals`**](https://github.com/hadrian-labs/evals): Standalone, engine-agnostic OpenAI-compatible evaluation and speed harness (`GPQA Diamond`, `HumanEval` / `HumanEval+`, `MBPP+`, `MATH-500`, 25-checker `IFEval`, `NIAH-128K`, `JSON & Tool-Calling`, verified `0%`-cached cold prefill scaling, and exact paired McNemar comparison).

### Published Models

- [**Qwen4-35B-A3B-Hadrian-Blackwell-V2 (Aether)**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Blackwell-V2-Aether): `31.97 GiB` Blackwell-native `.aether` release beating standard 4-bit NVFP4 across all core benchmarks (`+3.00 pp` MATH-500 `p=0.040`, `-6.9%` BF16 OOD KLD), with `100%` (`45/45`) `128K` NIAH recall, `85.98%` HumanEval+, `92.5%` JSON/Tool-Calling, and `196-264 tok/s` decode / `8,190 tok/s` cold prefill on a single 16 GB RTX 5060 Ti.
- [**Inkling-2-Mini-Hadrian (Aether)**](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether): Blackwell-native `.aether` packs (`NVFP4` at `16.47 GiB` / `95.12%` HumanEval / `0.01194` KLD and `Compact` at `15.04 GiB` / `94.51%` HumanEval) with vision and `dflash2` speculative drafting.
- [**Qwen4-35B-A3B-Hadrian-Compact-IQ4**](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF): `29.91 GiB` universal GGUF (`llama.cpp`, Ollama, LM Studio) with the full 20B Engram table and 1M context intact.

### Upstream

- [`ikawrakow/ik_llama.cpp#3155`](https://github.com/ikawrakow/ik_llama.cpp/pull/3155): Work around CUDA 13.2 `cicc` miscompilation in `IQ{1..3}_S` kernels via shift-and-mask (`+1.5%` TG, `+0.5%` PP).
