# Drake Stapleton

Independent systems engineer in Springfield, Missouri. Chemist and industrial engineer by day, everyday Aspie by wiring; I build and ship the 100% Pure Seeded Omega computing stack, and AienOS in the open.

*Don't be a sheep. Be an Engineer.*

This work unlocks a single, inspectable software stack from a 408-byte seed to native CPU and direct GPU execution on hardware you own, with zero C compilers on the bootstrap path, zero telemetry, and MIT-licensed first-party Omegese code. Start with the [Omegese portal and downloads (v2.1.0)](https://omegese.com/), grab the [standalone MIT compiler](https://github.com/drakestapleton/omega-compiler#readme), explore the [Omega workshop](https://github.com/drakestapleton/omega-mv#readme), or browse [AienOS](https://www.aienos.com/), [GitHub](https://github.com/drakestapleton), and [my engineering portfolio](https://www.drakestapleton.com/).

## Specialties

- **Bootstrapped compilers and multi-frontend codegen:** Pure seeded [Omega](https://omegese.com/) (`v2.1.0`, MIT-licensed), cold-bootstrapped from a 408-byte AArch64 seed (or 328-byte x86-64 seed) into one standalone self-hosting binary (`omc`) for Linux ARM64, Apple Silicon Mach-O, and Linux x86-64 / WSL 2. Accepts 24 built-in front-end modes (Omegese/IR plus bounded fail-closed subsets of C, Python, Rust, Go, Zig, JavaScript, CUDA, and Lean) and runtime `--lang-spec` definitions, targeting 19 CPU, UEFI, portable, and GPU backends.
- **Direct-to-silicon GPU drivers and ML runtimes:** Single-file Pure-Omegese GPU drivers and direct 128-bit SM121 Blackwell SASS emission on NVIDIA DGX Spark GB10 (stock Ubuntu NVRM/UVM ioctls to GSP and opt-in userspace VFIO + ARM SMMUv3 with zero `nvidia.ko`), alongside `sm103` (B300), `sm90` (Hopper), AMD KFD (`gfx942`), Intel `drm/xe` (`Xe2`/`Xe3`), and zero-CUDA LLM training and inference in [omega-helix](https://github.com/drakestapleton/omega-helix).
- **Formal verification and fail-closed auditing:** Proof-carrying code with [omega-evidentia](https://github.com/drakestapleton/omega-evidentia) (`OMEV02` zero-Lean Merkle-DAG proof kernel `evidentia_kernel_v2`, 3-axis empirical certificates, and an append-only re-validation ledger), [omega-inspector](https://github.com/drakestapleton/omega-inspector) (`<200 KiB` causal trace debugger, minimax poset bisector, static `.om` hazard scanner, and 672-byte `OMSC01` capsule verifier), mandatory broken-model negative controls (`neg_ctrl_*`), and floating-point accuracy fixes.
- **Sovereign OS and zero-telemetry infrastructure:** [AienOS](https://www.aienos.com/) ([aienux](https://github.com/drakestapleton/aienux), Pure-Omegese OS kernel and UEFI/NetBoot stack), [GitHub](https://github.com/drakestapleton) (independent forge, strand distribution, and [Library of Liberty](https://github.com/drakestapleton/omega-principia)), and zero-dependency Pure-Omegese networking tools ([omega-edge](https://github.com/drakestapleton/omega-edge), [omega-exit](https://github.com/drakestapleton/omega-exit), [omtls](https://github.com/drakestapleton/omtls)).

## Work Philosophy

- **Inspectable all the way down.** No black boxes. From a 408-byte seed to native machine code, every layer stays reproducible and auditable offline on hardware you own.
- **Proofs need broken-model negative controls.** A test that cannot fail proves nothing. Every claim carries reproducible commands, exact SHA-256 hashes, and a blunt boundary between what is verified and what is `NOT_RUN` or unfinished.
- **Fix root causes directly.** My background is in chemistry and industrial engineering, where hiding a failure mode breaks a real production line. Ask the uncomfortable "why," poke the box until it breaks, and repair the compiler, kernel, or runtime directly.
- **Sovereign and zero-ask.** Software and intelligence you own, run on your own hardware, and can verify yourself. Nothing for sale, no login walls, no cookies, no telemetry.
- **Surgical, evidence-first collaboration.** Lead with a minimal reproducer, a clean diff, and exact test output.
- **Transparent AI-assisted workflow, zero lowered bars.** I direct coding agents alongside my own work across my MacBook and DGX Spark (documented at [aienos.com/engineer](https://www.aienos.com/engineer/)), holding every line, human or agent, to the same bar: minimal diff, clean-room reproducer, negative control, and verified receipt.

## Active Systems (Verified on 2026-12-27)

| System | Focus | Source |
| :--- | :--- | :--- |
| **Omega Compiler (`omega-compiler`)** | Omega `v2.1.0` (MIT): 408-byte AArch64 and 328-byte x86-64 seeds, standalone 3-host `omc` binary, and portable coding skills | [omegese.com](https://omegese.com/) / [GitHub](https://github.com/drakestapleton/omega-compiler) |
| **Omega Workshop (`omega-mv`)** | Full Pure Seeded Omega 2.1 toolchain: 24 built-in modes + `--lang-spec`, 19 targets, 131 embedded `--build-app` apps, 4 `--build-os` profiles, and direct GB10 GSP/VFIO support | [GitHub](https://github.com/drakestapleton/omega-mv) |
| **BigChongus 2 (`bigchongus-2`)** | Reproducible 10K-to-1B-line (57.44 GB) streaming scalar-Rust compiler benchmark on byte-identical source (`omc --mode rust --stream` alongside `rustc`), public dataset, Colab notebook, and ELF/negative-control receipts | [GitHub](https://github.com/drakestapleton/bigchongus-2) / [Dataset](https://huggingface.co/datasets/drakestapleton/bigchongus-billion-lines) |
| **Omega Helix (`omega-helix`)** | Pure-Omegese, zero-CUDA Blackwell GB10 LLM training and inference engine (`v1.1.0`), DNA specialist strands (`OLLMSP01`/`OLLMSP02`), and SM121 BF16/NVFP4 kernels | [GitHub](https://github.com/drakestapleton/omega-helix) |
| **Evidentia (`omega-evidentia`)** | Pure-Omegese `OMEV02` deductive proof kernel (`evidentia_kernel_v2`, zero-Lean Merkle-DAG replay), 3-axis empirical certificates, and append-only re-validation ledger | [GitHub](https://github.com/drakestapleton/omega-evidentia) |
| **Omega Inspector (`omega-inspector`)** | `<200 KiB` Pure-Omegese causal trace debugger, minimax poset bisector, static `.om` hazard scanner, 672-byte `OMSC01` proof-capsule verifier, and local HUD | [GitHub](https://github.com/drakestapleton/omega-inspector) |
| **Omega Principia (`omega-principia`)** | Proof-carrying mathematical discovery and silicon verification portfolio (630 sealed papers, 644 tracked 672-byte `OMSC01` capsules, Zenodo DOIs) | [Library](https://github.com/drakestapleton/omega-principia) / [GitHub](https://github.com/drakestapleton/omega-principia) |

## Scope and Honest Boundaries

- **Licensing:** First-party Omegese source in `omega-compiler` and `omega-mv` (`v2.1.0`) is MIT-licensed; historical releases and third-party attributions remain recorded in `NOTICE`.
- **Language subsets:** External front-end modes in `omc` (`--mode c|python|rust|go|zig|js|cuda|lean`) compile bounded fail-closed subsets, with exact syntax coverage and limits documented in [docs/COMPATIBILITY.md](https://github.com/drakestapleton/omega-mv/blob/main/docs/COMPATIBILITY.md).
- **OS platform:** [AienOS](https://www.aienos.com/) (`aienux`) runs on Raspberry Pi 5 and Intel iMac UEFI, with DGX Spark bare-metal boot and encrypted storage in active development.
- **Verification labels:** Physical hardware runs (`PHYSICAL`), cloud x86-64 runs (`CLOUD_X86_VM`), host-only checks (`HOST_VERIFIED`), and unrun paths (`NOT_RUN`) stay separated in each repository's receipts.

## Upstream Open Source

- **Merged upstream fixes:** `nvdriver/nvdriver`, `vosen/ZLUDA`, `ml-explore/mlx`, `beehive-lab/TornadoVM`, `shanselman/gputaskman`, `CIRISAI/CIRISAgent`, `ashhart/TensorFold`, `chrispbsmolen/ca-tools`, `chungpulsar/sigmapulsar`, `justrach/firelang`, `CerebralCoding/refract`, `ParkerrDev/metal-lang`, and `ParkerrDev/language-index`.
- **Active compiler, GPU, and math PRs:** `NVIDIA/cutlass`, `NVIDIA/cccl`, `NVIDIA/warp`, `NVIDIA/cuda-rust`, `intel/intel-graphics-compiler`, `ROCm/AMDMIGraphX`, `apache/tvm`, `openxla/xla`, `microsoft/onnxruntime`, `shibatch/sleef`, `tracel-ai/cubecl`, `vllm-project/vllm`, and `ggml-org/llama.cpp`.

## Links and Contact

- **Omegese Language and Downloads:** [omegese.com](https://omegese.com/)
- **Source and Distribution:** [github.com/drakestapleton](https://github.com/drakestapleton) | [Library of Liberty](https://github.com/drakestapleton/omega-principia)
- **AienOS and Build Record:** [aienos.com](https://www.aienos.com/) | [aienos.com/engineer](https://www.aienos.com/engineer/)
- **Personal Engineering Record:** [drakestapleton.com](https://www.drakestapleton.com/)
- **Direct Contact:** [x.com/drakestapleton](https://x.com/drakestapleton) | `drake@aienos.com`
