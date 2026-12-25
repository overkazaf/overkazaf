<div align="center">

**[English](./README.md)** · [简体中文](./README_CN.md) · [Interactive Portfolio Hub ↗](https://overkazaf.github.io/overkazaf/) · [+5 Security Blog ↗](https://overkazaf.github.io/blogs/)

<a href="https://overkazaf.github.io/overkazaf/"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=2800&pause=900&color=58A6FF&center=true&vCenter=true&multiline=true&random=false&width=760&height=80&lines=0xaf+(%E8%BF%B0%E8%80%8C)+%E2%94%82+Reverse+Engineer+%26+Security+Tool+Builder;Ghidra+Program+Analysis+%C2%B7+Android+RE+%C2%B7+DRM+%C2%B7+AI+Security+Agents" alt="0xaf (述而) — Security Researcher" /></a>

**DRM & Security Researcher at [NetEase](https://www.netease.com) · Previously [Alibaba Cloud](https://www.alibabacloud.com) & Acxiom**

[![Portfolio](https://img.shields.io/badge/Portfolio-overkazaf.github.io%2Foverkazaf-0d1117?style=flat-square&logo=githubpages&logoColor=58a6ff)](https://overkazaf.github.io/overkazaf/)
[![Blog](https://img.shields.io/badge/Blog-+5_Security_Research-0d1117?style=flat-square&logo=hugo&logoColor=58a6ff)](https://overkazaf.github.io/blogs/)
[![Cookbook](https://img.shields.io/badge/Cookbook-RE_Field_Manual-0d1117?style=flat-square&logo=bookstack&logoColor=3fb950)](https://overkazaf.github.io/reverse_engineering/)
[![Talks](https://img.shields.io/badge/Talks-Verifiable_Slides-0d1117?style=flat-square&logo=googleslides&logoColor=d2a8ff)](https://overkazaf.github.io/share-slides/)
[![Email](https://img.shields.io/badge/Email-overkazaf%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=ea4335)](mailto:overkazaf@gmail.com)
[![WeChat](https://img.shields.io/badge/WeChat-__0xAF__-0d1117?style=flat-square&logo=wechat&logoColor=07c160)](#0x05--contact--disclaimer)
[![Followers](https://img.shields.io/github/followers/overkazaf?label=Follow&style=flat-square&logo=github&color=0d1117&logoColor=58a6ff)](https://github.com/overkazaf)
[![Visitors](https://komarev.com/ghpvc/?username=overkazaf&style=flat-square&color=0d1117&label=Visitors)](https://github.com/overkazaf)

</div>

---

### `0x00` · Researcher Bio & Focus Areas

```text
0xaf@re-lab:~$ whoami && cat /etc/career
0xaf (述而 / +5) — Reverse Engineer · Binary Analysis Researcher · Systems & AI Tool Builder
ECUST → BUAA → Acxiom → Alibaba Cloud → NetEase (current)
```

> **10+ years** reversing commercial DRM stacks, hardened mobile binaries, and low-level execution environments — and building open-source offensive/defensive analysis workbenches that bridge **static compiler IR**, **symbolic execution**, **runtime instrumentation**, and **domain-distilled LLMs**.

- 🛡️ **Binary Analysis & Deobfuscation** — OLLVM/Tigress control-flow deflattening via emulation, Z3-proven Mixed Boolean-Arithmetic (MBA) simplification, opaque predicate elimination, native VMP bytecode tracing, and binary taint/symbolic execution (`angr` · Z3 · Unicorn).
- 🧩 **Ghidra Program Analysis Suite** — Full-spectrum Ghidra 11.x extensions spanning High P-Code SSA dataflow, `-fno-rtti` stripped C++ struct/vtable reconstruction, hybrid SSA + VEX/Z3 CWE vulnerability scanning (SARIF CI/CD), interactive constraint solving, and automated AFL++/libFuzzer harness synthesis.
- 📱 **Mobile/Android Unpacking, DRM & MITM Traffic Engineering** — Content protection internals (**Widevine L1/L3 · FairPlay + KSM · PlayReady SL3000 · ARM TrustZone EL0→EL3 · RP2350 TrustZone-M**), 24-vendor commercial APK unpacking (`Memory` / `Frida` / `eBPF`), signature/risk-control analysis (`MetaSec` · `MTGSig` · `SecurityGuard` · `libpdd_secure` · `Shield`), and LLM-ready MITM replay tooling.
- 🤖 **AI Agents & LLM Distillation for Security** — Multi-seat routed terminal RE/CTF agents (`planner` / `executor` / `researcher`) and domain LoRA distillation (`GLM-5.4` 754B → `Qwen4-35B-A3B` via Unsloth GGUF Packed training) for zero-hallucination ELF `.so` ABI contract analysis and deterministic Frida 17 instrumentation.
- ⚙️ **Systems & Rust Developer Tooling** — GPU-accelerated (`wgpu`) ~82K-LOC Rust AI-native terminal emulator with agent supervision, zero-dependency custom ELF dynamic linkers in C, and rootless Linux user-namespace (`CLONE_NEWUSER`) process sandboxes.

---

### `0x01` · End-to-End Ghidra Binary Analysis Pipeline

```text
  Hardened / Stripped Binary (ELF · PE · Mach-O · Android JNI .so · Raw Firmware)
        │
        ├──► [1] D810G              Deflatten OLLVM/Tigress CFF + 96 Z3-verified MBA rules + VM/string recovery
        ├──► [2] Structor4Ghidra    Reconstruct interprocedural C structs, unions & stripped (-fno-rtti) C++ vtables
        ├──► [3] VulnHunter4Ghidra  Audit memory/taint CWEs via Hybrid High P-Code SSA + angr VEX/Z3 (SARIF 2.1.0)
        ├──► [4] Ponce4Ghidra       Steer symbolic paths (Find/Avoid) & solve multi-input Z3 constraints in-UI
        └──► [5] FuzzGen4Ghidra     Synthesize ready-to-compile AFL++ / libFuzzer + Android NDK JNI harnesses
```

---

### `0x02` · Flagship Open-Source Matrix

> 💡 Browse, search, and filter all **16 original public projects** interactively at **[overkazaf.github.io/overkazaf](https://overkazaf.github.io/overkazaf/)**.

#### 🛡️ 1. Ghidra Binary Analysis & Deobfuscation Suite

| Project | Stack | Technical Punchline | Links |
| :--- | :---: | :--- | :---: |
| **[D810G](https://github.com/overkazaf/D810G)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/D810G?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/D810G) | `Python` `Java`<br/>`Z3` `Unicorn` | Comprehensive Ghidra deobfuscation framework: OLLVM/Tigress CFF deflattening, **96 Z3-proven MBA rules**, opaque predicates, BCF removal, string decryption & VM devirtualization (`398 tests`, CLI + Plugin). | [Repo](https://github.com/overkazaf/D810G)<br/>[Docs / Live Site](https://overkazaf.github.io/D810G/) |
| **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/VulnHunter4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/VulnHunter4Ghidra) | `Python` `Java`<br/>`P-Code` `angr` | Hybrid **High P-Code SSA + angr VEX/Z3** binary taint workbench & stateful CWE scanner (UAF, Double Free, Int Overflow, Stack OOB) for `ELF/PE/Mach-O/.so/firmware` with **SARIF 2.1.0** CI/CD gating. | [Repo](https://github.com/overkazaf/VulnHunter4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/VulnHunter4Ghidra/) |
| **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/Structor4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/Structor4Ghidra) | `Java 21`<br/>`Ghidra 11.4+` | Zero-dependency interprocedural struct, union, strided array & **`-fno-rtti` stripped C++ vtable/class** reconstruction workbench across all SLEIGH CPUs (no 4 KB cutoff, headless `.h`/JSON export). | [Repo](https://github.com/overkazaf/Structor4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/Structor4Ghidra/) |
| **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/FuzzGen4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/FuzzGen4Ghidra) | `Python` `Java`<br/>`angr` `AFL++` | Automated fuzzing harness generator for Ghidra: 4-axis target scoring, decompiler parameter recovery, synthesized `JNIEnv`/`JavaVM` stubs, load-bias local symbol calls & **AFL++ / libFuzzer / NDK** bundles. | [Repo](https://github.com/overkazaf/FuzzGen4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/FuzzGen4Ghidra/) |
| **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/Ponce4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/Ponce4Ghidra) | `Python` `Java`<br/>`angr` `Z3` | Interactive symbolic execution & taint plugin for Ghidra: symbolize `argv`/args/registers/memory, mark Find/Avoid targets directly in Decompiler/Listing, and enumerate multi-solution Z3 inputs. | [Repo](https://github.com/overkazaf/Ponce4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/Ponce4Ghidra/) |

#### 📱 2. Android Unpacking, MITM & Embedded RE Systems

| Project | Stack | Technical Punchline | Links |
| :--- | :---: | :--- | :---: |
| **[unpack](https://github.com/overkazaf/unpack)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/unpack?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/unpack) | `Python` `Frida`<br/>`eBPF` `DEX` | Automated Android unpacker (`scan → dump → repair → verify`): **24 commercial packer vendors**, 3 runtime engines (`/proc/pid/mem`, Frida w/ 7 anti-detect bypasses, `libart.so` eBPF uprobes) & 7-step DEX repair. | [Repo](https://github.com/overkazaf/unpack)<br/>[Docs / Live Site](https://overkazaf.github.io/unpack/) |
| **[cap](https://github.com/overkazaf/cap)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/cap?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/cap) | `Go` `Wails`<br/>`Svelte` | MITM proxy built for reverse engineering: LLM-ready JSONL telemetry, signature algorithm inference, **JADX Retrofit/OkHttp source-line correlation**, schema-less Protobuf decoding & 5-language replay codegen. | [Repo](https://github.com/overkazaf/cap)<br/>[Docs / Live Site](https://overkazaf.github.io/cap/) |
| **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/qwen4-distill-frida17?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/qwen4-distill-frida17) | `Jupyter` `Unsloth`<br/>`Frida 17` `GGUF` | Distilling `.so` static ABI/offset contract analysis + **Frida 17** dynamic probes from `GLM-5.4` (754B) into `Qwen4-35B-A3B` on Colab L4 (24GB) & offline MacBook Pro M5 (32GB `llama.cpp` SSD Engram offload). | [Repo](https://github.com/overkazaf/qwen4-distill-frida17)<br/>[Docs / Live Site](https://overkazaf.github.io/qwen4-distill-frida17/) |
| **[mini_rootfs](https://github.com/overkazaf/mini_rootfs)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/mini_rootfs?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/mini_rootfs) | `C` `ELF`<br/>`Linker` | Minimal Linux/Android rootfs builder & **~1,000-LOC zero-dependency custom ELF dynamic linker** in C (`PT_LOAD` `mmap`, symbol hash lookup, relocations & `.init_array`) for container-free embedded `.so` sandboxing. | [Repo](https://github.com/overkazaf/mini_rootfs)<br/>[Docs / Live Site](https://overkazaf.github.io/mini_rootfs/) |

#### 🤖 3. AI Security Agents & GPU Terminal Tooling

| Project | Stack | Technical Punchline | Links |
| :--- | :---: | :--- | :---: |
| **[rift](https://github.com/overkazaf/rift)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/rift?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/rift) | `Rust`<br/>`wgpu` `MCP` | ~82K-LOC GPU-accelerated AI-native cyberpunk terminal in Rust: OSC 133 command blocks, **Mission Control dock for AI coding agents**, policy autopilot, built-in MCP server, SSH manager, Time Warp rewind & 32 dev tools. | [Repo](https://github.com/overkazaf/rift)<br/>[Docs / Live Site](https://overkazaf.github.io/rift/) |
| **[re-agent](https://github.com/overkazaf/re-agent)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/re-agent?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/re-agent) | `Go`<br/>`TypeScript` | Terminal-native reverse engineering & CTF agent: **planner / executor / researcher** model routing, 9 workflow modes, 24 built-in binary tools, live reasoning telemetry & radare2/Ghidra/JADX/Frida/unidbg integration. | [Repo](https://github.com/overkazaf/re-agent)<br/>[Docs / Live Site](https://overkazaf.github.io/re-agent/) |

#### 🎧 4. Audio Pipeline & Rootless Linux Sandboxing

| Project | Stack | Technical Punchline | Links |
| :--- | :---: | :--- | :---: |
| **[aria](https://github.com/overkazaf/aria)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/aria?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/aria) | `Python`<br/>`ALAC` `HTTP` | Lossless audio service & media research pipeline providing an HTTP API for AAC and **Hi-Res ALAC (24-bit/48kHz)** stream processing, FairPlay KSM decryption flow, and `m3u8` container repackaging. | [Repo](https://github.com/overkazaf/aria)<br/>[Docs / Live Site](https://overkazaf.github.io/aria/) |
| **[sidecar](https://github.com/overkazaf/sidecar)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/sidecar?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/sidecar) | `C`<br/>`Linux Namespaces` | Lightweight **zero-root Linux user-namespace (`CLONE_NEWUSER`) chroot launcher** & daemon supervisor for FairPlay decrypt helpers — PTY log streaming, TCP port readiness checks, and graceful auto-restart. | [Repo](https://github.com/overkazaf/sidecar)<br/>[Docs / Live Site](https://overkazaf.github.io/sidecar/) |

#### 📚 5. Research Cookbooks, Blog & Conference Slides

| Project | Stack | Technical Punchline | Links |
| :--- | :---: | :--- | :---: |
| **[reverse_engineering](https://github.com/overkazaf/reverse_engineering)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/reverse_engineering?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/reverse_engineering) | `HTML`<br/>`Field Manual` | Battle-tested reverse engineering cookbooks covering **DRM internals, Android native VMP & hardening, Frida/eBPF tracing, and binary exploitation** workflows co-authored with Gemini & Claude Code. | [Repo](https://github.com/overkazaf/reverse_engineering)<br/>[Docs / Live Site](https://overkazaf.github.io/reverse_engineering/) |
| **[blogs](https://github.com/overkazaf/blogs)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/blogs?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/blogs) | `Hugo`<br/>`25+ Deep Dives` | **+5 Security Research** — Long-form primary investigations into Widevine L1/L3, PlayReady SL3000, RP2350 hardware DRM, ARM TrustZone EL0→EL3, OLLVM deobfuscation, and mobile risk-control signatures. | [Repo](https://github.com/overkazaf/blogs)<br/>[Docs / Live Site](https://overkazaf.github.io/blogs/) |
| **[share-slides](https://github.com/overkazaf/share-slides)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/share-slides?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/share-slides) | `HTML`<br/>`[A]-Grade Notes` | Technical talk decks paired with **verbatim speaker scripts and `[A]`-tier primary-source verification notes** (`NOTES.md`) — every claim backed by auditable first-hand evidence. | [Repo](https://github.com/overkazaf/share-slides)<br/>[Docs / Live Site](https://overkazaf.github.io/share-slides/) |

---

### `0x03` · Dispatches from the Lab

```text
0xaf@re-lab:~$ tail -n 8 /var/log/research.log
```

| Domain | Research Post | Date |
| :---: | :--- | :---: |
| `symex` | [Ponce4Ghidra Symbolic Execution in Action: From Crackme to 19-Byte License Key](https://overkazaf.github.io/blogs/posts/ponce4ghidra-symbolic-execution-crackme/) | `2026-10-03` |
| `hw-drm` | [Building & Attacking a Complete Hardware Audio DRM System from Scratch on RP2350](https://overkazaf.github.io/blogs/posts/rp2350-diy-audio-drm-from-scratch/) | `2026-09-30` |
| `mobile` | [Inside PDD `libpdd_secure.so` Anti-Token: Telemetry & Client-Side Evidence Boundaries](https://overkazaf.github.io/blogs/posts/pinduoduo-libpdd-secure-antitoken-evidence-boundaries/) | `2026-08-26` |
| `mobile` | [Dissecting Meituan `mtgsig`: Call-Chain Recovery, Hardening Architecture & Risk Boundaries](https://overkazaf.github.io/blogs/posts/meituan-mtgsig-dfp-risk-control-boundaries/) | `2026-08-26` |
| `drm` | [PlayReady SL3000 Deep Dive: Byte-Level PSSH, PRO/WRMHEADER, Certificate Chains & TEE](https://overkazaf.github.io/blogs/posts/playready-pro-license-sl3000-deep-dive/) | `2026-08-24` |
| `drm` | [Widevine PSSH to OEMCrypto L1: Reconstructing the Complete CENC/MediaDrm Trust Chain](https://overkazaf.github.io/blogs/posts/widevine-pssh-license-l1-deep-dive/) | `2026-08-24` |
| `deobf` | [All Branches Lead to One Switch: Engineering OLLVM CFF/BCF/MBA Deobfuscation at Scale](https://overkazaf.github.io/blogs/posts/ollvm-deobfuscation-engineering/) | `2026-06-05` |
| `tee` | [Four Exception Levels, Four Exploit Chains: ARM TrustZone EL0 → EL3 Privilege Escalation](https://overkazaf.github.io/blogs/posts/arm-trustzone-el0-to-el3-attack-chain-anatomy/) | `2026-05-09` |

**[→ Read all 25+ technical posts on +5 Security Research](https://overkazaf.github.io/blogs/)** · **[→ Explore the RE Field Manual](https://overkazaf.github.io/reverse_engineering/)** · **[→ Browse Conference Slides](https://overkazaf.github.io/share-slides/)**

---

### `0x04` · Loadout & Activity

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C%2FC%2B%2B-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

![Ghidra](https://img.shields.io/badge/Ghidra_11.x-bf360c?style=flat-square&logoColor=white)
![angr](https://img.shields.io/badge/angr-8e24aa?style=flat-square&logoColor=white)
![Z3](https://img.shields.io/badge/Z3_Solver-1a73e8?style=flat-square&logoColor=white)
![Frida](https://img.shields.io/badge/Frida_17-ef6c00?style=flat-square&logoColor=white)
![eBPF](https://img.shields.io/badge/eBPF-f57f17?style=flat-square&logoColor=black)
![Unicorn](https://img.shields.io/badge/Unicorn-333333?style=flat-square&logoColor=white)
![Capstone](https://img.shields.io/badge/Capstone_%2F_Keystone-555555?style=flat-square&logoColor=white)
![unidbg](https://img.shields.io/badge/unidbg-1565c0?style=flat-square&logoColor=white)
![radare2](https://img.shields.io/badge/radare2-424242?style=flat-square&logoColor=white)
![IDA Pro](https://img.shields.io/badge/IDA_Pro-4a148c?style=flat-square&logoColor=white)

![Android](https://img.shields.io/badge/Android_Internals-3DDC84?style=flat-square&logo=android&logoColor=black)
![ARM](https://img.shields.io/badge/ARM_TrustZone-0091BD?style=flat-square&logo=arm&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_Kernel_%2F_ELF-FCC624?style=flat-square&logo=linux&logoColor=black)
![Unsloth](https://img.shields.io/badge/Unsloth_%2F_llama.cpp-10b981?style=flat-square&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white)

<div align="center">

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=overkazaf&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9&ring_color=58a6ff" height="165" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=overkazaf&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&langs_count=8&hide=html,css,scss&exclude_repo=overkazaf" height="165" alt="Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=overkazaf&hide_border=true&background=0D1117&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=6e7681" width="49%" alt="GitHub Streak" />

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake-dark.svg" />
</picture>

</div>

---

### `0x05` · Contact & Disclaimer

- 🌐 **Portfolio Hub**: [https://overkazaf.github.io/overkazaf/](https://overkazaf.github.io/overkazaf/)
- 📝 **Security Blog (`+5`)**: [https://overkazaf.github.io/blogs/](https://overkazaf.github.io/blogs/) ([RSS Feed](https://overkazaf.github.io/blogs/index.xml))
- 📧 **Email**: [overkazaf@gmail.com](mailto:overkazaf@gmail.com)
- 💬 **WeChat**: `_0xAF_` *(please include a brief note on your research topic or purpose when adding)*
- ⚖️ **Research Ethics**: All open-source tooling and publications are developed strictly for academic research, defensive auditing, authorized testing, and software interoperability analysis.

<div align="center">

```text
0xaf@re-lab:~$ echo $MOTTO
DRM systems don't break themselves.
```

</div>
