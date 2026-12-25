<div align="center">

[English](./README.md) · **[简体中文](./README_CN.md)** · [交互式开源矩阵 ↗](https://overkazaf.github.io/overkazaf/?lang=zh) · [+5 安全研究博客 ↗](https://overkazaf.github.io/blogs/)

<a href="https://overkazaf.github.io/overkazaf/?lang=zh"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=2800&pause=900&color=58A6FF&center=true&vCenter=true&multiline=true&random=false&width=760&height=80&lines=0xaf+(%E8%BF%B0%E8%80%8C)+%E2%94%82+Reverse+Engineer+%26+Security+Tool+Builder;Ghidra+Program+Analysis+%C2%B7+Android+RE+%C2%B7+DRM+%C2%B7+AI+Security+Agents" alt="0xaf (述而) — 安全研究员与开源工具作者" /></a>

**DRM 与安全研究员 @ [网易 NetEase](https://www.netease.com) · 曾任 [阿里云 Alibaba Cloud](https://www.alibabacloud.com) & Acxiom**

[![Portfolio](https://img.shields.io/badge/Portfolio-overkazaf.github.io%2Foverkazaf-0d1117?style=flat-square&logo=githubpages&logoColor=58a6ff)](https://overkazaf.github.io/overkazaf/?lang=zh)
[![Blog](https://img.shields.io/badge/Blog-+5_Security_Research-0d1117?style=flat-square&logo=hugo&logoColor=58a6ff)](https://overkazaf.github.io/blogs/)
[![Cookbook](https://img.shields.io/badge/Cookbook-%E9%80%86%E5%90%91%E5%AE%9E%E6%88%98%E6%89%8B%E5%86%8C-0d1117?style=flat-square&logo=bookstack&logoColor=3fb950)](https://overkazaf.github.io/reverse_engineering/)
[![Talks](https://img.shields.io/badge/Talks-%E5%8F%AF%E6%A0%B8%E6%9F%A5%E6%8A%80%E6%9C%AF%E5%88%86%E4%BA%AB-0d1117?style=flat-square&logo=googleslides&logoColor=d2a8ff)](https://overkazaf.github.io/share-slides/)
[![Email](https://img.shields.io/badge/Email-overkazaf%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=ea4335)](mailto:overkazaf@gmail.com)
[![WeChat](https://img.shields.io/badge/WeChat-__0xAF__-0d1117?style=flat-square&logo=wechat&logoColor=07c160)](#0x05--%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F%E4%B8%8E%E7%A0%94%E7%A9%B6%E5%A3%B0%E6%98%8E)
[![Followers](https://img.shields.io/github/followers/overkazaf?label=Follow&style=flat-square&logo=github&color=0d1117&logoColor=58a6ff)](https://github.com/overkazaf)
[![Visitors](https://komarev.com/ghpvc/?username=overkazaf&style=flat-square&color=0d1117&label=Visitors)](https://github.com/overkazaf)

</div>

---

### `0x00` · 研究简介与核心方向

```text
0xaf@re-lab:~$ whoami && cat /etc/career
0xaf (述而 / +5) — 逆向工程与二进制分析研究员 · 系统与 AI 安全工具构建者
ECUST (华东理工) → BUAA (北航) → Acxiom → Alibaba Cloud (阿里云) → NetEase (网易 · 现职)
```

> **10+ 年后端系统研发、DRM 内容保护与二进制逆向实战经验**。长期深耕商业级流媒体 DRM 体系、移动端强加固对抗与底层可信执行环境（TEE），致力于将 **编译器静态 IR（High P-Code SSA）**、**符号执行与约束求解（angr/Z3）**、**内核/运行时动态插桩（Frida/eBPF）** 与 **垂域蒸馏大模型** 融合为开箱即用的开源安全工程基础设施。

- 🛡️ **二进制程序分析与反混淆（Binary Analysis & Deobfuscation）** — OLLVM/Tigress 控制流平坦化还原（Unicorn 仿真）、Z3 形式化验证的 96 条混合布尔算术（MBA）化简、不透明谓词消除、Native VMP 字节码追踪及污点/符号执行分析。
- 🧩 **Ghidra 全栈程序分析套件（Ghidra Program Analysis Suite）** — 面向 Ghidra 11.x 的五位一体原生扩展矩阵：反混淆、跨过程无 RTTI（`-fno-rtti`）C/C++ 结构体与虚表重建、High P-Code SSA + `angr` VEX/Z3 混合污点 CWE 漏洞扫描（支持 SARIF CI/CD 门禁）、交互式符号执行，以及 AFL++/libFuzzer Harness 自动生成。
- 📱 **Android 脱壳、DRM 安全与 MITM 流量逆向（Mobile RE, DRM & MITM）** — 流媒体与硬件内容保护（**Widevine L1/L3 · FairPlay + KSM · PlayReady SL3000 · ARM TrustZone EL0→EL3 · RP2350 TrustZone-M**）、覆盖 24 家厂商的三引擎自动脱壳（Memory / Frida / eBPF）、主流风控签名算法边界研究（`MetaSec` · `MTGSig` · `SecurityGuard` · `libpdd_secure` · `Shield`）与关联 JADX 源码的 MITM 代理。
- 🤖 **安全 AI Agent 与垂域大模型蒸馏（AI Agents & LLM Distillation）** — 多席位路由（`planner` / `executor` / `researcher`）终端逆向/CTF 智能体，以及面向 `.so` 静态 ABI 契约分析 + Frida 17 动态探针生成的 `GLM-5.4` (754B) → `Qwen4-35B-A3B` Unsloth GGUF Packed LoRA 蒸馏管线。
- ⚙️ **系统编程与 Rust 开发者基建（Systems & Rust Tooling）** — ~82K 行纯 Rust + `wgpu` GPU 加速的 AI 原生赛博终端模拟器、零依赖 ~1,000 行纯 C 自定义 ELF 动态链接器与最小化 rootfs，以及基于 Linux User Namespace 的免 Root 沙箱守护进程。

---

### `0x01` · Ghidra 二进制分析五阶段协同流水线

```text
  高强度加固 / 去符号二进制样本 (ELF · PE · Mach-O · Android JNI .so · 裸机固件)
        │
        ├──► [1] D810G              OLLVM/Tigress 平坦化还原 + 96 条 Z3 验证 MBA 化简 + 字符串/VMP 还原
        ├──► [2] Structor4Ghidra    跨调用图 C 结构体/联合体恢复 + 无 RTTI (-fno-rtti) 剥离符号 C++ 虚表重建
        ├──► [3] VulnHunter4Ghidra  High P-Code SSA + angr VEX/Z3 双引擎污点追踪与 CWE 漏洞审计 (SARIF 2.1.0)
        ├──► [4] Ponce4Ghidra       Ghidra 反编译视图内直接标记 Find/Avoid 路径，交互式求解 Z3 多组约束输入
        └──► [5] FuzzGen4Ghidra     四维目标打分 + JNI 桩合成，一键导出可编译 AFL++ / libFuzzer / NDK Harness
```

---

### `0x02` · 开源旗舰项目矩阵（16 个原创项目）

> 💡 访问交互式开源导航站 **[overkazaf.github.io/overkazaf](https://overkazaf.github.io/overkazaf/?lang=zh)**，支持按方向、语言、技术标签实时检索全部 **16 个原创开源项目** 及其在线文档站点。

#### 🛡️ 1. Ghidra 二进制程序分析与反混淆套件

| 项目 | 技术栈 | 核心技术亮点（1-Line Punchline） | 链接 |
| :--- | :---: | :--- | :---: |
| **[D810G](https://github.com/overkazaf/D810G)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/D810G?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/D810G) | `Python` `Java`<br/>`Z3` `Unicorn` | Ghidra 全功能反混淆框架：OLLVM/Tigress 平坦化还原、**96 条 Z3 证明 MBA 化简规则**、不透明谓词与虚假控制流消除、字符串解密及 VM 反虚拟化（398 项测试，支持插件与独立 CLI）。 | [Repo](https://github.com/overkazaf/D810G)<br/>[Docs / Live Site](https://overkazaf.github.io/D810G/) |
| **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/VulnHunter4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/VulnHunter4Ghidra) | `Python` `Java`<br/>`P-Code` `angr` | **High P-Code SSA + angr VEX/Z3** 双引擎二进制污点追踪与有状态 CWE 漏洞扫描工作台（覆盖 UAF、Double Free、整数溢出、栈越界），支持 `ELF/PE/Mach-O/.so/固件` 与 **SARIF 2.1.0** CI 门禁。 | [Repo](https://github.com/overkazaf/VulnHunter4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/VulnHunter4Ghidra/) |
| **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/Structor4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/Structor4Ghidra) | `Java 21`<br/>`Ghidra 11.4+` | 零外部依赖纯 Java 跨过程结构体、联合体冲突消解、步长数组识别与 **无 RTTI（`-fno-rtti`）去符号 C++ 类/虚表重建** 工作台（突破 4 KB 截断限制，支持全 SLEIGH 架构与无头导出 `.h`）。 | [Repo](https://github.com/overkazaf/Structor4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/Structor4Ghidra/) |
| **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/FuzzGen4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/FuzzGen4Ghidra) | `Python` `Java`<br/>`angr` `AFL++` | 基于 Ghidra + `angr` 的自动化 Fuzz Harness 生成器：四维目标打分、反编译参数恢复、`JNIEnv`/`JavaVM` 桩代码自动合成、非导出函数基址偏移调用，一键生成 **AFL++ / libFuzzer / Android NDK** 工程包。 | [Repo](https://github.com/overkazaf/FuzzGen4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/FuzzGen4Ghidra/) |
| **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/Ponce4Ghidra?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/Ponce4Ghidra) | `Python` `Java`<br/>`angr` `Z3` | Ghidra 交互式符号执行与污点分析插件：支持 `argv`/函数参数/寄存器/内存四类符号化，在反编译器或汇编视图右键标记 Find/Avoid 地址即可自动枚举 Z3 约束解。 | [Repo](https://github.com/overkazaf/Ponce4Ghidra)<br/>[Docs / Live Site](https://overkazaf.github.io/Ponce4Ghidra/) |

#### 📱 2. Android 自动脱壳、MITM 逆向代理与嵌入式系统基建

| 项目 | 技术栈 | 核心技术亮点（1-Line Punchline） | 链接 |
| :--- | :---: | :--- | :---: |
| **[unpack](https://github.com/overkazaf/unpack)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/unpack?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/unpack) | `Python` `Frida`<br/>`eBPF` `DEX` | Android 全链路自动脱壳管线（`scan → dump → repair → verify`）：识别 **24 家主流商业壳厂商**，内置三套脱壳引擎（`/proc/pid/mem`、含 7 项反检测绕过的 Frida、`libart.so` eBPF uprobe）与 7 步 DEX 修复。 | [Repo](https://github.com/overkazaf/unpack)<br/>[Docs / Live Site](https://overkazaf.github.io/unpack/) |
| **[cap](https://github.com/overkazaf/cap)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/cap?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/cap) | `Go` `Wails`<br/>`Svelte` | 专为移动逆向打造的桌面端 MITM 抓包与分析代理：输出 LLM 友好型 JSONL、自动推断签名算法、**关联定位 JADX 反编译源码行（Retrofit/OkHttp）**、无 Schema Protobuf 解析及 5 语言重放代码生成。 | [Repo](https://github.com/overkazaf/cap)<br/>[Docs / Live Site](https://overkazaf.github.io/cap/) |
| **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/qwen4-distill-frida17?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/qwen4-distill-frida17) | `Jupyter` `Unsloth`<br/>`Frida 17` `GGUF` | 动静结合大模型蒸馏实战：在 Colab Pro L4 (24GB) 上将 `GLM-5.4` (754B) 的 **ELF `.so` 静态契约分析 + Frida 17 动态探针能力** 蒸馏至 `Qwen4-35B-A3B`，并在 32GB M5 Mac 上通过 `llama.cpp` SSD Engram 卸载离线高速运行。 | [Repo](https://github.com/overkazaf/qwen4-distill-frida17)<br/>[Docs / Live Site](https://overkazaf.github.io/qwen4-distill-frida17/) |
| **[mini_rootfs](https://github.com/overkazaf/mini_rootfs)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/mini_rootfs?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/mini_rootfs) | `C` `ELF`<br/>`Linker` | 纯 C 实现的最小化 Linux/Android rootfs 构建器与 **~1,000 行零依赖自定义 ELF 动态链接器**（手写 `PT_LOAD` 映射、符号哈希表查找、重定位与 `.init_array`），用于无容器嵌入式 `.so` 沙箱执行。 | [Repo](https://github.com/overkazaf/mini_rootfs)<br/>[Docs / Live Site](https://overkazaf.github.io/mini_rootfs/) |

#### 🤖 3. 安全 AI 智能体与 GPU 终端工具链

| 项目 | 技术栈 | 核心技术亮点（1-Line Punchline） | 链接 |
| :--- | :---: | :--- | :---: |
| **[rift](https://github.com/overkazaf/rift)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/rift?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/rift) | `Rust`<br/>`wgpu` `MCP` | ~82K 行纯 Rust 编写的 GPU 加速 AI 原生赛博终端：OSC 133 命令块、**多编码 Agent 指挥舱（Mission Control）**、策略自动审批、内置 MCP Server、SSH 管理器、Time Warp 屏幕时光回溯与 32 款内置开发工具。 | [Repo](https://github.com/overkazaf/rift)<br/>[Docs / Live Site](https://overkazaf.github.io/rift/) |
| **[re-agent](https://github.com/overkazaf/re-agent)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/re-agent?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/re-agent) | `Go`<br/>`TypeScript` | 终端原生逆向工程与 CTF 智能体：**planner / executor / researcher 三席位模型路由**、9 种工作流模式、24 款本地二进制工具、实时推理遥测看板，深度联动 radare2/Ghidra/JADX/Frida/unidbg。 | [Repo](https://github.com/overkazaf/re-agent)<br/>[Docs / Live Site](https://overkazaf.github.io/re-agent/) |

#### 🎧 4. 无损音频管线与 Linux 免 Root 沙箱

| 项目 | 技术栈 | 核心技术亮点（1-Line Punchline） | 链接 |
| :--- | :---: | :--- | :---: |
| **[aria](https://github.com/overkazaf/aria)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/aria?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/aria) | `Python`<br/>`ALAC` `HTTP` | 无损音频流处理服务与研究管线：提供支持 AAC 与 **Hi-Res ALAC (24-bit/48kHz)** 的 HTTP API、FairPlay KSM 密钥交换解密链路与 `m3u8` 分片重封装。 | [Repo](https://github.com/overkazaf/aria)<br/>[Docs / Live Site](https://overkazaf.github.io/aria/) |
| **[sidecar](https://github.com/overkazaf/sidecar)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/sidecar?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/sidecar) | `C`<br/>`Linux Namespaces` | 轻量级 **免 Root Linux User Namespace (`CLONE_NEWUSER`) chroot 启动器** 与守护进程：专为隔离运行 FairPlay 解密辅助服务设计，支持 PTY 日志流、端口就绪探针与优雅热重启。 | [Repo](https://github.com/overkazaf/sidecar)<br/>[Docs / Live Site](https://overkazaf.github.io/sidecar/) |

#### 📚 5. 逆向工程实战手册、安全研究博客与技术演讲集

| 项目 | 技术栈 | 核心技术亮点（1-Line Punchline） | 链接 |
| :--- | :---: | :--- | :---: |
| **[reverse_engineering](https://github.com/overkazaf/reverse_engineering)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/reverse_engineering?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/reverse_engineering) | `HTML`<br/>`实战手册` | 系统化逆向工程实战 Cookbook：涵盖 **DRM 内容保护内部机制、Android Native VMP 与加固对抗、Frida/eBPF 动态追踪及二进制漏洞利用** 方法论。 | [Repo](https://github.com/overkazaf/reverse_engineering)<br/>[Docs / Live Site](https://overkazaf.github.io/reverse_engineering/) |
| **[blogs](https://github.com/overkazaf/blogs)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/blogs?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/blogs) | `Hugo`<br/>`25+ 深度长文` | **+5 Security Research 安全研究博客** — 聚焦 Widevine L1/L3、PlayReady SL3000、RP2350 硬件 DRM、ARM TrustZone EL0→EL3、OLLVM 反混淆及大厂移动端风控签名体系的一手拆解。 | [Repo](https://github.com/overkazaf/blogs)<br/>[Docs / Live Site](https://overkazaf.github.io/blogs/) |
| **[share-slides](https://github.com/overkazaf/share-slides)**<br/>[![Stars](https://img.shields.io/github/stars/overkazaf/share-slides?style=flat-square&color=58a6ff&labelColor=0d1117)](https://github.com/overkazaf/share-slides) | `HTML`<br/>`[A] 级证据核查` | 技术分享合集：包含 **在线 Slides、逐页完整讲稿及每条断言背后的 `[A]` 级一手事实核查笔记（`NOTES.md`）**，只放读者可自行复现验证的硬核事实。 | [Repo](https://github.com/overkazaf/share-slides)<br/>[Docs / Live Site](https://overkazaf.github.io/share-slides/) |

---

### `0x03` · 实验室精选研究文章（Dispatches from the Lab）

```text
0xaf@re-lab:~$ tail -n 8 /var/log/research.log
```

| 领域 | 深度研究文章 | 日期 |
| :---: | :--- | :---: |
| `符号执行` | [右键点两下，密码就出来了 — Ponce4Ghidra 符号执行实战：从 crackme 到 19 字节 license key](https://overkazaf.github.io/blogs/posts/ponce4ghidra-symbolic-execution-crackme/) | `2026-10-03` |
| `硬件 DRM` | [用 RP2350 从零搭建一个音频 DRM 系统（密钥分层 + TrustZone-M + 8 种攻击自评）](https://overkazaf.github.io/blogs/posts/rp2350-diy-audio-drm-from-scratch/) | `2026-09-30` |
| `移动风控` | [拆开 anti-token 以后 — 拼多多 `libpdd_secure.so` 历史样本中的环境记录与服务端盲区](https://overkazaf.github.io/blogs/posts/pinduoduo-libpdd-secure-antitoken-evidence-boundaries/) | `2026-08-26` |
| `移动风控` | [签名过了，订单就安全吗 — 拆解美团 `mtgsig`：调用链还原、加固架构与算法边界](https://overkazaf.github.io/blogs/posts/meituan-mtgsig-dfp-risk-control-boundaries/) | `2026-08-26` |
| `DRM 安全` | [一段 UTF-16 XML 凭什么管住 4K？PlayReady SL3000 套娃式信任链深度剖析](https://overkazaf.github.io/blogs/posts/playready-pro-license-sl3000-deep-dive/) | `2026-08-24` |
| `DRM 安全` | [有了 PSSH 还是拿不到 Key，从 L3 到 OEMCrypto L1 有多远 — Widevine 完整信任链还原](https://overkazaf.github.io/blogs/posts/widevine-pssh-license-l1-deep-dive/) | `2026-08-24` |
| `反混淆` | [所有分支都指向同一个 switch，然后呢 — OLLVM 三大混淆 Pass 工程原理与去混淆实战](https://overkazaf.github.io/blogs/posts/ollvm-deobfuscation-engineering/) | `2026-06-05` |
| `TEE 安全` | [四层特权，四条链，一个目标 — ARM TrustZone EL0 → EL3 提权攻击链解剖](https://overkazaf.github.io/blogs/posts/arm-trustzone-el0-to-el3-attack-chain-anatomy/) | `2026-05-09` |

**[→ 阅读 +5 Security Research 全部 25+ 篇深度长文](https://overkazaf.github.io/blogs/)** · **[→ 查阅逆向工程实战手册](https://overkazaf.github.io/reverse_engineering/)** · **[→ 在线浏览技术分享 Slides](https://overkazaf.github.io/share-slides/)**

---

### `0x04` · 技术栈与研发动态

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

### `0x05` · 联系方式与研究声明

- 🌐 **开源项目交互导航站**: [https://overkazaf.github.io/overkazaf/?lang=zh](https://overkazaf.github.io/overkazaf/?lang=zh)
- 📝 **安全研究博客 (`+5`)**: [https://overkazaf.github.io/blogs/](https://overkazaf.github.io/blogs/) ([RSS 订阅](https://overkazaf.github.io/blogs/index.xml))
- 📧 **电子邮箱**: [overkazaf@gmail.com](mailto:overkazaf@gmail.com)
- 💬 **微信 (WeChat)**: `_0xAF_` *（添加时请备注来意或技术交流方向）*
- ⚖️ **合规声明**: 本主页所列开源工具与技术文章仅用于学术研究、防御性安全审计、授权测试与软件互操作性分析。

<div align="center">

```text
0xaf@re-lab:~$ echo $MOTTO
DRM systems don't break themselves.
```

</div>
