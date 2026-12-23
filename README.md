# Drake Stapleton

Independent systems engineer in Springfield, Missouri. Chemist and industrial engineer by day, everyday Aspie by wiring; I build and ship the 100% Pure Seeded Omega computing stack, AienOS, and Interplane in the open.

*Don't be a sheep. Be an Engineer.*

I build the [Omega programming language](https://interplane.io/omega/), [AienOS](https://www.aienos.com/) and [Interplane](https://interplane.io/). Start with the [compiler source and build instructions](https://github.com/drakestapleton/omega-mv#readme) or explore [my engineering projects](https://www.drakestapleton.com/).

## Specialties

- **Bootstrapped compilers and native codegen:** Pure seeded [Omega](https://interplane.io/omega/) (`OM-2`), grown from a 408-byte seed to a self-hosting compiler targeting AArch64 Linux, Apple Silicon Mach-O, and x86-64 Linux, plus compiler IR and register-allocation work.
- **Direct-to-silicon GPU and ML runtimes:** Zero-CUDA GPU kernels and training on Grace Blackwell GB10 ([omega-helix](https://github.com/drakestapleton/omega-helix), Tile IR, SM121), alongside upstream kernel and graph bug fixes.
- **Formal verification and numerical precision:** Proof-carrying code with replayable Evidentia (`OMEV02`) certificates ([omega-evidentia](https://github.com/drakestapleton/omega-evidentia)), mandatory broken-model negative controls (`neg_ctrl_*`), and floating-point math accuracy fixes.
- **Sovereign OS and local-first infrastructure:** [AienOS](https://www.aienos.com/) (an operating system written in Omega), [Interplane](https://interplane.io/) (independent forge and strand distribution), and pure-Omega zero-telemetry networking tools ([omega-edge](https://github.com/drakestapleton/omega-edge), [omega-exit](https://github.com/drakestapleton/omega-exit)).

## Work Philosophy

- **Inspectable all the way down.** No black boxes. From a 408-byte seed to native machine code, every layer should be reproducible and auditable offline on hardware you own.
- **Proofs need broken-model negative controls.** A test that cannot fail proves nothing. Every claim carries reproducible commands, exact hashes, and a blunt boundary between what is verified and what is `NOT_RUN` or not built yet.
- **Fix root causes, not symptoms.** My background is in chemistry and industrial engineering, where hiding a failure mode breaks a real production line. Ask the uncomfortable "why," poke the box until it breaks, and fix the compiler, kernel, or runtime directly instead of stacking brittle glue on top.
- **Sovereign and zero-ask.** Intelligence and software you own, run on your own hardware, and can check yourself. Nothing for sale, no login walls, no cookies, no telemetry.
- **Surgical, evidence-first collaboration.** Lead with a minimal reproducer, a clean diff, and exact test output rather than hype.
- **Transparent AI-assisted workflow, zero lowered bars.** I direct coding agents alongside my own work across my MacBook and DGX Spark (documented at [aienos.com/engineer](https://www.aienos.com/engineer/)), and hold every line, human or agent, to the same bar: minimal diff, clean-room reproducer, negative control, and verified receipt.

## Active Systems and Upstream Work

| System | Focus | Source |
| :--- | :--- | :--- |
| **Omega (`omega-mv`)** | Omega 1.5: 100% Pure Seeded Omega (408-byte seed to self-hosting 3-host compiler, Zero-CUDA GPU stack, 2,427 verified units) | [Interplane](https://interplane.io/omega/) / [GitHub](https://github.com/drakestapleton/omega-mv) |
| **Omega Helix (`omega-helix`)** | Pure-Omega, Zero-CUDA Blackwell GB10 training and inference engine | [GitHub](https://github.com/drakestapleton/omega-helix) |
| **Evidentia (`omega-evidentia`)** | Deductive proof kernel (`OMEV02`) and replayable verification receipts | [GitHub](https://github.com/drakestapleton/omega-evidentia) |
| **Omega Principia (`omega-principia`)** | Proof-carrying mathematical discovery and silicon verification | [GitHub](https://github.com/drakestapleton/omega-principia) |

**Upstream open source:** Contributing bug fixes, edge-case tests, and reproducible benchmarks across compiler, GPU, and math repositories including `NVIDIA/cutlass`, `intel/intel-graphics-compiler`, `ROCm/AMDMIGraphX`, `apache/tvm`, `microsoft/onnxruntime`, `shibatch/sleef`, `bytecodealliance/regalloc2`, and `shanselman/gputaskman`.

## Links and Contact

- **Forge and Distribution:** [interplane.io](https://interplane.io/)
- **AienOS and Build Record:** [aienos.com](https://www.aienos.com/) | [aienos.com/engineer](https://www.aienos.com/engineer/)
- **Personal Engineering Record:** [drakestapleton.com](https://www.drakestapleton.com/)
- **Direct Contact:** [x.com/drakestapleton](https://x.com/drakestapleton) | `drake@aienos.com`
