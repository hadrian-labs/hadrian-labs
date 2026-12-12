# Hadrian Labs

**Defending local AI.**

Hadrian Labs is an independent New Zealand hardware & systems engineering lab focused on pushing **zero-intelligence-loss local LLM inference** to the physical limits of consumer and workstation silicon.

### Focus Areas
- **Heterogeneous Multi-GPU MoE Inference:** Making mixed PCIe topologies (Gen5 x8 / Gen4 x4 / Gen3 x1) and multi-tier memory hierarchies (VRAM, CUDA-pinned Host VMM, warm RAM, NVMe) run fast without dropping experts or distorting sampling distributions.
- **Blackwell (`sm_120`) & Zen 5 AVX-512 Kernels:** Low-level CUDA/PTX forensics, compiler-safe quantization primitives, and CCD-local CPU offload.
- **Windows WDDM & Real-World Systems Engineering:** Identifying and eliminating OS/driver bottlenecks (WDDM commit caps, NTFS I/O serialization, display-GPU contention) so frontier models run reliably on everyday workstations.

### Open-Source Contributions
- Upstream bug fixes, PTX forensics, and Windows multi-GPU benchmarks for [`jesdga95/basalt`](https://github.com/jesdga95/basalt).

### Test Bench
- **CPU:** AMD Ryzen 9 9900X (12C/24T, 6+6 Zen 5 CCD, AVX-512)
- **RAM:** 96 GB DDR5
- **GPUs:** 3× NVIDIA GeForce RTX 5060 Ti 16 GB (Blackwell `sm_120`, PCIe Gen5 x8 / Gen4 x4 Display / Gen3 x1)
- **Models:** DeepSeek-V4.1-Flash-1017 (`UD-IQ1_M`, 262K ctx), Qwen4-35B-A3B (`NVFP4`, 262K–1M ctx)
