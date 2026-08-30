# 检索与核实手册

一份文献综述的可信度来自核实，不来自文笔。这个文件就是找候选论文、并把每一条对照一手来源确认下来的操作手册。

## 1. 检索（扇出）

一批发出若干个 `WebSearch` 查询，换着角度问，这样一个查询的盲区能被另一个补上：

- 主题优先：`"<主题>" benchmark paper notable`
- 会议加年份：`ICLR 2025 <主题> accepted oral spotlight`
- 指名道姓：直接搜你已经怀疑存在的那些具体名字（比如 `SWE-bench WebArena ICLR venue`）
- 列表页：`ICLR 2025 orals`、`ICLR 2025 spotlights`、`papers.cool/venue/ICLR.2025`
- 需要大范围扫候选时，交给 `Explore` 或 `general-purpose` Agent，只留结构化的结论。

每个候选收集：标题 · 声称的 venue/年份/type · 机构或第一作者 · 一句话贡献 · 能找到的链接（OpenReview id、arXiv id、GitHub）。

## 2. 核实 venue 和年份（这一步防的是最严重的错误）

搜索摘要里写着「accepted at ICLR」只是*线索*。断言之前先确认。按优先级，下面这些才算核实：

1. **OpenReview 页面**：`openreview.net/forum?id=<ID>`。页面顶部会写明 venue（比如「ICLR 2025 Conference」）。这是最强的单一证据，同时还给了你规范链接。
2. **官方 virtual 页面**：`iclr.cc/virtual/<年份>/poster/<n>` 或 `.../oral/<n>` / `.../spotlight-posters`。既确认 venue *也*确认 presentation type。
3. **会议论文集**：`proceedings.iclr.cc/paper_files/paper/<年份>/...`（页面上会写「Published as a conference paper at ICLR <年份>」）。

常见的坑：一篇论文挂在 arXiv 上，同时中的是 CVPR/NeurIPS/ACL，而不是 ICLR。光有 arXiv 永远不能证明 venue。如果只有 arXiv 能证明它存在，那 venue 就是**未核实**，不能把它列在 ICLR 底下。

## 3. 核实 presentation type

只有列表页或 virtual 页面写了，才能标 Oral / Spotlight / Poster。`iclr.cc/virtual` 的 URL 路径本身就编码了这个信息（`/oral/`、`/spotlight-posters/`、`/poster/`）。确认不了就干脆不放 type 标签，不要猜。

## 4. 作者姓名

完整拼写只能从来源页面上取（OpenReview、arXiv 摘要页）。否则就写 `第一作者 et al.`（比如 `Jimenez et al.`）；如果连第一作者都不确定，那就用机构名。绝不要虚构中间名缩写或者共同作者列表。

## 5. 链接优先级（每张卡片上放什么）

1. **OpenReview** 页面 URL：首选，因为它本身就证明了 venue。
2. **arXiv** 摘要页 `arxiv.org/abs/<id>`：给读者看的预印本版本。要标明这是预印本。
3. **GitHub**：官方代码或数据仓库，前提是确实存在且你亲眼见过。

只放你在检索结果里真正看到过的链接。有些条目找不到 OpenReview id，那就链官方的会议检索页（`iclr.cc/virtual/<年份>/papers.html?search=<名字>`）或者 arXiv，绝不要编一个 `forum?id=` 的 URL。

## 6. 诚实声明页脚（必须有）

在文档页脚直说：
- venue 和 type 是对照 OpenReview / 官方页面核实过的。
- arXiv 编号是预印本，可能和正式发表版本有出入。
- 哪些条目**没能**完全核实，以及它们是怎么被标出来的。
- 筛选范围：哪些会议和年份在范围内，什么是被有意排除的。

拿不准的时候，宁可条目少一点但都核实过，也不要拉长清单去掺猜测。审稿人只要发现一条编造的引用，就会不信任整份文档。
