# Hadrian Labs

Defending local AI.

Independent systems lab in New Zealand. We work on local inference engines, quantization, and evaluation tooling for running open models on your own hardware.

Day to day, that means kernel and compiler work, measuring low-bit quantization parity and drift, and building reproducible benchmarking and calibration tools.

### Upstream
- [`jesdga95/basalt#2392`](https://github.com/jesdga95/basalt/pull/2392): Fix CUDA 13.2 `cicc` miscompilation in `IQ1_S` MMQ/MMVQ kernels (exact parity, +22.1% prefill).
- [`jesdga95/basalt#2395`](https://github.com/jesdga95/basalt/pull/2395): Cap Windows WDDM host-VMM pinning at 50% of system RAM to prevent OOMs.
