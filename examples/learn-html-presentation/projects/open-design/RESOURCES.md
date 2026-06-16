# Open Design · 官方资料清单

> 每条标注「覆盖什么 / 何时查」。命令/代码取自本地调研 JSON。

## 1. GitHub 仓库主页
- 链接:https://github.com/nexu-io/open-design
- 覆盖什么:项目定位、README、安装方式概览、Apache-2.0 协议、随附的 100+ skills / 150 个 DESIGN.md / 261 个插件清单、issue 与 release 节奏。
- 何时查:**第一站**。想知道 OD 是什么、值不值得装、有没有某个 skill/插件时先来这里。

## 2. 官网 open-design.ai
- 链接:https://open-design.ai/
- 覆盖什么:产品介绍、桌面应用下载入口(macos/Windows)、`curl -fsSL https://open-design.ai/install.sh | sh -s <agent>` 一行装进 agent 的脚本。
- 何时查:决定「装桌面应用 还是 装进 agent」时;下载最新桌面安装包时。

## 3. GitHub Releases
- 链接:https://github.com/nexu-io/open-design/releases
- 覆盖什么:桌面应用各版本 macOS/Windows 安装包、changelog、依赖要求(Node ~24、pnpm 10.33.x)、Windows 故障排查指针。
- 何时查:装桌面应用、升级、遇到「跑不起来」想确认最低环境要求时。

## 4. HyperFrames × Open Design 指南
- 链接:https://hyperframes.heygen.com/guides/open-design
- 覆盖什么:OD 把 HTML artifact 渲染成 MP4 的 video 产出模式,与 Hyperframes 渲染引擎的衔接。
- 何时查:想用 OD 的 video / hyperframes 产出模式、或想理解 OD 与 html-video 生态关系时。

## 5. 本地文件(MCP/CLI 可读)
- 触达命令:`od search-files` / `od get-file` / `od get-artifact` / `od skill list`
- 覆盖什么:随附的 SKILL.md 技能、DESIGN.md 品牌契约(如 `design-systems/linear-app/DESIGN.md`)、已产出的 artifact、插件清单。
- 何时查:**学会用之后的高频入口**。想看某个 design system 长什么样、想程序化抽取某段 HTML 时,比翻网页快得多。
