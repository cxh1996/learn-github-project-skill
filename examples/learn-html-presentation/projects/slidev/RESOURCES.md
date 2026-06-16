# Resources · Slidev 官方资料沉淀

> 来源：`research.officialLinks`。每条标注「覆盖什么 / 何时查」。

## 官方资料清单

| # | 资料 | 覆盖什么 | 何时查 |
|---|------|---------|--------|
| 1 | [GitHub: slidevjs/slidev](https://github.com/slidevjs/slidev) | 源码、issue、release notes、版本兼容性提示 | 报 bug、查 changelog、确认版本特性时 |
| 2 | [sli.dev 官网](https://sli.dev) | 入口、文档导航、特性总览 | 第一次接触、找文档入口 |
| 3 | [指南：Syntax（语法）](https://sli.dev/guide/syntax) | `---` 分页、frontmatter、layout、`::right::` 插槽、演讲注释写法 | 写 slides.md 时的主参考 |
| 4 | [内置：CLI](https://sli.dev/builtin/cli) | `slidev` / `slidev build` / `slidev export` / `slidev format` 全部子命令与参数 | 查 CLI 参数、构建/导出选项 |
| 5 | [指南：Exporting（导出）](https://sli.dev/guide/exporting) | PDF/PPTX/PNG/MD 导出、playwright-chromium 安装、`--with-clicks`/`--timeout` | 导出时查 |
| 6 | [指南：Hosting（部署）](https://sli.dev/guide/hosting) | SPA fallback、`deploy.yml`/`netlify.toml`/`vercel.json` 原文 | 部署到 GitHub Pages/Netlify/Vercel 时 |
| 7 | [主题画廊](https://sli.dev/resources/theme-gallery) | 官方/社区主题预览与安装 | 选主题时 |
| 8 | [sli.dev/new（StackBlitz）](https://sli.dev/new) | 浏览器里秒开一个 Slidev 项目，无需本地装 | 不想本地装、快速试水时 |
| 9 | [cn.sli.dev（中文文档）](https://cn.sli.dev) | 上述文档的中文版 | 偏好中文阅读时 |

## 调研要点沉淀（research 浓缩）

### 是什么
一份 `slides.md` 作为入口，每个 `---` 分一页；首块 frontmatter 叫 **headmatter**，配整套 deck（theme/transition/title）。底层 Vite + Vue 3，Markdown 经 `unplugin-vue-markdown` + Shiki 编译成 Vue 组件，运行时是 SPA（`@slidev/client`）。

### 三条产物路径
1. **Dev/预览**：`slidev [entry]` 起服务，默认 `http://localhost:3030`，可内联写 HTML/Vue/`<style>`/UnoCSS。
2. **构建**：`slidev build` 产静态 SPA 到 `dist/`（多文件，不是单 HTML）；部署要 SPA fallback。
3. **导出**：`slidev export` 用 Playwright 截图，出 PDF/PNG/PPTX/MD。

### 关键陷阱（gotchas）
- `npx slidev` 通常不可用——包名是 `@slidev/cli`；正确姿势 `npm init slidev`（create-slidev）。
- Node **>= 20.12.0** 硬要求。
- 导出必须先装 `playwright-chromium`（peer，optional），否则报缺依赖。
- PPTX 导出是「每页截图」，文字不可选。
- 演讲注释必须放在每页**结尾**的 `<!-- -->`，放中间不算。
- 公开分享 build 时记得 `--without-notes`，否则 notes 会被打包进去。
- v-click 相对/绝对：`'+1'`（带引号+号）才相对，`1`/`'1'` 都绝对。
- v0.48.0 重写了 click 系统，旧 v-click 行为可能变。

### 可复用模式（抽模板的料）
封面（cover + 渐变 h1）、两栏（two-cols + `::right::`）、图文（image-right/iframe）、代码讲解（`{all|N}` + `<arrow v-click>`）、逐步揭晓（`<v-clicks>`）、目录（`<Toc>`）、封底（center + `<PoweredBySlidev/>`）。这些全是 frontmatter 字段，适合做占位符。
