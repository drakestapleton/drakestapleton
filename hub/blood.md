<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 Drake Stapleton -->

<p align="center"><a href="../README.md">Home</a> &nbsp;·&nbsp; <a href="compiler.md">Compiler</a> &nbsp;·&nbsp; <a href="engines.md">Engines</a> &nbsp;·&nbsp; <b>BLOOD</b> &nbsp;·&nbsp; <a href="droids.md">Droids</a> &nbsp;·&nbsp; <a href="strands.md">Strands</a></p>

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood.webp"><img src="assets/blood.webp" width="100%" alt="BLOOD. Talk to a model on the chip you own. Eight drops hop in turn: CUDA, AMD, Intel, Apple, ARM, x86, SPIR and WebGPU."></picture></p>

**BLOOD puts a language model on the chip you already have.** Every chip gets its own repository, and Omega compiles what runs on it.

### Tap your chip

<p align="center">
<a href="https://github.com/drakestapleton/cuda.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-cuda-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-cuda.webp"><img src="assets/blood-cuda.webp" width="24%" alt="CUDA.blood: NVIDIA GPUs"></picture></a>
<a href="https://github.com/drakestapleton/AMD.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-amd-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-amd.webp"><img src="assets/blood-amd.webp" width="24%" alt="AMD.blood: AMD GPUs"></picture></a>
<a href="https://github.com/drakestapleton/Intel.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-intel-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-intel.webp"><img src="assets/blood-intel.webp" width="24%" alt="Intel.blood: Intel GPUs"></picture></a>
<a href="https://github.com/drakestapleton/Apple.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-apple-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-apple.webp"><img src="assets/blood-apple.webp" width="24%" alt="Apple.blood: Apple Silicon"></picture></a>
<a href="https://github.com/drakestapleton/ARM.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-arm-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-arm.webp"><img src="assets/blood-arm.webp" width="24%" alt="ARM.blood: 64-bit Arm processors"></picture></a>
<a href="https://github.com/drakestapleton/x86.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-x86-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-x86.webp"><img src="assets/blood-x86.webp" width="24%" alt="x86.blood: x86-64 processors"></picture></a>
<a href="https://github.com/drakestapleton/SPIR.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-spir-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-spir.webp"><img src="assets/blood-spir.webp" width="24%" alt="SPIR.blood: Vulkan and OpenCL"></picture></a>
<a href="https://github.com/drakestapleton/WebGPU.blood"><picture><source media="(prefers-color-scheme: light)" srcset="assets/blood-webgpu-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/blood-webgpu.webp"><img src="assets/blood-webgpu.webp" width="24%" alt="WebGPU.blood: your web browser"></picture></a>
</p>

| You have | Open | What you get today |
| --- | --- | --- |
| NVIDIA GPU | [CUDA.blood](https://github.com/drakestapleton/cuda.blood) | Serve large models and write GPU kernels |
| AMD GPU | [AMD.blood](https://github.com/drakestapleton/AMD.blood) | Serve large models on Instinct cards |
| Mac with Apple Silicon | [Apple.blood](https://github.com/drakestapleton/Apple.blood) | The `blood.cpp` engine by Hemant Kumar, compiled by Omega |
| PC with Linux | [x86.blood](https://github.com/drakestapleton/x86.blood) | Chat with a small model on the processor |
| 64-bit Arm with Linux | [ARM.blood](https://github.com/drakestapleton/ARM.blood) | Chat with a small model on the processor |
| Web browser | [WebGPU.blood](https://github.com/drakestapleton/WebGPU.blood) | Chat with a small model inside a web page |
| Vulkan or OpenCL | [SPIR.blood](https://github.com/drakestapleton/SPIR.blood) | Chat through Vulkan. Early stage, with the first OpenCL GPU run next |
| Intel GPU | [Intel.blood](https://github.com/drakestapleton/Intel.blood) | Chat through Vulkan. Early stage, with the first Intel card run next |

Each page shows how to run it and what has been measured.

### Watch it run

<p align="center"><a href="https://github.com/drakestapleton/cuda.blood/blob/main/media/omega_vs_blood.mp4"><img src="assets/video-blood.webp" width="92%" alt="Video: 16 conversations at once on a MacBook Air M2, then eight agents answering live."></a></p>

A MacBook Air M2 with 8 GB holds 16 conversations at once. Omega's build writes 288 tokens a second and the original `blood.cpp` writes 235. Omega's build uses its own tuned versions of the Metal shaders. [The full study](https://github.com/drakestapleton/cuda.blood/blob/main/docs/apple-silicon.md)

<details>
<summary><b>Writing GPU code in Blood</b></summary>

Start with the [Blood GPU guide](https://github.com/drakestapleton/cuda.blood/tree/main/gpu): kernels, a small array library and a 3D gas flow solver.

</details>

---

<p align="center">Meet the small specialists.<br><b><a href="droids.md">Next: Droids →</a></b></p>
