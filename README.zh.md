# literature-review

[English](README.md) · **中文说明**

一个 [Claude Code](https://claude.com/claude-code) **skill**，把一个研究主题变成一份严谨的、文档风格的 HTML 文献综述。

仓库里有两个功能完全一致的版本：`en/`（英文触发词，英文骨架标签）和 `zh/`（中文触发词，中文骨架标签，针对中文排版调过字号行高）。按你自己写字的习惯装一个就行，装哪个都能按你提问的语言输出综述。

### ▶ [**在线示例报告**](https://raw.githack.com/gaojie058/literature-review-skill/main/examples/iclr_benchmarks.html) &nbsp;·&nbsp; ICLR 2024 到 2026 的 benchmark 论文调研

[![生成的 ICLR benchmark 调研报告滚动预览](docs/preview.gif)](https://raw.githack.com/gaojie058/literature-review-skill/main/examples/iclr_benchmarks.html)

<sub>↑ 点预览图打开完整的交互报告（[`examples/iclr_benchmarks.html`](examples/iclr_benchmarks.html)）。它展示了完整版式：标题区、吸顶目录、速览三线表、「领域趋势」小节（纯 CSS 条形图 + 按年份/按类型的统计带 + 趋势总结）、每篇论文一张卡片并带一个可用的「我的笔记」输入框（自动存进 `localStorage`，可导出成 Markdown），以及来源与说明页脚。</sub>

---

给一个主题（或者一个会议加最近几年），这个 skill 会扇出式地发起网络检索，**逐篇对照一手来源核实论文的发表会议和年份**（OpenReview 或会议官网），然后渲染成一个干净的单页 HTML 文档：吸顶目录、速览表格、可选的统计条形图加趋势总结，以及每篇一张卡片，带 venue 和 Oral/Spotlight/Poster 标签，附 OpenReview / arXiv / GitHub 链接。

这个 skill 存在的全部意义是**可追溯**：每一条都核实过，任何拿不准的地方都明确标出来而不是猜，页脚带一条诚实声明。

## 产出什么

- **文档风格的自包含 HTML**：内联 CSS，无外部依赖，适合打印，响应式。
- **Nature 风格设计**：标题和 UI 用 Helvetica 无衬线，正文用 Georgia 衬线（中文回落到苹方 / 宋体）；黑白配单一蓝色强调色；三线表。
- **核实过的条目**：venue 和 presentation type 对照 OpenReview 或 `iclr.cc` / `neurips.cc` 核实，并抓取一手链接。
- **可选的统计小节**：一个按方向统计数量的纯 CSS 条形图加一条统计带，再加 3 到 4 条关于领域走向的总结。
- **可选的逐卡片笔记框**：每篇论文旁边一个「我的笔记」面板，自动存进 `localStorage`（刷新不丢），可以把所有笔记一次导出成 Markdown，方便边读边记。

## 安装

克隆仓库，然后把你要的那个版本拷进 Claude Code 的 skills 目录：

```bash
git clone https://github.com/gaojie058/literature-review-skill.git
cd literature-review-skill

# 中文版
cp -r zh ~/.claude/skills/literature-review-zh

# 英文版，可以和中文版同时装
cp -r en ~/.claude/skills/literature-review
```

两个版本的 `name` 字段不同（`literature-review-zh` 和 `literature-review`），所以同时装没有冲突，Claude 会按触发词命中哪个就用哪个。

装好之后在 Claude Code 里直接提要求就行，比如：

> 帮我找最近两届 NeurIPS 的 agent benchmark 论文，整理成一个 HTML 文档。

> 把近两年主要的 RAG benchmark 做成一份综述文档。

Claude 会自动加载这个 skill（触发词包括*综述*、*文献综述*、*文献调研*、*论文调研*、*相关工作梳理*、*帮我找…论文并整理成文档*、*把这些论文做成网页*、*整理某个会议近几年的论文* 等等）。也可以用它来改造或扩充一份已有的综述。

## 仓库结构

```
en/                             # 英文版 skill
  SKILL.md                      # skill 定义：触发词、工作流程、严谨性原则
  references/
    template.html               # HTML 设计骨架（样式变量 + 组件）
    search-and-verify.md        # 检索查询套路 + venue/年份核实做法
zh/                             # 中文版，结构相同，中文标签 + 中文排版调整
  SKILL.md
  references/
    template.html
    search-and-verify.md
examples/
  iclr_benchmarks.html          # 一份完成的示例综述
docs/
  preview.gif                   # README 里用的滚动预览图
```

两个版本靠手工保持同步：改模板、改核实手册、改工作流程时，`en/` 和 `zh/` 都要改。

## 工作流程

1. **界定范围**：主题、会议和年份、分组方式（按年份还是按主题）、规模、语言。
2. **检索**：并行发起网络检索，收集候选，记下声称的 venue/年份/type 和链接。
3. **核实**：对照 OpenReview / 官方页面确认 venue 和年份，抓稳定的一手链接，核实不了的明确标出来。
4. **编排**：往模板里填内容，标题区 → 目录 → 速览表格 → 领域趋势 → 按年份或主题的卡片 → 诚实声明页脚。
5. **交付**：保存并打开 HTML，说明哪些核实过哪些没有、筛选范围是什么、以及 arXiv 编号是预印本。

完整说明见 [`zh/SKILL.md`](zh/SKILL.md)，核实手册见 [`zh/references/search-and-verify.md`](zh/references/search-and-verify.md)。

## License

MIT，见 [`LICENSE`](LICENSE)。

---

*Built with Claude Code.*
