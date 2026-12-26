**[English](./README.md)** · [简体中文](./README_CN.md) · [Portfolio](https://overkazaf.github.io/overkazaf/) · [+5 Security Research](https://overkazaf.github.io/blogs/) · [RE Cookbook](https://overkazaf.github.io/reverse_engineering/) · [Talks](https://overkazaf.github.io/share-slides/)

```text
0xaf@research:~$ whoami
0xaf (述而 / +5) — Binary Security Researcher @ NetEase · ex-Alibaba Cloud · BUAA
focus: Binary Security & Deobfuscation · Mobile Unpacking & DRM · Ghidra Program Analysis · Autonomous RE Agents & Linux Systems
```

---

### Open-Source Systems

#### Mobile Unpacking, MITM & Domain Distillation

| System | Stack | Summary | Links |
| :--- | :--- | :--- | :--- |
| **[unpack](https://github.com/overkazaf/unpack)** | `Python` `Frida` `eBPF` `DEX` | Android APK unpacker supporting 24 packer signatures across Memory, anti-detect Frida, and `libart.so` eBPF engines with a 10-step DEX repair pipeline. | [Docs](https://overkazaf.github.io/unpack/) · [Repo](https://github.com/overkazaf/unpack) |
| **[cap](https://github.com/overkazaf/cap)** | `Go` `Wails` `Svelte` | Reverse-engineering MITM proxy with signature algorithm inference, JADX call-site correlation, schema-less Protobuf decoding, and 5-language replay codegen. | [Docs](https://overkazaf.github.io/cap/) · [Repo](https://github.com/overkazaf/cap) |
| **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)** | `Python` `Unsloth` `Frida 17` | Distilling ELF `.so` static ABI contract analysis and execution-verified Frida 17 probes from `GLM-5.4` (754B) to `Qwen4-35B-A3B` on Colab L4 & Apple M5. | [Docs](https://overkazaf.github.io/qwen4-distill-frida17/) · [Repo](https://github.com/overkazaf/qwen4-distill-frida17) |

#### Autonomous RE Agents & Developer Terminal

| System | Stack | Summary | Links |
| :--- | :--- | :--- | :--- |
| **[re-agent](https://github.com/overkazaf/re-agent)** | `Go` `TypeScript` `WebGL` | Evidence-governed reverse-engineering and CTF agent with `Planner/Executor/Researcher/Auditor` routing, 34 pure-Go binary tools, and execution verification gates. | [Docs](https://overkazaf.github.io/re-agent/) · [Repo](https://github.com/overkazaf/re-agent) |
| **[rift](https://github.com/overkazaf/rift)** | `Rust` `wgpu` `russh` `MCP` | GPU-rendered Rust terminal emulator featuring OSC 133 command blocks, multi-agent supervision, pure-Rust SSH, state rewind, and 32 developer utilities. | [Docs](https://overkazaf.github.io/rift/) · [Repo](https://github.com/overkazaf/rift) |

#### Ghidra Program Analysis (`D810G → Structor → VulnHunter → Ponce → FuzzGen`)

| System | Stack | Summary | Links |
| :--- | :--- | :--- | :--- |
| **[D810G](https://github.com/overkazaf/D810G)** | `Python` `Java` `Z3` `Unicorn` | 7-pass Ghidra deobfuscation framework: OLLVM/Tigress CFF deflattening, 96 Z3-verified MBA simplification rules, opaque predicate removal, and VM/string recovery. | [Docs](https://overkazaf.github.io/D810G/) · [Repo](https://github.com/overkazaf/D810G) |
| **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)** | `Java 21` `Ghidra 11.4+` | Interprocedural C struct, union, strided array, and stripped (`-fno-rtti`) C++ vtable hierarchy reconstruction across SLEIGH architectures. | [Docs](https://overkazaf.github.io/Structor4Ghidra/) · [Repo](https://github.com/overkazaf/Structor4Ghidra) |
| **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)** | `Python` `Java` `P-Code` `angr` | Hybrid High P-Code SSA and `angr` VEX/Z3 binary taint analyzer for memory-corruption CWE detection with SARIF 2.1.0 reporting. | [Docs](https://overkazaf.github.io/VulnHunter4Ghidra/) · [Repo](https://github.com/overkazaf/VulnHunter4Ghidra) |
| **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)** | `Python` `Java` `angr` `Z3` | Interactive symbolic execution and taint steering inside Ghidra: mark Find/Avoid branches in the Decompiler and solve Z3 constraints. | [Docs](https://overkazaf.github.io/Ponce4Ghidra/) · [Repo](https://github.com/overkazaf/Ponce4Ghidra) |
| **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)** | `Python` `Java` `angr` `AFL++` | Automated AFL++ and libFuzzer harness synthesizer from Ghidra parameter recovery, reachability scoring, and Android JNI stub generation. | [Docs](https://overkazaf.github.io/FuzzGen4Ghidra/) · [Repo](https://github.com/overkazaf/FuzzGen4Ghidra) |

#### Linux Systems, ELF Linkers & Media Pipelines

| System | Stack | Summary | Links |
| :--- | :--- | :--- | :--- |
| **[mini_rootfs](https://github.com/overkazaf/mini_rootfs)** | `C` `ELF64` `Android NDK` | Minimal Linux/Android rootfs builder and ~1,000-LOC zero-dependency Bionic-style ELF64 dynamic linker (`PT_LOAD` `mmap`, relocations, `DT_INIT_ARRAY`). | [Docs](https://overkazaf.github.io/mini_rootfs/) · [Repo](https://github.com/overkazaf/mini_rootfs) |
| **[sidecar](https://github.com/overkazaf/sidecar)** | `C` `Linux Namespaces` | Unprivileged `CLONE_NEWUSER \| CLONE_NEWPID` chroot daemon launcher with PTY log streaming, TCP port readiness probing, and crash recovery. | [Docs](https://overkazaf.github.io/sidecar/) · [Repo](https://github.com/overkazaf/sidecar) |
| **[aria](https://github.com/overkazaf/aria)** | `Python` `HTTP` `ISO-BMFF` | Lossless audio service implementing depth-64 full-duplex decryption pipelining and constant-memory (~11 MiB) streaming ISO-BMFF container reconstruction. | [Docs](https://overkazaf.github.io/aria/) · [Repo](https://github.com/overkazaf/aria) |

---

### Publications & Field Manuals

- **[+5 Security Research](https://overkazaf.github.io/blogs/)** ([repo](https://github.com/overkazaf/blogs)) — 24 primary investigations into Widevine L1/L3, PlayReady SL3000, FairPlay, ARM TrustZone `EL0→EL3`, RP2350 hardware DRM, and mobile risk-control signatures.
- **[Reverse Engineering Cookbook](https://overkazaf.github.io/reverse_engineering/)** ([repo](https://github.com/overkazaf/reverse_engineering)) — 194-chapter structured Android (111) and Web (83) field manual covering native VMP, white-box cryptography, Frida/eBPF, and WebAssembly.
- **[Verifiable Technical Talks](https://overkazaf.github.io/share-slides/)** ([repo](https://github.com/overkazaf/share-slides)) — 4 Agent architecture slide decks (117 slides) paired with verbatim transcripts and `[A]/[B]/[C]` primary-source verification workbooks.

#### Selected Papers

| Date | Area | Investigation |
| :---: | :---: | :--- |
| `2026-10` | `symex` | [Ponce4Ghidra Symbolic Execution in Action: From Crackme to 19-Byte License Key](https://overkazaf.github.io/blogs/posts/ponce4ghidra-symbolic-execution-crackme/) |
| `2026-09` | `hw-drm` | [Building & Attacking a Hardware Audio DRM System from Scratch on RP2350](https://overkazaf.github.io/blogs/posts/rp2350-diy-audio-drm-from-scratch/) |
| `2026-08` | `mobile` | [Inside `libpdd_secure.so` Anti-Token: Telemetry & Client-Side Evidence Boundaries](https://overkazaf.github.io/blogs/posts/pinduoduo-libpdd-secure-antitoken-evidence-boundaries/) |
| `2026-08` | `drm` | [PlayReady SL3000 Deep Dive: Byte-Level PSSH, PRO/WRMHEADER, Certificate Chains & TEE](https://overkazaf.github.io/blogs/posts/playready-pro-license-sl3000-deep-dive/) |
| `2026-08` | `drm` | [From PSSH to OEMCrypto L1: Reconstructing the Complete Widevine CENC Trust Chain](https://overkazaf.github.io/blogs/posts/widevine-pssh-license-l1-deep-dive/) |
| `2026-08` | `proto` | [Dissecting Netflix MSL into Bytes: Envelope Nesting, CBOR Integer Keys & MediaDrm](https://overkazaf.github.io/blogs/posts/netflix-msl-protocol-reverse-engineering/) |
| `2026-06` | `deobf` | [All Branches Lead to One Switch: Engineering OLLVM CFF/BCF/MBA Deobfuscation](https://overkazaf.github.io/blogs/posts/ollvm-deobfuscation-engineering/) |
| `2026-05` | `tee` | [Four Exception Levels, Four Exploit Chains: ARM TrustZone EL0 → EL3 Anatomy](https://overkazaf.github.io/blogs/posts/arm-trustzone-el0-to-el3-attack-chain-anatomy/) |

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake-dark.svg" />
</picture>

`overkazaf@gmail.com` · WeChat `_0xAF_` · [RSS](https://overkazaf.github.io/blogs/index.xml) · *All systems and publications are solely for academic research, defensive auditing, and interoperability analysis.*
