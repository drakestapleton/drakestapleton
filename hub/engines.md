<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 Drake Stapleton -->

<p align="center"><a href="../README.md">Home</a> &nbsp;·&nbsp; <a href="compiler.md">Compiler</a> &nbsp;·&nbsp; <b>Engines</b> &nbsp;·&nbsp; <a href="blood.md">BLOOD</a> &nbsp;·&nbsp; <a href="droids.md">Droids</a> &nbsp;·&nbsp; <a href="strands.md">Strands</a></p>

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="assets/engines-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/engines.webp"><img src="assets/engines.webp" width="100%" alt="Engines. The program that runs a model on your chip. Qwen 3.8, a 180B model, sits on omega-engine, 988 KB, on an NVIDIA GB10 chip. Asked for the capital of France, it answers Paris."></picture></p>

**An engine is the program between a model and a chip.** It loads the model, drives the hardware and hands you the answer. In the picture, `omega-engine` runs Qwen 3.8 Flash Next on an NVIDIA DGX Spark, and the answer is the one it gave in [its recorded run](https://github.com/drakestapleton/omega-engine#2-live-quiet-dgx-spark-gb10-silicon-verification).

**[Open omega-engine →](https://github.com/drakestapleton/omega-engine)**

### Pick an engine

| Engine | What it does |
| --- | --- |
| [omega-engine](https://github.com/drakestapleton/omega-engine) | Serves models on NVIDIA GB10 from one 988 KB program |
| [omega-helix](https://github.com/drakestapleton/omega-helix) | Trains models, serves them, and makes [strands](strands.md) |
| [omega-nano](https://github.com/drakestapleton/omega-nano) | Runs small 4-bit models from a 54 KiB program |
| [omega-llamacpp](https://github.com/drakestapleton/omega-llamacpp) | Adds Omega's math to llama.cpp |
| [BLOOD](blood.md) | One repository for each kind of chip |

<details>
<summary><b>More from the engine room</b></summary>

| Open | For |
| --- | --- |
| [omega-amd](https://github.com/drakestapleton/omega-amd) | AMD GPUs |
| [omega-intel](https://github.com/drakestapleton/omega-intel) | Intel GPUs |
| [omega-spirv](https://github.com/drakestapleton/omega-spirv) | Vulkan and OpenCL |
| [omega-cpu-arm](https://github.com/drakestapleton/omega-cpu-arm) | Arm processors |
| [omega-cpu-x86](https://github.com/drakestapleton/omega-cpu-x86) | x86-64 processors |
| [omega-pytorch](https://github.com/drakestapleton/omega-pytorch) | PyTorch |
| [omega-tensorfold](https://github.com/drakestapleton/omega-tensorfold) | TensorFold |
| [omega-sm121-encoder](https://github.com/drakestapleton/omega-sm121-encoder) | Writing NVIDIA GB10 instructions directly |
| [omega-kernel-forge](https://github.com/drakestapleton/omega-kernel-forge) | Hand-tuned GPU kernels |

</details>

### How fast does it start?

<p align="center"><a href="https://github.com/drakestapleton/omega-mv/blob/main/docs/evidence/spark-gb10-energy-v2-20261222/RECEIPT.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/first-answer-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/first-answer.webp"><img src="assets/first-answer.webp" width="100%" alt="First answer. Qwen 3.6, a 35B model, on a DGX Spark. From starting the program to its first answer: Omega 30.9 seconds, SGLang 287.2 seconds, vLLM 385.1 seconds. Shorter is better."></picture></a></p>

Start the program, hand it a long document and a question, and wait. That is what this clock measures. Each bar is the middle one of three runs on December 22, 2026.

| Same model, same machine | Omega 1.4 | SGLang | vLLM |
| --- | ---: | ---: | ---: |
| Start to first answer | **30.9 s** | 287.2 s | 385.1 s |
| The next ten questions | 17.9 s | **16.9 s** | 20.7 s |
| Graphics board energy, each answer | 111 J | **100 J** | 124 J |
| Right answers | 10 of 10 | 10 of 10 | 10 of 10 |

Once all three are running, SGLang is a little quicker and uses less graphics board energy. Omega's lead is in getting started.

Omega also had the model's files already in memory, and the record does not say whether the others did. In [a November test](https://github.com/drakestapleton/omega-qwen36-35b#readme) of the same model, Omega was ready in 22 seconds that way and 57 seconds reading from disk. vLLM took about 368 seconds either way, and SGLang 307 and 318.

**[Read the full record →](https://github.com/drakestapleton/omega-mv/blob/main/docs/evidence/spark-gb10-energy-v2-20261222/RECEIPT.md)**

### How many can it answer at once?

<p align="center"><a href="https://github.com/drakestapleton/omega-engine#2-live-quiet-dgx-spark-gb10-silicon-verification"><picture><source media="(prefers-color-scheme: light)" srcset="assets/together-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/together.webp"><img src="assets/together.webp" width="100%" alt="32 at once. One engine, one DGX Spark. 32 blocks each ask for the capital of France, and row by row all 32 turn white and answer Paris."></picture></a></p>

One DGX Spark, one 180B model, 32 questions at the same moment. `omega-engine` works through them eight at a time. Over the whole test it answered 74 of 74 requests with no errors, and every answer was Paris.

Sharing has a price. One conversation alone gets about 19 tokens a second, and a token is a piece of a word. All 32 together share about 16, so that last group took 55 seconds to finish. Measured November 25, 2026. [See the table](https://github.com/drakestapleton/omega-engine#2-live-quiet-dgx-spark-gb10-silicon-verification)

### How big is it?

<p align="center"><a href="blood.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/sizes-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/sizes.webp"><img src="assets/sizes.webp" width="100%" alt="The whole program. Five engines, each one a small file: WebGPU 51,114 bytes, ARM 105,228, x86 127,136, Apple 330,432, and omega-engine 988 KB."></picture></a></p>

Each cube's volume matches its file. That one file reads the model, drives the chip and writes the answer. The model is a separate download, and it is far bigger.

| Engine | Size | Runs on |
| --- | ---: | --- |
| [WebGPU.blood](https://github.com/drakestapleton/WebGPU.blood) | 51,114 bytes | Your web browser |
| [ARM.blood](https://github.com/drakestapleton/ARM.blood) | 105,228 bytes | 64-bit Arm Linux |
| [x86.blood](https://github.com/drakestapleton/x86.blood) | 127,136 bytes | x86-64 Linux |
| [Apple.blood](https://github.com/drakestapleton/Apple.blood) | 330,432 bytes | Apple Silicon |
| [omega-engine](https://github.com/drakestapleton/omega-engine) | 988 KB | NVIDIA DGX Spark |

The first four were built and measured on January 1, 2027. You still need your chip's normal driver, or a browser for WebGPU. [AMD.blood](https://github.com/drakestapleton/AMD.blood) is a 1.01 MB program with 35 small chip files beside it.

### Models they have run

| Model | On | Speed | Measured |
| --- | --- | --- | --- |
| Qwen 3.8 Flash Next, 180B | DGX Spark | [19 tokens a second](https://github.com/drakestapleton/omega-engine#2-live-quiet-dgx-spark-gb10-silicon-verification) | Nov 25, 2026 |
| Qwen 3.6, 35B | DGX Spark | [67 alone, 241 across 8 conversations](https://github.com/drakestapleton/omega-qwen36-35b#readme) | Nov 24, 2026 |
| Qwen 3.8, 27B | DGX Spark | [17 alone, 51 across 8 conversations](https://github.com/drakestapleton/omega-qwen38-27b#readme) | Nov 25, 2026 |
| Qwen 3.8, 27B | AMD MI325X | [108 tokens a second](https://github.com/drakestapleton/AMD.blood#the-scoreboard) | Dec 13, 2026 |
| GLM 5.4 Compact, 754B | One AMD MI300X | [12 to 14 tokens a second](https://github.com/drakestapleton/omega-mv/blob/main/om/gpu/glm54/README.md) | Dec 31, 2026 |
| Llama 3.2, 3B | MacBook Air M2 | [288 across 16 conversations](https://github.com/drakestapleton/Apple.blood#the-scoreboard) | Dec 27, 2026 |
| SmolLM2, 135M | One Arm processor core | [78 tokens a second](https://github.com/drakestapleton/ARM.blood#the-checks) | Dec 31, 2026 |

These are different engines, builds and settings, so read each row by itself.

### How do I know the answers are right?

I check the engine against programs I did not write. These are the December 31, 2026 checks for [ARM.blood](https://github.com/drakestapleton/ARM.blood#the-checks) and [WebGPU.blood](https://github.com/drakestapleton/WebGPU.blood#the-checks):

| Check | Result |
| --- | --- |
| The score for every possible next word, against a separate model in NumPy | Agree to about one part in a million |
| Whole answers, against llama.cpp | 6 of 6 the same, word for word |
| Splitting text into tokens, against Hugging Face's original | 216 of 216 the same |
| Broken model files | 6 of 6 refused |

Both repositories include the script, so you can run these yourself.

---

<p align="center">Find your chip and talk to a model.<br><b><a href="blood.md">Next: BLOOD →</a></b></p>

<p align="center">The Omegese Foundation is being set up. <a href="foundation.md">Where it stands</a></p>
