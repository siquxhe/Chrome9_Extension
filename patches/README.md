# patches/

本目录用于存放针对 OpenChrome DDX（`X11Libre/xf86-video-openchrome`）的 Chrome9 HC 扩展与修复补丁。

## 当前状态

**为空。** 第一阶段以公开硬件参考文档与上游代码对照研究为主，尚未产生经过干净构建与硬件 / 仿真验证、可直接合入上游的驱动补丁。为避免提交未经证实的代码，这里暂不放占位补丁。

## 补丁规范（后续提交时遵循）

1. 基于最新 `upstream/master` 制作，优先使用 `git format-patch` 生成的统一 diff（`.patch`），或在独立特性分支上提交后通过 PR 合并。
2. 每个补丁只解决一个主题，提交信息遵循上游风格（`openchrome: ...`）并带 DCO `Signed-off-by`（见 `../CONTRIBUTING.md`）。
3. 提交前在干净的 `upstream/master` 上验证：
   - `./autogen.sh && ./configure && make` 通过；
   - 尽量在 Chrome9 HC（P4M900/VN896/CN896）真机或等效仿真上验证；
   - 不引入专有二进制或未经授权的反编译片段。
4. 补丁中涉及的硬件 ID、寄存器与可由公开资料复核的行为，应在提交信息或 `docs/reverse-engineering/` 中给出 A/B/C 级证据；来自专有二进制的地址、偏移、命令字等实现细节不应进入公开补丁。

## 可能的方向（仅为研究线索，非承诺）

- Chrome9 HC 显示 / 2D / 视频路径在现代 X.Org / 内核下的兼容性与健壮性修复；
- 2D（M1 引擎）与视频加速（Chromotion CE）在现代环境下的适配；
- 与公开硬件资料及上游代码交叉验证后的开源实现改进。

以上方向均需先完成上游代码对照、构建与验证，再决定是否形成补丁或向上游提交 PR。
