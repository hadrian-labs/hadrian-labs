<p align="center">
  <a href="https://hadrianlabs.ai"><img src="assets/hadrian-labs-banner-slim.png" alt="Hadrian Labs" width="100%"></a>
</p>

<p align="center">
  <a href="#find-a-model-for-your-hardware"><b>Models</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/hadrian-labs/aether"><b>Aether engine</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/hadrian-labs/evals"><b>Evals</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/HadrianLabs"><b>Hugging Face</b></a> &nbsp;·&nbsp;
  <a href="https://hadrianlabs.ai"><b>hadrianlabs.ai</b></a>
</p>

**Hadrian Labs** is a small, independent lab in New Zealand studying the intelligence cost of model and memory compression.

## What we build

| | |
| :--- | :--- |
| [**Aether**](https://github.com/hadrian-labs/aether)<br>`v1.2.1` | The engine that runs our `.aether` models on RTX 50-series cards, on Windows and Linux. Apps that use the OpenAI or Anthropic API can connect to it. A fork of [Basalt](https://github.com/jesdga95/basalt). |
| [**Evals**](https://github.com/hadrian-labs/evals)<br>`v2.2` | Did the compressed model get worse, and is the difference real? Works with any OpenAI-compatible server. |
| [**Models**](https://github.com/hadrian-labs/models) | All our models, with sizes, results and download commands. |

## Find a model for your hardware

<table>
  <tr><th align="left">Your hardware</th><th align="left">Model</th><th align="left">Works with</th><th align="right">Download</th></tr>
  <tr><td rowspan="5"><b>One 16&nbsp;GB card</b><br>RTX 50-series</td><td><a href="https://huggingface.co/HadrianLabs/DeepSeek-V4.1-Flash-1214-Aether">DeepSeek&nbsp;V4.1&nbsp;Flash</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">199.4&nbsp;GB</td></tr>
  <tr><td><a href="https://huggingface.co/HadrianLabs/NemoChonk-Nano-95B-A7B-Aether">NemoChonk&nbsp;Nano&nbsp;95B</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">47.1&nbsp;GB</td></tr>
  <tr><td><a href="https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Single-GPU-Aether">Qwen4&nbsp;35B,&nbsp;Single-GPU</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">29.4&nbsp;GB</td></tr>
  <tr><td><a href="https://huggingface.co/HadrianLabs/Muse-Glimmer-1.5-30B-Aether">Muse&nbsp;Glimmer&nbsp;1.5&nbsp;30B</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">15.9&nbsp;GB<br>with&nbsp;pictures:&nbsp;17.6&nbsp;GB</td></tr>
  <tr><td><a href="https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Aether">Inkling&nbsp;2&nbsp;Mini</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">16.2&nbsp;GB</td></tr>
  <tr><td><b>One 32&nbsp;GB card, or two 16&nbsp;GB</b><br>RTX 50-series</td><td><a href="https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Aether">Qwen4&nbsp;35B,&nbsp;4-bit</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">35.2&nbsp;GB</td></tr>
  <tr><td rowspan="3"><b>Any other card, a Mac or a processor</b><br>GGUF</td><td><a href="https://huggingface.co/HadrianLabs/Muse-Glimmer-1.5-30B-Hadrian-GGUF">Muse&nbsp;Glimmer&nbsp;1.5&nbsp;30B</a></td><td>Text&nbsp;and&nbsp;pictures</td><td align="right">from&nbsp;11.8&nbsp;GB<br>pictures:&nbsp;+2.1&nbsp;GB</td></tr>
  <tr><td><a href="https://huggingface.co/HadrianLabs/Inkling-2-Mini-Hadrian-Compact-GGUF">Inkling&nbsp;2&nbsp;Mini</a></td><td>Text</td><td align="right">13.7&nbsp;GB</td></tr>
  <tr><td><a href="https://huggingface.co/HadrianLabs/Qwen4-35B-A3B-Hadrian-Compact-IQ4-GGUF">Qwen4&nbsp;35B</a></td><td>Text</td><td align="right">32.1&nbsp;GB</td></tr>
</table>

The RTX 50-series models run in [Aether](https://github.com/hadrian-labs/aether), which also supports RTX PRO Blackwell cards. The GGUF models are for llama.cpp and apps built on it, such as Ollama and LM Studio; use a recent version. We tested them on RTX 5060 Ti cards only. In Aether, Qwen4 35B needs a PC with at least 32 GB of memory, and NemoChonk needs about 47 GB of free memory. DeepSeek needs a PC with 64 GB, about 45 GB of it free, and 200 GB of space on a fast SSD.

[**Compare all models**](https://github.com/hadrian-labs/models)

## What's new

- **30 December 2026:** [Aether v1.2.1](https://github.com/hadrian-labs/aether/releases/tag/v1.2.1) fixes DeepSeek not loading on some Windows PCs.
- **30 December 2026:** [Aether v1.2.0](https://github.com/hadrian-labs/aether/releases/tag/v1.2.0) runs [DeepSeek V4.1 Flash](https://huggingface.co/HadrianLabs/DeepSeek-V4.1-Flash-1214-Aether) on one 16 GB card. It installs with one line, and `aether start` guides you to a running model.
- **27 December 2026:** [Aether v1.1.0](https://github.com/hadrian-labs/aether/releases/tag/v1.1.0) runs [NemoChonk Nano 95B](https://huggingface.co/HadrianLabs/NemoChonk-Nano-95B-A7B-Aether), a 95-billion-parameter model, on one 16 GB card, and Muse Glimmer now reads pictures.
- **26 December 2026:** [Evals v2.2](https://github.com/hadrian-labs/evals) marks maths answers more fairly. We corrected the scores on five model pages, including one claim that no longer held.
- **24 December 2026:** [Aether v1.0.4](https://github.com/hadrian-labs/aether/releases/tag/v1.0.4) runs [Muse Glimmer 1.5 30B](https://huggingface.co/HadrianLabs/Muse-Glimmer-1.5-30B-Aether) on one 16 GB card.

<details>
<summary><b>Fixes we have sent to other projects</b></summary>
<br>

| Project | What it fixes | Status |
| :--- | :--- | :--- |
| [ik_llama.cpp #3155](https://github.com/ikawrakow/ik_llama.cpp/pull/3155) | A CUDA 13.2 compiler bug that garbled three low-bit formats | Merged |
| [Basalt #2392](https://github.com/jesdga95/basalt/pull/2392) | The same bug in Basalt | Merged |
| [Basalt #2395](https://github.com/jesdga95/basalt/pull/2395) | Large models failing to start on Windows | Merged |
| [llama.cpp #34537](https://github.com/ggml-org/llama.cpp/pull/34537) | The same compiler bug in llama.cpp | In review |
| [Ollama #21050](https://github.com/ollama/ollama/pull/21050) | DeepSeek V4.1's conversation history being kept in memory twice | In review |

</details>

Questions or ideas? Write to [research@hadrianlabs.ai](mailto:research@hadrianlabs.ai).
