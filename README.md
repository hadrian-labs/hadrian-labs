<p align="center">
  <img src="assets/hadrian-labs-banner.png" alt="Hadrian Labs" width="100%">
</p>

Independent AI lab in New Zealand building Blackwell-native inference engines, high-retention quantizations, and open evaluation tooling for local hardware.

### Inference Engine, Models & Tooling

- [**`hadrian-labs/aether`**](https://github.com/hadrian-labs/aether) (`v1.0.2`): Open-source Blackwell-native (`sm_120` / `sm_121`) MoE inference engine (`qwen4exp`, `inkling2`, `deepseek41`) with native `STQ-PAIR1 v8` exact-Viterbi trellis and mixed per-expert `NVFP4 + MXFP8` kernels.
- [**`hadrian-labs/models`**](https://github.com/hadrian-labs/models): Full catalog of our [Hugging Face](https://huggingface.co/HadrianLabs) `.aether` and `.gguf` releases, including [`Qwen4-35B-A3B-Single-GPU-Aether`](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether), [`Qwen4-35B-A3B-Aether`](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Aether) (full 4-bit), [`Inkling-2-Mini-Hadrian-Aether`](https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether), and [`Compact-IQ4` GGUF](https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF).
- [**`hadrian-labs/evals`**](https://github.com/hadrian-labs/evals) (`v2.1`): Standalone, engine-agnostic OpenAI-compatible evaluation and speed harness.

### Upstream

- [`ikawrakow/ik_llama.cpp#3155`](https://github.com/ikawrakow/ik_llama.cpp/pull/3155): Work around CUDA 13.2 `cicc` miscompilation in `IQ{1..3}_S` kernels via shift-and-mask (`+1.5%` TG, `+0.5%` PP).
