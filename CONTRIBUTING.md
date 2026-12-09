# 贡献指南（Chrome9_Extension）

感谢你对 Chrome9 HC 公开硬件参考与 OpenChrome 扩展的兴趣。本仓库是 `X11Libre/xf86-video-openchrome` 的个人 fork，既承载上游驱动源码，也承载 Chrome9 HC 的公开硬件参考文档。请在提交前阅读本指南与 [DCO](./DCO)。

## 1. 行为准则

- 技术讨论聚焦事实、公开证据与可复现步骤，对事不对人。
- 尊重上游 OpenChrome / X11Libre 社区的工作与许可证。
- 不提交、不传播任何专有二进制、VBIOS / ROM、安装包或未经授权的大段反编译代码。

## 2. DCO 与签名（强制）

本项目使用 [Developer Certificate of Origin 1.1](./DCO)。每个提交都必须通过 `git commit -s` 附加 `Signed-off-by`，且该身份必须与提交作者一致：

```bash
git config user.name  "你的姓名"
git config user.email "你的邮箱"
git commit -s -m "..."
```

- `Signed-off-by` 表示你确认有权按项目许可证提交该贡献（DCO 全文见 `DCO` 文件）。
- 未签名的提交不会被接受；若已提交但漏签，可用 `git commit --amend -s` 补签后更新（已推送的提交需谨慎 rebase 并 force-push 自己的特性分支）。
- 本仓库维护者身份：`Qiyou Wu <wuqiyou2002@126.com>`（仓库级配置，不影响全局 git 身份）。

## 3. 分支模型

- `master`：始终与 `upstream/master` 保持同步，**不在其上直接提交**。
- 特性分支从最新 `master` 切出，命名建议：
  - `feat/<topic>`：驱动功能 / 补丁（如 `feat/chrome9-hc-display`）
  - `fix/<topic>`：缺陷修复
  - `docs/<topic>`：公开硬件参考 / 文档
  - `tools/<topic>`：通用工具 / 脚本
  - `chore/<topic>`：工程治理、CI、忽略规则

## 4. 提交信息

沿用上游 Conventional Commits 风格，首行不超过约 72 字符，正文说明“做了什么、为什么、公开证据来源”：

```text
<type>(<scope>): <subject>

<body>

Signed-off-by: ...
```

- 上游驱动代码改动使用 `openchrome:` 前缀（与上游历史一致），例如 `openchrome: fix ...`。
- 本 fork 新增内容使用：`docs:`（文档）、`tools:`（脚本）、`patches:`（补丁）、`chore:`（治理 / CI）。
- 公开文档提交请在正文给出证据级别（A/B/C）与可由公开资料复核的来源（PCI ID、datasheet、上游源码等）。

## 5. Pull Request 流程

1. 从最新 `upstream/master` 切出特性分支（见下节同步）。
2. 一个 PR 只解决一个主题；驱动改动需尽量在干净的 `upstream/master` 上可构建。
3. 填写 [PR 模板](./.github/PULL_REQUEST_TEMPLATE.md)，勾选检查项。
4. 确保所有提交均已 DCO 签名、CI（`.github/workflows/build.yml`）通过。
5. 若改动适合上游，可在本 fork 验证后向上游 `X11Libre/xf86-video-openchrome` 发起 PR；向上游提交时请遵循其自身的贡献流程与代码风格。

## 6. 同步上游

```bash
git fetch upstream
git checkout master
git rebase upstream/master      # 保持线性历史；若偏好合并可用 merge
git push origin master
```

- 同步后再把特性分支 rebase 到最新 `master`：`git rebase master`。
- **不要**对 `master` 使用 `git push --force`；force-push 仅用于你自己的特性分支。
- 若 rebase 中 `.gitignore`、`README` 等双方都改动的文件冲突，保留上游改动，并把本 fork 的新增内容（通常是新增文件）重新应用。

## 7. 代码与文档风格

- **驱动 C 代码**：遵循上游 OpenChrome / X.Org 风格（缩进、命名、提交前缀），以 `src/` 现有代码为准。
- **Python 工具**：遵循 PEP 8，优先标准库；如新增工具，在其目录 README 注明依赖与所需输入。
- **公开文档**：中文撰写，硬件术语与 PCI ID 保留原文；严格区分 A/B/C 证据级别，推测必须显式标注“待核 / 假设”。
- 公开文档中的事实应可由公开资料（pci.ids、datasheet、上游源码）复核；来自专有二进制的地址、偏移、命令字、对象布局等实现细节属于私有研究材料，**不提交到本公开仓**。

## 8. 逆向材料与合规红线

- **禁止提交**：VIA/S3 专有驱动二进制（`.sys/.dll/.exe`）、VBIOS / ROM（`.bin/.rom`）、安装包（`.zip/.7z/.msi/.cab`）、PDB / IDA / Ghidra 工程文件，以及大段未经授权的反编译代码。`.gitignore` 已默认忽略常见类型，提交前仍须 `git status` 核对。
- 完整证据包（含反编译片段、仿真 trace、原始二进制）因版权与体积原因**不进入公开 git 历史**；如需共享，请通过私有仓库、Release 附件或离线方式。
- 提交的文档 / 脚本必须是你有权发布的原创内容，或在 DCO 下可合法提交的内容。

## 9. 问题反馈

- 上游驱动本身的 bug / 构建问题：优先使用上游 issue 模板并反馈给 `X11Libre/xf86-video-openchrome`。
- 本 fork 特有的公开文档与驱动扩展问题：可在本仓库 issue 讨论；提交时请附上证据级别、复现步骤与相关公开资料 / 版本。**请勿在 issue 中粘贴专有二进制的地址级反编译细节或原始二进制。**
