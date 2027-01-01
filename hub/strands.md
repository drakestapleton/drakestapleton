<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 Drake Stapleton -->

<p align="center"><a href="../README.md">Home</a> &nbsp;·&nbsp; <a href="compiler.md">Compiler</a> &nbsp;·&nbsp; <a href="engines.md">Engines</a> &nbsp;·&nbsp; <a href="blood.md">BLOOD</a> &nbsp;·&nbsp; <a href="droids.md">Droids</a> &nbsp;·&nbsp; <b>Strands</b></p>

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="assets/strands-light.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/strands.webp"><img src="assets/strands.webp" width="100%" alt="Strands. Clip a new skill onto a model. Nine strands light up in turn on a double helix."></picture></p>

**A strand is a small add-on that gives a base model one skill.** The model stays as it is, and you clip on the strand you want.

### The shelf

This is the one central list of our strands. Each row links to a dated record of how it was made. Each download, with its current fingerprint, joins the shelf once the file has been checked.

| Strand | Skill | Size | Record |
| --- | --- | --- | --- |
| `sci_physics` | Physics programs | 3,664 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/SCIENCE_DROID_COUNCIL_20261128.md) |
| `sci_math` | Math programs | 3,664 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/SCIENCE_DROID_COUNCIL_20261128.md) |
| `sci_verify` | Checking results | 3,664 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/SCIENCE_DROID_COUNCIL_20261128.md) |
| `sci_bio` | Biology programs | 3,664 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/SCIENCE_DROID_COUNCIL_V2_EVIDENTIA_BIO.md) |
| `sci_evidentia` | Evidence and proof | 3,664 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/SCIENCE_DROID_COUNCIL_V2_EVIDENTIA_BIO.md) |
| `sci_adversary` | Stress testing | 3,664 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/SCIENCE_DROID_COUNCIL_V2_EVIDENTIA_BIO.md) |
| `repair` | Fixing Omegese code | about 19 KB | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/DROID_TRAINING_WAVE2_20261211.md) |
| `synth` | Writing Omegese code | about 19 KB | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/DROID_TRAINING_WAVE2_20261211.md) |
| `refinery_math` | Math kernels | 18,512 bytes | [record](https://github.com/drakestapleton/omega-droids/blob/main/receipts/REFINERY_DROID_BRIDGE_20261129.md) |

### Check a strand yourself

```sh
sha256sum your-strand.sp2
```

Compare the result with the fingerprint listed beside your download. Matching characters mean you hold the same file.

<details>
<summary><b>File types</b></summary>

| Ending | What it is |
| --- | --- |
| `.sp` | A specialist strand (`OLLMSP01`) |
| `.sp2` | A small, compressed specialist strand (`OLLMSP02`) |
| `.spclip` | A recipe that blends two to four strands |

</details>

<details>
<summary><b>Run your own strand exchange</b></summary>

The [strand exchange program](https://github.com/drakestapleton/omega-mv/tree/main/apps/omega-strand-hub) accepts uploads, checks every byte before storing it, and lets people browse, download and blend strands from a web page.

</details>

<details>
<summary><b>Make a strand</b></summary>

Start with [omega-helix](https://github.com/drakestapleton/omega-helix).

</details>

---

<p align="center">See where it all begins.<br><b><a href="compiler.md">Next: Compiler →</a></b></p>
