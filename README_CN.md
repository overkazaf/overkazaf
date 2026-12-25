[English](./README.md) · **[简体中文](./README_CN.md)** · [作品集主页](https://overkazaf.github.io/overkazaf/?lang=zh) · [+5 安全研究博客](https://overkazaf.github.io/blogs/) · [逆向工程 Cookbook](https://overkazaf.github.io/reverse_engineering/) · [分享合集](https://overkazaf.github.io/share-slides/)

```text
0xaf@research:~$ whoami
0xaf (述而 / +5) — 安全研究员 @ 网易 · 前阿里云 · 北航
focus: DRM 与内容保护 · 二进制反混淆与符号执行 · Ghidra 程序分析 · 底层系统与逆向 Agent
```

---

### 开源系统与工具

#### Ghidra 二进制程序分析流水线 (`D810G → Structor → VulnHunter → Ponce → FuzzGen`)

| 项目 | 技术栈 | 简介 | 链接 |
| :--- | :--- | :--- | :--- |
| **[D810G](https://github.com/overkazaf/D810G)** | `Python` `Java` `Z3` `Unicorn` | Ghidra 7 阶段反混淆框架：支持 OLLVM/Tigress 控制流反平坦化、96 条 Z3 形式化验证 MBA 化简、不透明谓词消除及字符串/VM 还原。 | [文档站](https://overkazaf.github.io/D810G/) · [源码](https://github.com/overkazaf/D810G) |
| **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)** | `Java 21` `Ghidra 11.4+` | 跨过程 C 结构体、联合体、步进数组与无符号 (`-fno-rtti`) C++ 虚表类层次自动重建插件，支持全 SLEIGH 架构与无头导出。 | [文档站](https://overkazaf.github.io/Structor4Ghidra/) · [源码](https://github.com/overkazaf/Structor4Ghidra) |
| **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)** | `Python` `Java` `P-Code` `angr` | 融合 High P-Code SSA 与 `angr` VEX/Z3 路径可行性求解的二进制污点分析与 CWE 漏洞扫描器，支持 SARIF 2.1.0 报告。 | [文档站](https://overkazaf.github.io/VulnHunter4Ghidra/) · [源码](https://github.com/overkazaf/VulnHunter4Ghidra) |
| **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)** | `Python` `Java` `angr` `Z3` | Ghidra 交互式符号执行与污点追踪插件：支持在反编译视图直接标记 Find/Avoid 分支并批量求解 Z3 满足输入。 | [文档站](https://overkazaf.github.io/Ponce4Ghidra/) · [源码](https://github.com/overkazaf/Ponce4Ghidra) |
| **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)** | `Python` `Java` `angr` `AFL++` | 基于 Ghidra 参数约束切片、可达性评分与 Android JNI 桩代码合成的 AFL++ / libFuzzer Harness 自动生成工具。 | [文档站](https://overkazaf.github.io/FuzzGen4Ghidra/) · [源码](https://github.com/overkazaf/FuzzGen4Ghidra) |

#### 移动端脱壳、MITM 协议逆向与领域模型蒸馏

| 项目 | 技术栈 | 简介 | 链接 |
| :--- | :--- | :--- | :--- |
| **[unpack](https://github.com/overkazaf/unpack)** | `Python` `Frida` `eBPF` `DEX` | Android 自动化脱壳工作台：识别 24 类商业壳特征，提供内存扫描、反检测 Frida 与 `libart.so` eBPF 三引擎及 10 步 DEX 修复管线。 | [文档站](https://overkazaf.github.io/unpack/) · [源码](https://github.com/overkazaf/unpack) |
| **[cap](https://github.com/overkazaf/cap)** | `Go` `Wails` `Svelte` | 面向协议逆向的 MITM 抓包分析系统：内置签名算法推断、JADX 调用点关联、无 Schema Protobuf 解码、5 语言重放生成与 LLM JSONL 导出。 | [文档站](https://overkazaf.github.io/cap/) · [源码](https://github.com/overkazaf/cap) |
| **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)** | `Python` `Unsloth` `Frida 17` | 将 `GLM-5.4` (754B) 的 `.so` 静态 ABI 契约分析与三层执行校验 Frida 17 动态探针能力蒸馏至本地 `Qwen4-35B-A3B` (Colab L4 训练 / M5 离线推理)。 | [文档站](https://overkazaf.github.io/qwen4-distill-frida17/) · [源码](https://github.com/overkazaf/qwen4-distill-frida17) |

#### 可验证逆向 Agent 与 GPU 终端基础设施

| 项目 | 技术栈 | 简介 | 链接 |
| :--- | :--- | :--- | :--- |
| **[re-agent](https://github.com/overkazaf/re-agent)** | `Go` `TypeScript` `WebGL` | 基于证据账本治理的终端逆向与 CTF Agent：四角色模型路由、34 个纯 Go 内置二进制工具、多用例执行校验门禁与独立对抗审计。 | [文档站](https://overkazaf.github.io/re-agent/) · [源码](https://github.com/overkazaf/re-agent) |
| **[rift](https://github.com/overkazaf/rift)** | `Rust` `wgpu` `russh` `MCP` | 基于 `wgpu` 的纯 Rust GPU 终端：支持 OSC 133 命令块、多 Agent 协同督导、内置 `russh` 客户端、状态时间回溯与 32 项开发者工具。 | [文档站](https://overkazaf.github.io/rift/) · [源码](https://github.com/overkazaf/rift) |

#### Linux 底层沙箱、ELF 动态链接器与流媒体管线

| 项目 | 技术栈 | 简介 | 链接 |
| :--- | :--- | :--- | :--- |
| **[mini_rootfs](https://github.com/overkazaf/mini_rootfs)** | `C` `ELF64` `Android NDK` | 无容器极简 Linux/Android Rootfs 构建器及约千行纯 C 零依赖 ELF64 动态链接器（两阶段 `PT_LOAD` 映射、重定位与初始化链）。 | [文档站](https://overkazaf.github.io/mini_rootfs/) · [源码](https://github.com/overkazaf/mini_rootfs) |
| **[sidecar](https://github.com/overkazaf/sidecar)** | `C` `Linux Namespaces` | 无 Root 权限 Linux `CLONE_NEWUSER \| CLONE_NEWPID` Chroot 守护启动器：支持 PTY 输出流、毫秒级 TCP 端口就绪探测与优雅重启。 | [文档站](https://overkazaf.github.io/sidecar/) · [源码](https://github.com/overkazaf/sidecar) |
| **[aria](https://github.com/overkazaf/aria)** | `Python` `HTTP` `ISO-BMFF` | 无损音频流式服务管线：采用 64 深度全双工 TCP 流水线与 11 MiB 恒定内存 ISO-BMFF/fMP4 容器原地重构。 | [文档站](https://overkazaf.github.io/aria/) · [源码](https://github.com/overkazaf/aria) |

---

### 安全研究、手册与演讲

- **[+5 Security Research](https://overkazaf.github.io/blogs/)** ([仓库](https://github.com/overkazaf/blogs)) — 24 篇一手深度安全研究长文，涵盖 Widevine L1/L3、PlayReady SL3000、FairPlay、ARM TrustZone `EL0→EL3`、RP2350 硬件 DRM 与移动端风控签名边界。
- **[逆向工程 Cookbook](https://overkazaf.github.io/reverse_engineering/)** ([仓库](https://github.com/overkazaf/reverse_engineering)) — 194 章体系化逆向实战手册（111 篇 Android + 83 篇 Web），涵盖 Native VMP、白盒密码、Frida/eBPF 追踪与协议分析。
- **[可核查技术分享合集](https://overkazaf.github.io/share-slides/)** ([仓库](https://github.com/overkazaf/share-slides)) — 4 套 Agent 工程架构技术分享幻灯片（117 页），同步开源逐页讲稿与 `[A]/[B]/[C]` 一手源码核查笔记。

#### 代表性研究文章

| 时间 | 方向 | 文章 |
| :---: | :---: | :--- |
| `2026-10` | `symex` | [Ponce4Ghidra 符号执行实战：从 Crackme 分支取反到 19 字节密钥求解](https://overkazaf.github.io/blogs/posts/ponce4ghidra-symbolic-execution-crackme/) |
| `2026-09` | `hw-drm` | [在 RP2350 上从零构建并攻防一套完整硬件音频 DRM 系统](https://overkazaf.github.io/blogs/posts/rp2350-diy-audio-drm-from-scratch/) |
| `2026-08` | `mobile` | [拆解 `libpdd_secure.so` Anti-Token：采集链路与客户端逆向证据边界](https://overkazaf.github.io/blogs/posts/pinduoduo-libpdd-secure-antitoken-evidence-boundaries/) |
| `2026-08` | `drm` | [PlayReady SL3000 深度拆解：字节级 PSSH、PRO/WRMHEADER、证书链与 TEE](https://overkazaf.github.io/blogs/posts/playready-pro-license-sl3000-deep-dive/) |
| `2026-08` | `drm` | [有了 PSSH 还是拿不到 Key：从 L3 到 OEMCrypto L1 的完整信任链拆解](https://overkazaf.github.io/blogs/posts/widevine-pssh-license-l1-deep-dive/) |
| `2026-08` | `proto` | [把 Netflix MSL 拆成字节：三层信封、CBOR 整数键编码与真机 MediaDrm 复现](https://overkazaf.github.io/blogs/posts/netflix-msl-protocol-reverse-engineering/) |
| `2026-06` | `deobf` | [万支归宗一个 Switch：OLLVM 控制流平坦化、虚假控制流与 MBA 反混淆工程实践](https://overkazaf.github.io/blogs/posts/ollvm-deobfuscation-engineering/) |
| `2026-05` | `tee` | [四个异常级别与四条攻击链：ARM TrustZone EL0 → EL3 提权路径解剖](https://overkazaf.github.io/blogs/posts/arm-trustzone-el0-to-el3-attack-chain-anatomy/) |

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/overkazaf/overkazaf/output/github-snake-dark.svg" />
</picture>

`overkazaf@gmail.com` · WeChat `_0xAF_` · [RSS](https://overkazaf.github.io/blogs/index.xml) · *所有开源工具与研究文章仅用于学术研究、防御性安全审计与互操作性分析。*
