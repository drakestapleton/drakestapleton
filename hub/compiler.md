<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 Drake Stapleton -->

<p align="center"><a href="../README.md">Home</a> &nbsp;·&nbsp; <b>Compiler</b> &nbsp;·&nbsp; <a href="engines.md">Engines</a> &nbsp;·&nbsp; <a href="blood.md">BLOOD</a> &nbsp;·&nbsp; <a href="droids.md">Droids</a> &nbsp;·&nbsp; <a href="strands.md">Strands</a></p>

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="assets/compiler-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/compiler.webp"><img src="assets/compiler.webp" width="100%" alt="Compiler. Omega, written in Omegese. Lines 41704 to 41712 of omc.om write the first 64 bytes of a program, one line at a time."></picture></p>

**Omega is a compiler you can grow from a seed small enough to read.** `omc` turns Omegese source into native programs, WebAssembly, shader code and GPU instructions, and it compiles itself. Its [source](https://github.com/drakestapleton/omega-compiler/blob/main/seed/omc/omc.om) is 61,268 lines.

**[Get the compiler →](https://github.com/drakestapleton/omega-compiler#quick-start)** &nbsp;or&nbsp; [try it in your browser](https://omegese.com/compile/)

### How 408 bytes become a compiler

<p align="center"><a href="https://github.com/drakestapleton/omega-compiler#bootstrap-chain"><picture><source media="(prefers-color-scheme: light)" srcset="assets/chain-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/chain.webp"><img src="assets/chain.webp" width="100%" alt="The chain, in bytes: seed 408, hex1 776, asm2 2,464, om4 16,200, omc 13,811,944."></picture></a></p>

Each program builds the next one. The [seed](https://github.com/drakestapleton/omega-compiler/blob/main/seed/rung0/seed0.hex) is written by hand from the Arm manual, one word a line. On x86-64 it takes 328 bytes.

### Your first program

```
fn main to int
ret 7
end
```

Compile it, run it, and it hands back 7. [Here are the commands](https://github.com/drakestapleton/omega-compiler#compile-and-run-a-minimal-program).

### See it race

<p align="center"><a href="https://github.com/drakestapleton/omega-mv/blob/main/examples/spark/blood-vs-omega/race.mp4"><img src="assets/video-race.webp" width="92%" alt="Video: Omega and Blood each build the same 250,000-line file on a DGX Spark, in real time."></a></p>

Omega built the file in 0.023 and 0.026 seconds. Blood 0.0.23 took 4.142 and 0.636 seconds. Same source, same processor cores, on a DGX Spark. Omega ran its Rust streaming mode and Blood its default build.

### Look around

| Open | What you find |
| --- | --- |
| [omega-seed-challenge](https://github.com/drakestapleton/omega-seed-challenge) | Rebuild the compiler yourself and check every step |
| [omega-mv](https://github.com/drakestapleton/omega-mv) | The main workshop: compiler, GPU code, drivers and apps |
| [Omegese](https://github.com/Omegese/Omegese) | The language, with its tests |
| [vscode-omega](https://github.com/drakestapleton/vscode-omega) | Colors for `.om` files in your editor |

---

<p align="center">See what runs once the compiler has built it.<br><b><a href="engines.md">Next: Engines →</a></b></p>
