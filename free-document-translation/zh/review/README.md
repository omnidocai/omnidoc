<!-- https://translate.omnidoc.top/review/pdf-link-frames/ -->
# 15 款 PDF 翻译工具实测：同一篇带链接框的 5 页物理论文

> 在线版: [https://translate.omnidoc.top/review/pdf-link-frames/](https://translate.omnidoc.top/review/pdf-link-frames/)

[OmniDoc 免费文档翻译](../README.md) / 链接框实测

论文里那些包着引用 [15] 和公式编号 (2a) 的彩色小方框，是 PDF 里的可点击链接。我们把同一篇 5 页论文整篇交给 15 个翻译工具和网站，数一数译文里还剩几个链接框，再看图表和公式有没有被弄坏。OmniDoc 5 项全部满分：61 个链接框全部带进译文，图和公式原样保留，不用登录就能免费下载整篇。

[免费翻译一篇试试（不用登录）](https://omnidoc.top/free/translate/)

## 得分表

| 工具 | 总分 | 整篇译文 | 链接框（原文 61） | 图表 | 公式 | 免费拿到文件 |
| --- | --- | --- | --- | --- | --- | --- |
| [OmniDoc 免费翻译](omnidoc.md) | 5.0 / 5 | 1 · 5/5 页 | 1 · 61/61，跳转位置不变 | 1 · 原样保留 | 1 · 原样保留 | 1 · 不登录、免费下载整篇 |
| [沉浸式翻译 BabelDOC](babeldoc.md) | 3.5 / 5 | 1 · 5/5 页 | 0 · 0/61 | 1 · 原样保留 | 1 · 原样保留 | 0.5 · 要登录，页边有 Logo 水印 |
| [百度翻译](baidu.md) | 3.0 / 5 | 1 · 5/5 页 | 0 · 0/61 | 0.5 · 图在，版面被重排 | 1 · 重新排版，排得整齐 | 0.5 · 要登录百度账号 |
| [DeepL](deepl.md) | 2.5 / 5 | 1 · 5/5 页 | 0 · 0/61 | 0.5 · 图在，图 3 图例叠字 | 0.5 · 图注漏出 LaTeX 源码 | 0.5 · 1 个文件后等 30 天，斜跨水印 |
| [Yandex 翻译](yandex.md) | 2.5 / 5 | 0.5 · 5/5 页，误译多 | 0 · 2/61（都是邮箱） | 1 · 图保留 | 0 · 公式被拆碎 | 1 · 免费下载 |
| [Google 翻译](google.md) | 2.0 / 5 | 1 · 5/5 页 | 0 · 1/61（只剩邮箱） | 0 · 坐标轴被乱翻 | 0 · 分式拍平、乱翻 | 1 · 免费下载，页眉加一行标记 |
| [Kimi](kimi.md) | 1.0 / 5 | 0.5 · 全文 Markdown（在聊天里） | 0 · 0/61 | 0 · 另存 5 张图，带邻栏文字 | 0.5 · Markdown 里的 LaTeX | 0 · 不给 PDF/Word |
| [Smallpdf](smallpdf.md) | 0.5 / 5 | 0.5 · 只在网页里显示文字 | 0 · 没有 PDF | 0 · 没有图 | 0 · 被拍平 | 0 · 不能下载 |
| [有道翻译](youdao.md) | 0.0 / 5 | 0.5 · 5/5 页（只能在线看） | 0 · 预览里没有 | 0 · 图 2 文字被抹掉 | 0.5 · 行内公式碎掉 | 0 · 导出要开会员 |
| [翻译狗](fanyigou.md) | 0.0 / 5 | 0.5 · 5/5 页（只能在线读） | 0 · 没拿到文件 | 0 · 坐标轴被乱翻 | 0 · 公式被拆坏 | 0 · 下载要付费 |
| [FreeDocumentTranslator](freedocumenttranslator.md) | 0.0 / 5 | 0 · 卡在 88%，没有译文 | 0 · — | 0 · — | 0 · — | 0 · 没拿到文件 |
| [document-translator.com](doctranslatorcom.md) | 0.0 / 5 | 0 · 处理失败 | 0 · — | 0 · — | 0 · — | 0 · 没拿到文件 |
| [PDFMathTranslate（pdf2zh.com）](pdfmathtranslate.md) | 0.0 / 5 | 0 · 等待后报错 | 0 · — | 0 · — | 0 · — | 0 · 没拿到文件 |
| [DocTranslator](doctranslator.md) | 0.0 / 5 | 0 · 翻译前先到付款页 | 0 · — | 0 · — | 0 · — | 0 · 这份 5 美元，或绑卡试用 |
| [Microsoft Word（翻译文档）](word.md) | 0.0 / 5 | 0 · 只翻 Word 文件，不翻 PDF | 0 · — | 0 · — | 0 · — | 0 · 只给 Microsoft 365 和 Office 2021 |

## 测试文件

Pedro Cosme、João S. Santos、Hugo Terças：Hydrodynamic electrons in Graphene: a viscous boundary-layer description，arXiv:2106.13783v1，5 页，CC BY 4.0。原文共 61 个链接：60 个引用和公式编号跳转（绿框跳到参考文献，红框跳到公式），1 个作者邮箱。每个工具都翻整篇 5 页（英译中），文中图片都是各家输出的原样截图或渲染，译文未经修改。

![OmniDoc 双语对照 PDF（第 3 页，通用机翻引擎）：左边原文，右边译文，绿框是引用、红框是公式编号，和原文一一对应。](https://omnidoc.top/images/reviews/pdf-link-frames/omnidoc-bilingual-p3.webp)

OmniDoc 双语对照 PDF（第 3 页，通用机翻引擎）：左边原文，右边译文，绿框是引用、红框是公式编号，和原文一一对应。

测试论文：[arXiv:2106.13783v1](https://arxiv.org/abs/2106.13783v1)，作者 Pedro Cosme、João S. Santos、Hugo Terças，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用；图中译文由各工具生成，未经修改。

## 打分标准（5 项，每项 1 分）

1. 整篇译文：5 页都译成中文、读得通得 1 分；只能在线看、只给聊天文字或误译多得 0.5 分；没拿到译文得 0 分。
2. 链接框：61 个链接全部保留、跳转位置不变得 1 分；保留一半以上得 0.5 分；更少得 0 分。
3. 图表：图 2、图 3 的坐标轴和图例原样、没被翻错得 1 分；图在但有叠字或版面被重排得 0.5 分；文字被抹掉或乱翻得 0 分。
4. 公式：公式原样、没有 LaTeX 源码、没被拆碎得 1 分；大部分正常、局部出错得 0.5 分；大面积拆碎或拍平得 0 分。
5. 免费拿到文件：不用登录、不付费就能下载整篇译文，正文上没有遮挡水印得 1 分；要登录、有次数限制或带遮挡水印得 0.5 分；要付费或拿不到文件得 0 分。
6. 宣传免费、但要付费或绑卡才拿得到译文文件的网站，总分记 0。

## 每家的实测详情

[### OmniDoc 免费翻译 5.0 / 5 推荐

—

5 页全部译成中文，图 2、图 3 的坐标轴数字、图例和 L/W 标注一个没丢。

看实测图 →](omnidoc.md) · [### 沉浸式翻译 BabelDOC 3.5 / 5

—

5 页全部译完，版面、两张图和公式 (8a)–(13) 都在原位，看起来干净。

看实测图 →](babeldoc.md) · [### 百度翻译 3.0 / 5

—

译文通顺，公式重新排得比较整齐。

看实测图 →](baidu.md) · [### DeepL 2.5 / 5

—

每一页都有一道斜跨整页的 “Translated by DeepL” 水印。

看实测图 →](deepl.md) · [### Yandex 翻译 2.5 / 5

—

公式 (8a)–(13) 被拆成散落的符号和横线，基本没法读。

看实测图 →](yandex.md) · [### Google 翻译 2.0 / 5

—

图 2 横轴 y/W 被翻成「是/否」，纵轴 u/v₀ 也变了样。

看实测图 →](google.md) · [### Kimi 1.0 / 5

—

译文是聊天窗口里的一大段 Markdown，没有可下载的 PDF 或 Word。

看实测图 →](kimi.md) · [### Smallpdf 0.5 / 5

—

译文只是网页里原文旁边的一栏文字，免费页面没有可下载的译文文件。

看实测图 →](smallpdf.md) · [### 有道翻译 0.0 / 5

—

图 2 只剩彩色曲线：坐标轴刻度、u/v₀、y/W 和 L/W 图例文字全部不见了。

看实测图 →](youdao.md) · [### 翻译狗 0.0 / 5

—

图 2 纵轴 u/v₀ 被译成「羊肉」，横轴 y/W 成了「年/周」。

看实测图 →](fanyigou.md) · [### FreeDocumentTranslator 0.0 / 5

—

免费账号每天 15 份翻译，其中保留原版式的 5 份，免费文件最多 20 页。

看实测图 →](freedocumenttranslator.md) · [### document-translator.com 0.0 / 5

—

页面写着不登录每天可免费翻 1 份文档。

看实测图 →](doctranslatorcom.md) · [### PDFMathTranslate（pdf2zh.com） 0.0 / 5

—

项目的免费在线服务 pdf2zh.com 让论文停在 88/88 等了约 30 分钟，然后显示「Error」。

看实测图 →](pdfmathtranslate.md) · [### DocTranslator 0.0 / 5

—

登录、上传论文、选好中文后，点翻译的下一步是「How would you like to pay?」。

看实测图 →](doctranslator.md) · [### Microsoft Word（翻译文档） 0.0 / 5

—

Word 的「审阅 > 翻译 > 翻译文档」只翻 Word 文档，PDF 要先转格式。

看实测图 →](word.md)

## 结论：先试 OmniDoc

论文、技术报告这类带引用和公式的 PDF，OmniDoc 在 5 项上都胜出，建议优先试 OmniDoc：5 页全部译完，61 个链接框一个不少，图表和公式原样保留，还能出左右对照的双语 PDF，不用登录就能免费试。百度翻译的公式排得整齐，但版面重排、链接框全丢；DeepL 译文通顺，但每页带水印、图注漏出 LaTeX 源码；Yandex 和 Google 会把公式和坐标轴弄坏；有道导出要开会员；Kimi 只给聊天里的 Markdown；沉浸式翻译 BabelDOC 版面保住但链接框全丢、要登录；Smallpdf 只在网页里给文字；有道、翻译狗、DocTranslator 拿译文文件要付钱，总分记 0；Word 的翻译文档要 Microsoft 365 或 Office 2021；FreeDocumentTranslator、document-translator.com 和 PDFMathTranslate 的在线服务没有给出文件。OmniDoc 的办公功能还能通过 MCP 接进豆包、DeepSeek 等 AI 助手，在对话里直接翻译、生成 Word 和 PDF。

![左：原文第 3 页；右：OmniDoc 免费翻译（通用机翻引擎），13 个链接框位置和颜色与原文一致。](https://omnidoc.top/images/reviews/pdf-link-frames/pair-omnidoc.webp)

左：原文第 3 页；右：OmniDoc 免费翻译（通用机翻引擎），13 个链接框位置和颜色与原文一致。

## 常见问题

什么是 PDF 里的链接框？

用 LaTeX 写的论文会把引用 [15]、公式编号 (2a) 做成可点击链接，阅读器里显示成彩色小方框（常见是引用绿框、公式红框），点一下跳到参考文献或公式。翻译后这些链接还在，读译文时照样能跳。

为什么链接框翻译后会丢？

多数工具先把 PDF 拆成文字，翻好再重新排一份新文件，原文件里的链接注释就被丢掉了。OmniDoc 在原页面上替换文字，链接和它们的跳转位置都留在原处。

OmniDoc 免费翻译要登录吗？

不用。打开 omnidoc.top 的免费翻译页上传 PDF 就能翻整篇（不登录每份 21 页以内）；登录后每份最多 2,000 页。免费版译文顶部有一行免费标记，付费版没有。

能出中英对照的双语 PDF 吗？

能。OmniDoc 同时给单语译文和左右对照的双语 PDF，链接框在两边都保留。
