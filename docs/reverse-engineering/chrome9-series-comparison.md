# VIA/S3 Chrome9 全系列对比简表（IGP 家族）

> 用途：梳理 VIA Chrome9 集成显卡全家族的型号、芯片组、PCI ID、规格与驱动分支对应关系，供 OpenChrome / 开源驱动研究参考。
> 口径：**以 PCI Device ID（pci.ids / FreeBSD `pci_vendors`）为权威主键**；VIA 营销名与 PCI 字符串存在历史不一致（见 §5），规格以 VIA 官方 datasheet、主板厂规格页、XDC2017 OpenChrome 演讲交叉核对。标注“约/待核”的为公开资料未统一给出的项，不做臆测。
> 范围：本表只收录可由公开资料复核的硬件事实；对特定 Windows 驱动二进制的地址级逆向结论（函数表、对象布局、命令编码等）属于私有研究材料，不在本公开仓库提供。

---

## 1. 家族总览（5 个量产核心）

| 核心型号 | 对应芯片组 | PCI Device ID | 大致发布 | 定位 | 3D API | 视频加速 |
|---|---|---:|---|---|---|---|
| **Chrome9**（初代） | K8M890CE / K8N890CE（AMD K8） | `1106:3230` | 2006 | 首款 DX9 Chrome9，Vista Basic | DX9.0 / **SM2.0** / OpenGL 1.4 | Chromotion，MPEG-2，HDTV 1080p 输出 |
| **Chrome9 HC** | P4M900（Intel）、CN896 / VN896（VIA C7） | `1106:3371`（另有 `3260`） | 2006–2007 | 主流桌面/嵌入式 IGP，**本项目重点芯片** | DX9.0 / **SM2.0** / OpenGL 1.4（部分驱动报 1.5） | Chromotion CE，MPEG-2 解码+去块效应，部分资料含 H.264 |
| **Chrome9 HC3** | VX800 / VX820（单芯片 MSP） | `1106:1122` | 2008 | 低功耗移动/嵌入式，新增 HD 视频 | DX9.0 / SM2.0，M1 2D 引擎 | Chromotion 3.0，MPEG-2 + **VC-1** 统一解码 |
| **Chrome9 HCM** | VX855 / VX875（单芯片 MSP） | `1106:5122` | 2009-03 | HC3 小幅强化，视频解码增强 | DX9.0 / SM2.0，M1 2D 引擎 | 1080p **MPEG-2/H.264 VLD** + VC-1 加速，全硬件 H.264/MPEG-2/WMV9 |
| **Chrome9 HD** | VX900 / VX900H（单芯片 MSP） | `1106:7122` | 2010 | FullHD 高清平台，家族收官 | DX9.0 / SM2.0，M1 2D 引擎 | ChromotionHD 2.0，H.264/VC-1/MPEG-2/WMV9/MPEG-4，FullHD |

> 家族谱系：UniChrome / UniChrome Pro（Halcyon 命令引擎，DX7）→ **Chrome9**（Innovation 3D 引擎，DX9/SM2.0）→ HC → HC3/HCM（M1 2D 引擎）→ HD。之后转向 DX10.1 的 Chrome 520（VN1000）与 DX11 的 Chrome 645/640（VX11），**不再属于 Chrome9**（见 §4）。

---

## 2. 关键规格对比

| 项目 | Chrome9（K8M890） | **Chrome9 HC（3371）** | Chrome9 HC3（VX800） | Chrome9 HCM（VX855/VX875） | Chrome9 HD（VX900） |
|---|---|---|---|---|---|
| 核心频率 | 约 250 MHz 级（早期资料未单列） | **250 MHz** | 250 MHz（低功耗 VX800U/UT 变体 **166 MHz**） | 250 MHz 级 | **250 MHz**（显存 400 MHz，天极） |
| 显存类型/位宽 | DDR400（平台），UMA | DDR2-667，**64-bit**，有效 667 MT/s，带宽 ≈5.34 GB/s | DDR2-667，双通道 64-bit×2（最多 4 GB） | DDR2-800 | **单通道 DDR3-1066**（兼容 DDR2-800） |
| 最大共享显存 | 256 MB | **256 MB** | 256 MB 帧缓冲 | **512 MB** | 256 MB 帧缓冲 / 最大共享 **512 MB**（ASRock） |
| 着色器/管线 | 1 VS / 2 PS（SM2.0），双像素管线 | 1 VS / 2 PS，1 TMU / 1 ROP，填充率 ≈502 MPix/s | SM2.0；128-bit 2D（M1，硬件旋转） | SM2.0；M1 2D | SM2.0；M1 2D |
| RAMDAC | — | **2× 350 MHz** | **3× 10-bit 350 MHz** | **3× 10-bit 350 MHz** | 板级配置（CRT 最高 2048×1536@75） |
| 显示接口 | HDTV 编码器、DuoView、DVI | DuoView+、双 DVI、TV-out、LVDS（视板卡） | 3×RAMDAC、单/双通道 LVDS、18-bit TTL、DuoView+ | 单通道 LVDS、18-bit TTL、DuoView+、双独立显示 | CRT/D-Sub、DVI/HDMI/LVDS（视板卡），HDMI 音频 `1106:9170` |
| 视频引擎 | Chromotion | Chromotion CE | Chromotion 3.0 | Chromotion Video Engine | ChromotionHD 2.0 |
| 工艺 | 未统一标注 | 未在公开 datasheet 标注（业界常称 90 nm 级，**待核**） | 未统一标注（业界常称 65 nm 级，待核） | 未统一标注（业界常称 65 nm 级，待核） | **80 nm**（VX900/H datasheet） |
| 封装/TDP | 北桥芯片组 | 北桥芯片组 | 33×33 mm 单芯片，**TDP 5 W** | 27×27 mm 单芯片，**TDP 2.3 W** | 31×31 mm 单芯片 |
| 总线 | PCIe x16（外接独显） | PCIe x16 | PCIe 4-lane + 2×1-lane | PCIe（单芯片） | 1×8-lane + 3×1-lane PCIe |
| 驱动模型 | WDDM（Vista/Win7） | **WDDM 1.1（本项目重点）** | WDDM（Win7 驱动 v24.12.01g 等） | WDDM | WDDM（Win7 驱动 8.14.14.110） |

> 说明：Chrome9 全系 3D 都是**极简 Direct3D 9 / SM2.0 实现**，XDC2017 OpenChrome 演讲将其性能类比 Intel GMA 950（Gen3 IGP），卖点在低功耗与视频加速而非 3D 性能。营销材料常见的“DX9.0c”是宽松说法，硬件着色器能力为 **SM2.0**（VX800 datasheet、ASRock VX900 规格均明确 Pixel Shader 2.0）。

---

## 3. PCI Device ID 速查（VIA vendor `1106`）

| PCI ID | pci.ids 名称 | 对应核心/芯片组 | 备注 |
|---:|---|---|---|
| `1106:3230` | K8M890CE/K8N890CE [Chrome 9] | Chrome9 初代（K8M890/K8N890） | 早期 K8 平台 IGP |
| `1106:3260` | VIA Chrome9 HC IGP | Chrome9 HC（早期/特定 ID） | pci.ids 未标注具体芯片组，疑为早期步进/OEM |
| **`1106:3371`** | CN896/VN896/P4M900 [Chrome 9 HC] | **Chrome9 HC（本项目重点）** | P4M900 / VN896 / CN896 主图形设备 ID |
| `1106:1122` | VX800/VX820 Chrome 9 HC3 Integrated Graphics | Chrome9 HC3 | VX800/VX820 单芯片 |
| `1106:5122` | VX855/VX875 Chrome 9 HCM Integrated Graphics | Chrome9 HCM | VX855/VX875 共用 |
| `1106:7122` | VX900 Graphics [Chrome9 HD] | Chrome9 HD | VX900/VX900H 单芯片 |
| `1106:9170` | VX900 Graphics [Chrome9 HD] HDMI Audio | VX900 伴随音频 | 非图形功能 |
| `1106:6122` | VN1000 Graphics [Chrome 520 IGP] | **Chrome 520（后继，DX10.1）** | 非 Chrome9，见 §4 |
| `1106:3a01` | VX11 Graphics [Chrome 645/640] | **Chrome 645/640（后继，DX11）** | 非 Chrome9，见 §4 |

> 注：pci.ids 中另有若干未收录的步进 / OEM 设备 ID，其归属需结合具体驱动与硬件资料判断，本表不做臆测；对特定驱动二进制内部 ID 分支的逆向结论不在公开仓展开。

---

## 4. 易混产品：这些“Chrome”不是 Chrome9

| 产品 | 定位 | 与 Chrome9 的区别 |
|---|---|---|
| **S3 Chrome 430 GT / 440 GTX**（2008，独立显卡） | DX10.1 / SM4.1 / OpenGL 2.1，65 nm，PCIe 2.0 | 独立卡，统一着色器 32 SP；**不是 IGP、不是 Chrome9**，驱动为 S3Chrome 系列 |
| **S3 Chrome 530 GT / 540 GTX**（2008–2009，独立显卡） | DX10.1 / SM4.1 / OpenGL 3.0，DisplayPort | 同上，独立卡 |
| **Chrome 520 IGP**（VN1000，`1106:6122`，2010） | DX10.1 / SM4.0，32 SP、4 ROP，OpenGL 3.0/OpenCL 1.0，65 nm Fujitsu | Chrome500 架构的首个 IGP，Chrome9 的**下一代** |
| **Chrome 645 / 640**（VX11/H，`1106:3a01`，2010–2011） | DX11 / OpenGL 3.2，Chromotion 5.0 | 再下一代，非 Chrome9 |
| **Chrome 860 / 960 / 1080 / 1190**（兆芯 Zhaoxin KX-5000/6000/7000） | 国产 x86 集成显卡 | Chrome 架构的后续衍生，非 Chrome9 |

---

## 5. 命名澄清（避免被旧资料带偏）

1. **不存在独立的“Chrome9 HD+”量产型号**。公开资料与 pci.ids 中 Chrome9 家族止于 **HD（VX900）**；VX875 与 VX855 共用 HCM 的 PCI ID `5122`，并非“HD+”。早期（2006 年路线图）曾把 KM960/PM960 规划核心命名为 “Chrome9 HD”（450 MHz、DX9 SM2.0、H.264/VC-1/HDCP），该规划平台未量产，名称后被 2010 年的 VX900 复用——所以“Chrome9 HD”在不同年份资料里指过两个东西，**以 PCI ID `7122`/VX900 为准**。
2. **“Chrome9 HC” 与 “Chrome9 HC IGP” 与 “Chrome 9” 三个字符串并存**：K8M890 被 VIA 新闻稿称为“首款 Chrome9 HC IGP”，但 pci.ids 把 `3230` 标为 “Chrome 9”；`3260` 又单独标 “Chrome9 HC IGP”；`3371` 才是 “Chrome 9 HC”。硬件匹配一律以 **PCI ID** 为准。
3. **代号对应**：`Halcyon` = UniChrome 时代内部图形引擎代号；`Innovation` = Chrome9 改版 3D 引擎代号（DX9/SM2.0/GL1.4）；`M1` = HC3/HCM/HD 的改版 2D 引擎（硬件旋转）。

---

## 6. 主要来源

- PCI ID 权威库：FreeBSD `share/misc/pci_vendors`（Version 2026.02，源自 pci.ids）；DeviceHunt 各设备页（`1106:3371/1122/5122/7122/3260/6122`）
- VIA 官方 datasheet：VX800（`cdn-docs.av-iq.com/dataSheet/VX800_Datasheet.pdf`）、VX855（`VX855_Datasheet.pdf`）、VX900/H（`VX900_H_Datasheet.pdf`，80 nm）、CN896（`cdn.viaembedded.com/.../CN896...datasheet.pdf`）
- 主板厂规格：ASRock K8VM890（K8M890，DX9/SM2.0/256MB）、ASRock PV530-ITX（VX900，Chrome9 HD DX9/SM2.0/512MB）
- 家族与架构：XDC2017《Reviving the Development of OpenChrome》（x.org，Chrome9 五型号清单与定位）、Open WIKI / Wikipedia “S3 Chrome”（Innovation/M1/Halcyon 代号、家族芯片组对应）
- 媒体与实测：天极网 VX900 解析（250/400 MHz、ChromotionHD 2.0）、新浪科技 2006 KM960/PM960 路线图（早期 Chrome9 HD 450 MHz）、mynavi VX855 发布（2009-03，HCM/TDP 2.3W）、vgamuseum CN896（250 MHz/64-bit/5336 MB/s/管线数）
