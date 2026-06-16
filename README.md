# learn-github-project

> 一个 agent skill：把任意 GitHub / 开源项目，变成**「课本式」的分步中文教学课程**。
> 先研究真实仓库 → 生成可逐条 review 的课程大纲 → 批准后逐课生成正文（每课含课末测验与速查表）。

属于 [`vercel-labs/skills`](https://github.com/vercel-labs/skills)（`npx skills`）生态，支持 Claude Code / Cursor / Codex / Gemini / OpenCode / Qwen 等多个 agent。

---

## 安装

```bash
# ① 预览仓库里的 skill（不安装）
npx skills add cxh1996/learn-github-project-skill --list

# ② 全局安装到 Claude Code
npx skills add cxh1996/learn-github-project-skill -g -a claude-code -y

# 或一行装到所有已安装的 agent
npx skills add cxh1996/learn-github-project-skill --all
```

> **无需 `npm publish`**——`npx skills add` 直接从 GitHub 拉取仓库，与 npm registry 无关。

安装后 skill 位于 `~/.claude/skills/learn-github-project/`（或对应 agent 的 skills 目录），在对话里说「用课本式教我 X 项目」即可触发。

卸载：`npx skills remove learn-github-project -g -y`

---

## 这个 skill 做什么

把一个开源项目转化成一整套**有结构、可 review、带测验**的中文课程：

1. **研究仓库**——读 README、文档、源码结构，把事实建立在真实资料上（不靠模型记忆）。
2. **生成课程大纲**——每课一句话定位，可逐条增删改、批准后才写正文。
3. **逐课生成正文**——每课单一紧密目标、带来源链接、一次小胜利、课末测验（use 模式考操作 / internals 模式考推理）+ 速查表。

两种模式：`use`（学会怎么用）/ `internals`（读懂内部实现）。

skill 本体（6 个文件）：`SKILL.md` + `assets/`（lesson / mission / outline 模板）+ `references/`（两种模式的执行指南）。

---

## Examples（范例，**不会被安装**）

仓库里的 [`examples/`](examples/) 是用这个 skill 跑出来的**完整范例**，正好覆盖两种模式：

| 范例 | 模式 | 对象 | 产物 |
|---|---|---|---|
| [`examples/learn-html-presentation/`](examples/learn-html-presentation/) | `use`（学会怎么用） | 15 个「内容 → HTML 呈现」开源项目（Mermaid / Reveal.js / Slidev / AntV Infographic / LIDA / html-video / Hyperframes / Open Design …） | 15 门课程 + 8 个可复用 HTML 模板（共 154 文件） |
| [`examples/learn-SmartPerfetto/`](examples/learn-SmartPerfetto/) | `internals`（读懂内部实现） | [`Gracker/SmartPerfetto`](https://github.com/Gracker/SmartPerfetto) —— AI 驱动的 Android Perfetto trace 分析工具 | 12 课 internals 课程（系统全景 / agent 编排设计 / 输出管线 / self-improve / code-aware）+ 8 张速查表（共 25 文件） |

> ⚠️ **这些 examples 仅供浏览，`npx skills add` 安装时不会带入。**
> `skills` CLI 只复制 `skills/` 下的 skill 文件夹；`examples/` 与 `skills/` 物理隔离，在源码层面不可能被复制。

---

## 仓库结构

```
learn-github-project-skill/
├── skills/
│   └── learn-github-project/        # ← 安装的就是这个（6 文件）
│       ├── SKILL.md
│       ├── assets/
│       └── references/
├── examples/                         # ← 浏览用，不安装
│   ├── learn-html-presentation/     # use 模式范例
│   └── learn-SmartPerfetto/         # internals 模式范例
├── README.md
├── LICENSE
└── package.json
```

---

## License

MIT
