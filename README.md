# Chrome9_Extension

> Fork of **[X11Libre/xf86-video-openchrome](https://github.com/X11Libre/xf86-video-openchrome)**（OpenChrome DDX，VIA UniChrome / Chrome9 集成显卡的 X.Org 驱动）。
> 本仓库由 [siquxhe](https://github.com/siquxhe) 维护，聚焦 **VIA Chrome9 HC（P4M900 / VN896 / CN896，PCI `VEN_1106&DEV_3371`）** 的公开硬件参考、开源驱动扩展与后续补丁。

**English summary.** This is a personal fork of the OpenChrome DDX driver (`X11Libre/xf86-video-openchrome`, MIT-licensed). It keeps the upstream driver source and history intact and adds public hardware-reference notes for the VIA Chrome9 HC IGP (P4M900 / VN896 / CN896, PCI ID `1106:3371`), plus a place for future Chrome9 HC patches. No proprietary VIA binaries, VBIOS images, or installer packages are redistributed here; address-level reverse-engineering material is kept in a separate private archive.

---

## 1. 这是什么

- 上游 `xf86-video-openchrome` 是 OpenChrome 项目的 X.Org DDX 2D / 视频加速驱动，其官方支持芯片列表明确包含 **`P4M900 / VN896 / CN896`**（见上游 [`README`](./README) 的 “Supported Chipsets”）。
- 本仓库在**完整保留上游源码与提交历史**的前提下，叠加：
  1. `docs/reverse-engineering/`：基于公开资料的 Chrome9 家族硬件参考与命名澄清；
  2. `patches/`：未来面向上游的 Chrome9 HC 修复 / 扩展补丁（当前为空）；
  3. 开源工程治理文件（`CONTRIBUTING.md`、`DCO`、PR 模板、`.gitignore` 等）。

> 本仓库目前以**公开文档与上游对照研究**为主，尚未产生可直接合入上游的驱动补丁；`patches/` 为空是有意为之，避免提交未经构建与硬件验证的代码。
> 对特定 Windows 驱动二进制的地址级逆向成果（函数表、对象布局、命令编码、仿真脚本等）属于**私有研究归档**，不在本公开仓库提供。

## 2. 与上游的关系

- 本仓库是 GitHub fork，fork 关系（parent/source）指向 `X11Libre/xf86-video-openchrome`，可直接向其发起 Pull Request。
- 本地配置两个远程：
  - `origin` → `https://github.com/siquxhe/Chrome9_Extension.git`（你的 fork）
  - `upstream` → `https://github.com/X11Libre/xf86-video-openchrome.git`（上游）
- 同步上游最新代码：

```bash
git fetch upstream
git checkout master
git rebase upstream/master      # 或 git merge upstream/master
git push origin master
```

详见 [`CONTRIBUTING.md`](./CONTRIBUTING.md#6-同步上游)。

## 3. 目标硬件

| 项目 | 值 |
|---|---|
| 核心 | VIA Chrome9 HC（IGP） |
| 芯片组 | P4M900（Intel 平台）、VN896 / CN896（VIA C7 平台） |
| PCI Device ID | `1106:3371`（另有早期 / 特定 ID `1106:3260`） |
| 驱动模型 | Windows WDDM 1.1（目标为 VIA Chrome9 HC 的 Windows 内核 / 用户态驱动；专有二进制不随仓分发） |
| 3D / 视频 | Direct3D 9 / Shader Model 2.0 / OpenGL 1.4；Chromotion CE |

完整家族对比（Chrome9 / HC / HC3 / HCM / HD、PCI ID、规格、命名澄清）见
[`docs/reverse-engineering/chrome9-series-comparison.md`](./docs/reverse-engineering/chrome9-series-comparison.md)。

## 4. 仓库结构

```text
.
├── README.md                     # 本文件（fork 入口，新增）
├── CONTRIBUTING.md               # 贡献规范、DCO、分支与提交约定（新增）
├── DCO                           # Developer Certificate of Origin 1.1（新增）
├── .github/
│   ├── ISSUE_TEMPLATE/           # 上游 issue 模板（保留，未改动）
│   ├── workflows/build.yml       # 上游 CI（保留）
│   └── PULL_REQUEST_TEMPLATE.md  # 新增 PR 模板
├── docs/
│   ├── README.md                  # 公开硬件参考索引与证据分级（新增）
│   └── reverse-engineering/
│       └── chrome9-series-comparison.md
├── patches/
│   └── README.md
├── src/ man/ tools/ configure.ac Makefile.am autogen.sh ...  # 上游 DDX 源码与构建（保留）
├── COPYING                       # 上游 MIT 许可证（保留）
└── README / NEWS / OldChangeLog  # 上游说明与变更记录（保留）
```

## 5. 公开资料与证据分级

公开文档采用三级证据口径，避免把推测当成事实：

- **A 级（可由公开机器可读资料复核）**：pci.ids、硬件 ID / INF、datasheet、上游源码、公开规格。
- **B 级（公开二手分析）**：社区 / 媒体 / 演讲资料；当与 A 级冲突时**以 A 级为准**。
- **C 级（开源旁证）**：OpenChrome 上游源码、VIA 公开资料、pci.ids 等；需注明代际差异（Windows WDDM 驱动与 Linux DDX 并非同一代码库）。

索引、材料范围与通用复现环境见 [`docs/README.md`](./docs/README.md)。

## 6. 构建上游驱动

本仓库的驱动源码即上游 OpenChrome DDX，使用 autotools 构建（以 `configure.ac` 与上游 [`README`](./README) 为准）：

```bash
./autogen.sh
./configure --prefix=/usr
make
sudo make install
```

Debian / Ubuntu 通常需要：`build-essential autoconf automake libtool pkg-config xserver-xorg-dev xutils-dev`。

> 注意：本 fork 尚未在干净环境中验证完整构建；如遇问题，请优先对照上游 CI（`.github/workflows/build.yml`）与上游 issue。

## 7. 贡献与 DCO

所有贡献必须遵循 [Developer Certificate of Origin](./DCO)，提交需带 `Signed-off-by`：

```bash
git commit -s -m "docs: add ..."
```

提交身份请使用与 DCO 一致的姓名 / 邮箱（本仓库已配置为 `Qiyou Wu <wuqiyou2002@126.com>`）。完整流程、分支模型与提交信息约定见 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。

## 8. 许可证

- **上游 OpenChrome DDX 源码**：沿用 [`COPYING`](./COPYING) 中的 MIT 许可证，版权归 OpenChrome 作者与贡献者所有。
- **本仓库新增的原创文档、脚本与治理文件**：除文件内另有声明外，同样按 MIT 许可证发布；文档在署名前提下欢迎转载与引用。

## 9. 免责声明与商标

- 本项目为个人逆向工程、互操作研究与开源驱动开发用途，**与 VIA Technologies、X11Libre、freedesktop.org、OpenChrome 项目均无隶属、背书或担保关系**。
- 本仓库**不包含、也不分发**任何 VIA 专有驱动二进制（`.sys/.dll`）、VBIOS / ROM 镜像、安装包或其解压产物；这些文件的版权归 VIA Technologies 或相应权利人所有。
- `VIA`、`Chrome9`、`Chrome9 HC`、`Chromotion`、`S3 Graphics` 等名称与商标归各自权利人所有，此处仅用于说明兼容对象。
- 公开结论基于可获得的公开资料与特定 Windows 7 驱动版本；不同驱动版本 / 芯片步进可能存在差异。
