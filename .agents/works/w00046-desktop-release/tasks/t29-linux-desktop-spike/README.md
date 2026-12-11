---
schema: nbook.task/v2
taskId: t29-linux-desktop-spike
status: active
updated: 2026-12-12
---

# Linux 桌面验证性构建

## 目标与范围

在本机跑通现有桌面壳的 Linux 构建与启动，摸清缺口并确定正式实现范围

合同：待补充（链接具体 Spec，或说明行为合同是否改变）。

## 当前状态

2026-12-12 已在本机跑通现有桌面壳的 Linux 构建、安装与启动，并修掉启动后挡路的第一个产品缺陷。

- 构建链：Bun 1.4.5；Hutch 0.31.0 装在 `/home/liu/.local/share/hutch-neurobook`，运行时必须设 `HUTCH_HOME`；Electrobun 2.0.8 的 devkit 因 Hutch 下载器报 `HttpConnectionClosing`，按 2.0.1 的目录布局手工装到 `releases/electrobun/2.0.8/linux-x64`，并写入 `.core-complete` 的 sha256。桌面工程自己的 Bun 工具链是 1.4.4。
- 已构建并安装：`bun run release:smoke`、`bun desktop/scripts/build.ts ../../dist/release/release-manifest.json --os linux --cpu x64`、`hutch electrobun build --env=stable` 均通过；产物在 `packages/neuro-book/desktop/build/stable-linux-x64/NeuroBook`，安装到 `~/.local/share/io.github.notnotype.neurobook/stable`。
- 启动后书架与工作台能打开；点“新建作品”时发现对话框只有标题和页脚，正文为空白，取消、Esc 与点遮罩都无响应，Web 进程还持续占 CPU。
- 根因在 nb-ui 的共享对话框，不在 Linux 打包：`ModalDialog` 的面板是 `height: fit-content` 的纵向 flex 容器，`DialogSurface` 正文用 Tailwind `flex-1`（`flex: 1 1 0%`）；WebKitGTK 2.52.6 在 auto 高度里先按 0 基准算正文，正文的 `min-height: 0` 又允许它缩到 0。Chromium 与 happy-dom 都正常，所以此前的测试没覆盖到。
- 已改 `packages/nb-ui/src/components/feedback/DialogSurface.vue`：正文改用 `flex-auto`（`flex: 1 1 auto`）；并在 `packages/nb-ui/docs/design-language.md` 的“踩过的坑”新增 #94，记录现象、根因与判据。提交 `371bca11e`。
- 验证：`packages/nb-ui` 的 `bun run test` 56 个文件、733 条通过；`bun run docs:check` 通过；`bun run governance:check` 通过。无头 WebKitGTK 2.52.6 在 1280×900 量到短内容面板 92px、正文 34px，长内容面板 765px、正文 707px 且 `scrollHeight` 914px，确认短内容按内容撑开、长内容在正文内滚动；nbook/macos × light/dark 四组合与 390px 视口下正文高度均大于 0。
- 已用同一提交重新构建 Linux 包，产物内含 `.flex-auto{flex:auto}`。启动安装版做最终确认仍需开发者同意。
- 生成的 `.desktop` 原先没有 `Icon=`：`electrobun.config.ts` 只配了 Windows 与 macOS 图标。已从 `brand/logo/06-production/desktop/linux/neurobook.png` 复制 512×512 PNG 到 `desktop/assets/neurobook.png`，加 `build.linux.icon`，并同步桌面 README；提交 `578464ca9`。
- 图标验证：重新构建后 `build/stable-linux-x64/NeuroBook/NeuroBook.desktop` 带 `Icon=appIcon`，`Resources/appIcon.png` 与品牌 PNG 的 sha256 都是 `27fd6340…`；在临时 HOME/XDG 下跑安装器，安装后的 `NeuroBook.desktop` 写成 `Icon=<安装目录>/app/Resources/appIcon.png`，文件同样匹配。
- 正式安装时发现安装器在未设置 `XDG_DESKTOP_DIR` 的终端里把快捷方式放到 `~/Desktop`，而本机 XDG 桌面是 `~/桌面`，用户看到的旧文件仍没有 `Icon=`；已手动给 `/home/liu/桌面/NeuroBook.desktop` 补上图标路径，并确认该文件 `metadata::trusted: true`。安装器按环境变量选桌面目录的行为记进桌面 README。

## 下一步

当前构建已正式安装，`~/桌面/NeuroBook.desktop` 已补图标；等开发者确认后启动安装版，实际走一遍“新建作品”表单的打开、输入、取消与长内容滚动。之后继续摸 Linux 桌面壳的托盘、`nbook://` 协议注册、快捷键、开机自启、更新器与安装包缺口，并把安装器桌面目录选择（`XDG_DESKTOP_DIR` 未设时落到 `~/Desktop`）列入 Linux 缺口，最终把 Linux 写进 `runtime.desktop-shell` 的目标与支持矩阵。
