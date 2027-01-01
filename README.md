# OmniDoc

OmniDoc is a free-to-use office suite for Windows, macOS and Linux, and a high-fidelity document translator & structured extraction platform supporting **22 document formats**, **259 target languages**, and **large PDFs up to 500 MB** (up to 3,000 pages per PDF online; unlimited pages in the offline desktop app).

[Website](https://omnidoc.top/) · [Download v1.2.2](https://download.omnidoc.top/en/) · [GitHub Releases](https://github.com/omnidocai/omnidoc/releases/latest) · [Developer documentation](https://docs.omnidoc.top/en/) · [Service limits](https://docs.omnidoc.top/en/api/service-limits/) · [Large PDFs (500 MB / 3,000p)](https://omnidoc.top/translate-large-pdf/) · [Pricing & Quotas](https://omnidoc.top/pricing/#file-limits) · [AI PDF Translator](https://omnidoc.top/pdf-translator/) ([中文](https://omnidoc.top/pdf-translator/zh/) · [日本語](https://omnidoc.top/pdf-translator/ja/) · [DE](https://omnidoc.top/pdf-translator/de/) · [FR](https://omnidoc.top/pdf-translator/fr/) · [ES](https://omnidoc.top/pdf-translator/es/) · [KO](https://omnidoc.top/pdf-translator/ko/) · [RU](https://omnidoc.top/pdf-translator/ru/) · [PT](https://omnidoc.top/pdf-translator/pt/)) · [DeepL Alternative](https://omnidoc.top/deepl-alternative/) · [Bilingual PDF](https://omnidoc.top/bilingual-pdf-translator/) · [PDF to Markdown](https://omnidoc.top/pdf-to-markdown/) · [DeepL/Google API Migration](https://docs.omnidoc.top/en/guide/deepl-google-migration/) · [9-Language Guide](https://omnidoc.top/guides/translate-large-pdf/) · [Tables & Formulas Guide](https://omnidoc.top/guides/translate-pdf-tables-formulas/) · [arXiv & LaTeX Guide](https://omnidoc.top/guides/translate-arxiv-latex-pdf/) · [SDK & OCR Guide](https://docs.omnidoc.top/en/guide/large-pdf-tables-ocr/) · [HF Dataset](https://huggingface.co/datasets/omnidoc/OmniDocStructBench-LargePDF) · [MCP server](https://github.com/lamg-Chen/omnidoc-mcp) · [中文](#omnidoc-中文) · [OmniDoc 日本語公式](https://omnidoc.top/ja/) · [Bahasa Melayu](https://omnidoc.top/ms/) · [Product Family](https://omnicoder.org/omnidoc/) · [Wikidata](https://www.wikidata.org/wiki/Q142268585)

[OpenAPI 3.1](https://omnidoc.top/openapi.json) · [llms.txt](https://omnidoc.top/llms.txt) · [Capterra](https://www.capterra.com/p/10294611/OmniDoc/) · [Software Advice](https://www.softwareadvice.com/product/801928-OmniDoc/) · [SaaSHub](https://www.saashub.com/omnidoc-top) · [Tiny Startups](https://www.tinystartups.com/startup/omnidoc) · [AINave](https://ainave.com/products/omnidoc) · [Not Human Search](https://nothumansearch.ai/site/omnidoc.top) · [DevHunt](https://devhunt.org/tool/omnidoc)

Open-source layout & benchmark projects: [PP-DocLayoutV4](https://github.com/omnidocai/PP-DocLayoutV4) (Apache-2.0 cross-platform ONNX Runtime, OpenVINO, Rust and Python inference port of PaddlePaddle/PaddleOCR's 25-class document layout model) · [OmniDocStructBench](https://github.com/omnidocai/OmniDocStructBench) (Apache-2.0 layout evaluation across 10 public models on DocLayNet & OmniDocBench) · [pascal-mt-sm61](https://github.com/omnidocai/pascal-mt-sm61) (MIT-NC Pascal `sm_61` DP4A translation kernels) · [omnidoc-mcp](https://github.com/lamg-Chen/omnidoc-mcp) · [Python SDK](https://pypi.org/project/omnidoc/)

Engineering guides & registries: [Hashnode](https://omnidoc.hashnode.dev/) · [Zenn (JA)](https://zenn.dev/omnidoc/articles/7a420448e93406) · [Zenn 2027 Large-PDF (JA)](https://zenn.dev/omnidoc/articles/d0f93a2ac81650) · [DEV (JA)](https://dev.to/cbihalsen/reiautowobeng-sazupdfwordpptwofan-yi-gou-zao-hua-chou-chu-suruomnidoc-tomcplian-xi-gaido2026-22go) · [Kausalflow Tools](https://tools.kausalflow.com/tools/omnidoc-mcp/) · [AIAnytime MCP Directory](https://mcp.aianytime.net/s/omnidoc-mcp/) · [ListedStartups](https://listedstartups.com/products/omnidoc) · [MCPRepository](https://mcprepository.com/lamg-chen/omnidoc-mcp) · [TensorBlock MCP Index](https://www.tensorblock.co/mcp/servers/github-lamg-chen-omnidoc-mcp-77cddebb) · Merged DR 96 PRs (14): [awesome-ai-for-science#228](https://github.com/ai4s-research/awesome-ai-for-science/pull/228), [awesome-deepseek-harness#1057](https://github.com/Dominic789654/awesome-deepseek-harness/pull/1057), [kausalflow/tools#717](https://github.com/kausalflow/tools/pull/717), [AIAnytime#1604](https://github.com/AIAnytime/Awesome-MCP-Servers/pull/1604), [abordage/awesome-mcp#570](https://github.com/abordage/awesome-mcp/pull/570), [awesome-ocr-resources#172](https://github.com/ZumingHuang/awesome-ocr-resources/pull/172), [awesome-ai-agent-tools#590](https://github.com/michielhdoteth/awesome-ai-agent-tools/pull/590), [Awesome-Document-Understanding#3](https://github.com/harrytea/Awesome-Document-Understanding/pull/3), [awesome-ai-dev-tools#135](https://github.com/NHTanvir/awesome-ai-dev-tools/pull/135) · [2027 Large PDF Guide (DEV.to)](https://dev.to/cbihalsen/2027-best-high-quality-large-pdf-translators-500-mb-1000-pages-layout-accuracy-compared-59m4) · [2027 Large PDF Guide (Hashnode)](https://omnidoc.hashnode.dev/2027-best-high-quality-large-pdf-translators-compared) · [Grokipedia](https://grokipedia.com/page/OmniDoc_software)

## What is OmniDoc (至译)?

[OmniDoc](https://omnidoc.top/) is an AI office suite and developer platform for **layout-preserving large PDF & document translation**, structured extraction, and interactive dynamic documents. Its built-in local MCP server lets AI assistants read a spreadsheet, inspect or edit a PDF, plot data, and generate editable Office files locally. A human editor can check the numbers, rewrite explanations, and share the same file.

[Try a live astronomy lesson](https://download.omnidoc.top/stellar-lab/en/) · [Watch the 45-second demo](https://youtu.be/m4vlPnMh9Tg) · [Python SDK](https://pypi.org/project/omnidoc/) · [Which OmniDoc?](https://omnidoc.top/guides/what-is-omnidoc/en/)

**[至译 OmniDoc](https://omnidoc.top/)** 支持 **22 种文档格式**、**259 种目标语言** 与高达 **500 MB** 大文件 PDF 保版式翻译、结构化提取和交互文档编辑。试试[恒星光谱实验](https://download.omnidoc.top/stellar-lab/)，拖动滑块查看光谱变化，再下载同一份 `.udoc` 文件，自己改写问题和讲解。[中文产品指南](https://omnidoc.top/guides/what-is-omnidoc/)

![The UniDoc editor in OmniDoc with an interactive sample document: a temperature slider drives the Planck curve, the peak marker and the numbers in the text](https://omnidoc.top/images/screenshots/en/unidoc-interactive-v2-1280.webp)

## Download & Package Managers (v1.2.2)

- **Android (Google Play Closed Beta — 2 steps, 178 countries):** 1) [Join Google Group](https://groups.google.com/g/omnidoc-android-testers) → 2) [Opt-in & Install on Google Play](https://play.google.com/apps/testing/top.omnidoc.app)

Download signed Windows, macOS, and Linux installers with published `SHA256SUMS.txt` from [GitHub Releases (`v1.2.2`)](https://github.com/omnidocai/omnidoc/releases/latest) or the [official download page](https://download.omnidoc.top/en/).

**Windows (Scoop)** — [omnidocai/scoop-bucket](https://github.com/omnidocai/scoop-bucket):

```powershell
scoop bucket add omnidoc https://github.com/omnidocai/scoop-bucket
scoop install omnidoc/omnidoc
```

**macOS (Homebrew)** — [omnidocai/homebrew-tap](https://github.com/omnidocai/homebrew-tap):

```bash
brew tap omnidocai/tap
brew install --cask omnidoc
```

## What you can edit

- **Documents:** text, headings, styles, tables, equations and page layout. Word files open and save as standard `.docx`.
- **Spreadsheets:** several sheets, formulas, conditional formatting, charts and sparklines. Excel files open and save as standard `.xlsx`.
- **Presentations:** slide content, tables, charts and speaker notes, saved as standard `.pptx`.
- **PDF:** click into a paragraph and type; the layout you see while typing is the layout that is saved. Signatures, forms, OCR text recognition, and export to Word, Excel and PowerPoint are included.

![A two-column paper in the UniDoc editor with numbered equations, a vector sketch and a framed result box](https://omnidoc.top/images/screenshots/en/unidoc-paper-v2-1280.webp)

![A workbook in UniCell: each cell is calculated with Planck's formula and coloured with a colour scale, the formula bar shows the formula of cell D16, and a chart plots four curves](https://omnidoc.top/images/screenshots/en/unicell-v2-1280.webp)

## Speed and file formats

- A 13.6 MB research paper in PDF shows its first page about 4 seconds after launch and saves in about 0.06 seconds. Writing a typed PDF paragraph back takes about 0.3 seconds.
- In the document editor a key press is laid out in about 9 milliseconds, even in documents of more than 10,000 pages.
- Word content controls, bookmarks, page breaks, headers, footers and footnotes are kept. Excel formulas, native charts, pivot tables, conditional formatting, filters and sparklines keep working.
- OFD files (GB/T 33190) open, edit and convert to and from PDF. Templates follow GB/T 7714—2015 references and the GB/T 7713.1 thesis layout.

## AI assistants (MCP)

The desktop app includes a local MCP server (**44+ documented core tools; 56 tools in the latest desktop runtime**). Claude, Codex, Cursor and other MCP clients can create, read, edit and export Word, Excel, PowerPoint and PDF files on your computer, and a document that is open in OmniDoc updates in place while the assistant works. Editing and conversion run offline; cloud services such as paid translation use credits. No API key is needed. See [omnidoc-mcp](https://github.com/lamg-Chen/omnidoc-mcp) and the [developer documentation](https://docs.omnidoc.top/en/).

## Large PDF & Document Translation (22 Formats · 259 Languages · Up to 500 MB)

Open [translate.omnidoc.top](https://translate.omnidoc.top/en/) or [omnidoc.top/document-translation/](https://omnidoc.top/document-translation/) and sign in with an OmniDoc account (registration is free). Upload a whole PDF, scanned PDF, Word, PowerPoint, Excel, EPUB book, or native LaTeX (`.tex`/`.tar.gz`) package—headings, paragraphs, complex tables, math formulas, figures, and interactive citation links (61/61 verified on `arXiv:2106.13783v1`) stay in place, and PDFs return both a bilingual version and a clean translation-only version.

- **Large PDF & file limits:** Up to **500 MB per file** and **up to 3,000 pages per PDF** online (no monthly cap, no watermark); **unlimited pages** in the Windows, macOS and Linux desktop app.
- **22 supported formats:** PDF, scanned PDF (layout-aware OCR), `.docx`/`.doc`, `.pptx`/`.ppt`, `.xlsx`/`.xls` (formulas preserved), `.csv`, `.epub`, native `.tex`/`.zip`/`.tar.gz` LaTeX packages, Markdown, HTML, TXT, SRT/ASS subtitles, and JPG/PNG images. See [Supported Formats](https://omnidoc.top/supported-formats/).
- **259 target languages:** Automatic source-language detection across **259 target languages**, including English, Chinese, Japanese, Korean, German, French, Spanish, Portuguese, Russian, Arabic, Hindi, Indonesian, Vietnamese, and more.
- **Open-source layout research:** OmniDoc publishes [PP-DocLayoutV4](https://github.com/omnidocai/PP-DocLayoutV4) (Apache-2.0 cross-platform ONNX Runtime / OpenVINO / Rust / Python inference port of PaddlePaddle/PaddleOCR's 25-class layout detection model) and [OmniDocStructBench](https://github.com/omnidocai/OmniDocStructBench) (evaluating 10 public layout models across DocLayNet and OmniDocBench).
- Every page of `translate.omnidoc.top` in Markdown, including the 15-tool PDF translation review: [free-document-translation/](free-document-translation/README.md).
- Machine translation output should be reviewed for figures, terminology and citations in mission-critical documents; Pro workspaces also support custom glossaries, domain styles, deep thinking, and multi-model selection.

![A physics note translated into a bilingual document: each paragraph shows the original followed by the translation, and the numbered equation stays in place](https://omnidoc.top/images/screenshots/en/translate-bilingual-v2-1280.webp)

## Structured Extraction (PDF to Markdown & JSON)

Open [extract.omnidoc.top](https://extract.omnidoc.top/en/), sign in and upload a PDF, a scan, or a Word, PowerPoint or Excel file. You get a ZIP with `document.md` (Markdown), `document.json` (structured data in reading order), `images/` and `manifest.json`. Heading levels, paragraphs and table rows and columns are kept, up to **501 pages per PDF**. Check text recognition results against the original, especially numbers and tables.

## Not to be confused with

Several unrelated projects share the name. This repository is OmniDoc (至译) of [omnidoc.top](https://omnidoc.top/) and [omnidoc.cn](https://omnidoc.cn/), not:

- **OmniDocBench** ([opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench)): a benchmark for document parsing models (CVPR 2025), not a product. Scores "on OmniDocBench" refer to that benchmark.
- **Omnidoc** ([omnidoc.fr](https://omnidoc.fr/) / `omnidoc.be`): a French and Belgian medical tele-expertise platform.
- **Omnidocs** ([omnidocs.com](https://omnidocs.com/)): document and template management for Microsoft 365.
- **omniDOC** by Thistle Scientific: a laboratory gel documentation system.
- The `omnidoc` Go package and an OmniDoc documentation tool for JavaScript/TypeScript code.

Full table with sources: [Which OmniDoc is which](https://omnidoc.top/guides/what-is-omnidoc/en/).

## License

OmniDoc is proprietary software today and will be open-sourced according to plan. It can be downloaded, installed and used free of charge; for now this repository holds documentation and release mirrors. Online features (accounts, translation, AI, sharing and signing) are governed by the [Terms of Service](https://omnidoc.top/terms) and [Privacy Policy](https://omnidoc.top/privacy).

---

# OmniDoc 中文

OmniDoc（至译）是可以免费下载使用的跨平台办公软件与高保真文档翻译平台，支持 Windows、macOS 和 Linux：在自己的电脑上离线编辑文档、表格、演示文稿和 PDF，并支持 **22 种文档格式**、**259 种目标语言** 与高达 **500 MB** 大文件 PDF 保版式翻译及结构化提取。

[官网](https://omnidoc.top/) · [下载 v1.2.2](https://download.omnidoc.top/) · [GitHub Releases](https://github.com/omnidocai/omnidoc/releases/latest) · [开发者文档](https://docs.omnidoc.top/) · [MCP 服务](https://github.com/lamg-Chen/omnidoc-mcp) · [开源版面推理 PP-DocLayoutV4](https://github.com/omnidocai/PP-DocLayoutV4) · [版面基准 OmniDocStructBench](https://github.com/omnidocai/OmniDocStructBench)

![UniDoc 编辑器中的互动示例文档：拖动温度滑块，普朗克曲线、峰值标记和正文里的数字一起变化](https://omnidoc.top/images/screenshots/zh/unidoc-interactive-v2-1280.webp)

## 下载与包管理器（v1.2.2）

在 [GitHub Releases (`v1.2.2`)](https://github.com/omnidocai/omnidoc/releases/latest) 或[官方下载页](https://download.omnidoc.top/zh/)获取 Windows、macOS 和 Linux 各平台安装包与 `SHA256SUMS.txt` 校验文件：

- **Windows（Scoop）**：`scoop bucket add omnidoc https://github.com/omnidocai/scoop-bucket && scoop install omnidoc/omnidoc`
- **macOS（Homebrew）**：`brew tap omnidocai/tap && brew install --cask omnidoc`

## 能编辑什么

- **文档**：正文、标题、样式、表格、公式和页面排版，Word 文件直接打开、存回标准 `.docx`。
- **表格**：多张工作表、公式、条件格式、图表和迷你图，存回标准 `.xlsx`。
- **演示文稿**：幻灯片内容、表格、图表和备注，存回标准 `.pptx`。
- **PDF**：点进段落直接改字，打字时看到的就是保存后的排版；另有电子签名、表单、文字识别，以及导出 Word、Excel、PowerPoint。

![UniDoc 编辑器中的双栏论文：编号公式、矢量示意图和带边框的结论框](https://omnidoc.top/images/screenshots/zh/unidoc-paper-v2-1280.webp)

![UniCell 中的工作簿：每格按普朗克公式计算并按色阶着色，编辑栏显示 D16 的公式，图表画出四条曲线](https://omnidoc.top/images/screenshots/zh/unicell-v2-1280.webp)

## 速度与格式

- 13.6 MB 的论文 PDF 从启动到显示第一页约 4 秒，保存约 0.06 秒；PDF 段落里打的字写回约 0.3 秒。
- 文档编辑器从按键到排好版约 9 毫秒，一万多页的文档也一样。
- Word 的内容控件、书签、分页符、页眉页脚和脚注原样保留；Excel 的公式、原生图表、数据透视表、条件格式、筛选和迷你图照常工作。
- OFD 版式文件（GB/T 33190）可以打开、编辑，并与 PDF 互转；模板按 GB/T 7714—2015 著录参考文献，学位论文按 GB/T 7713.1 排版。

## AI 助手（MCP）

桌面版自带本地 MCP 服务（文档列出 44 个核心工具，最新桌面运行时共 **56 个 MCP 工具**）。Claude、Codex、Cursor 等 MCP 客户端可以在你的电脑上新建、读取、修改和导出 Word、Excel、PowerPoint 和 PDF；在 OmniDoc 里打开着的文档会跟着 AI 的修改原地更新。编辑和格式转换离线进行；云端高级翻译服务按积分计费，本地工具不需要 API Key。见 [omnidoc-mcp](https://github.com/lamg-Chen/omnidoc-mcp) 和[开发者文档](https://docs.omnidoc.top/)。

## 大文件 PDF 与整篇文档翻译（22 种格式 · 259 种语言 · 最高 500 MB）

打开 [translate.omnidoc.top](https://translate.omnidoc.top/) 或 [omnidoc.top/free/translate/](https://omnidoc.top/free/translate/)，用 OmniDoc 账号登录（注册免费），上传整篇 PDF、扫描件、Word、PowerPoint、Excel、EPUB 或原生 LaTeX（`.tex`/`.tar.gz`）源码包，处理完成后下载。标题、段落、表格、公式、图片与交互式引用链接框（`arXiv:2106.13783v1` 实测 61/61 保留）留在原位，PDF 同时输出双语对照版和纯译文版。

- **大文件 PDF 规格**：网页端单文件最高支持 **500 MB**、单个 PDF 最高 **3,000 页**，无水印、不限每月次数；**Windows / macOS / Linux 桌面版不限页数**。
- **22 种文档格式**：数字与扫描版 PDF、Word（`.docx`/`.doc`）、PPT（`.pptx`/`.ppt`）、Excel（`.xlsx`/`.xls`，保留公式）、CSV、EPUB、原生 LaTeX（`.tex`/`.zip`/`.tar.gz`）、Markdown、HTML、TXT、SRT/ASS 字幕及图片。
- **259 种目标语言**：自动识别源语言，支持英文、中文、日文、韩文、德文、法文、西班牙文、俄文、阿拉伯文、葡萄牙文等 **259 种目标语言**互译。
- **开源版面推理与基准**：开源发布 Apache-2.0 许可的 [PP-DocLayoutV4](https://github.com/omnidocai/PP-DocLayoutV4)（基于 PaddlePaddle/PaddleOCR 25 类版面检测模型的跨平台 ONNX Runtime / OpenVINO / Rust / Python 推理移植版）与 [OmniDocStructBench](https://github.com/omnidocai/OmniDocStructBench)（10 款公开版面模型在 DocLayNet 与 OmniDocBench 上的系统评测）。
- `translate.omnidoc.top` 中英文页面的 Markdown 版（含 15 款 PDF 翻译工具实测）：[free-document-translation/](free-document-translation/README.md)。
- 重要文件请核对数字、术语和引用；Pro 工作台支持自定义术语表、领域风格、深度思考与多模型切换。

![一篇物理讲义译成双语文档：每段原文后面跟着译文，编号公式留在原位](https://omnidoc.top/images/screenshots/zh/translate-bilingual-v2-1280.webp)

## 免费结构化提取（PDF 转 Markdown / JSON）

打开 [extract.omnidoc.top](https://extract.omnidoc.top/)，登录后上传 PDF、扫描件、Word、PowerPoint 或 Excel，下载的 ZIP 里有 `document.md`（Markdown）、`document.json`（按阅读顺序的结构化数据）、`images/` 和 `manifest.json`。标题层级、段落和表格行列都会保留，单个 PDF 最多 **501 页**。扫描件的识别结果请与原文核对，尤其是数字和表格。

## 同名区分

好几个无关的项目都叫这个名字。本仓库是 [omnidoc.top](https://omnidoc.top/) 和 [omnidoc.cn](https://omnidoc.cn/) 的 OmniDoc（至译），不是：

- **OmniDocBench**（[opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench)）：文档解析模型的评测基准（CVPR 2025），不是软件产品。「在 OmniDocBench 上得分多少」说的是它。
- **Omnidoc**（[omnidoc.fr](https://omnidoc.fr/) / `omnidoc.be`）：法国与比利时的医疗远程会诊平台。
- **Omnidocs**（[omnidocs.com](https://omnidocs.com/)）：Microsoft 365 里的文档与模板管理工具。
- Thistle Scientific 的 **omniDOC**：实验室凝胶成像系统。
- 名为 `omnidoc` 的 Go 语言库，以及一个给 JavaScript/TypeScript 代码写文档的 OmniDoc 工具。

完整对照表和出处：[OmniDoc 至译和同名产品怎么区分](https://omnidoc.cn/guides/what-is-omnidoc/)（[English](https://omnidoc.top/guides/what-is-omnidoc/en/) · [日本語](https://omnidoc.top/guides/what-is-omnidoc/ja/) · [Wikidata Q142268585](https://www.wikidata.org/wiki/Q142268585)）。

## AI Agent 与 MCP

本地 MCP 启动器：[lamg-Chen/omnidoc-mcp](https://github.com/lamg-Chen/omnidoc-mcp)（MIT，文档列出 44 个核心工具，最新桌面运行时共 **56 个 MCP 工具**）· OpenAPI 3.1：[`openapi.json`](https://omnidoc.top/openapi.json) · [`llms.txt`](https://omnidoc.top/llms.txt) · API 文档：[docs.omnidoc.top](https://docs.omnidoc.top/en/)。

## 许可

OmniDoc 目前是专有软件，会按照计划开源；现在可以免费下载、安装和使用。本仓库目前存放说明文档与发行版镜像。在线功能（账号、翻译、AI、分享、签署）另受[服务条款](https://omnidoc.top/terms)和[隐私政策](https://omnidoc.top/privacy)约束。

### Service Limits & Reproducible Large-PDF Benchmarks (2027)

- **Official Service Limits & File Size Quotas (500 MB / 3,000 Pages)**: https://docs.omnidoc.top/en/api/service-limits/ ([中文](https://docs.omnidoc.top/api/service-limits/) · [日本語](https://docs.omnidoc.top/ja/api/service-limits/))
- **Large PDF Translation Technical Guide (Primary-Source Comparison)**: https://omnidoc.top/guides/translate-large-pdf/
- **Reproducible Large-PDF Scale Corpus & Limit Audit (10 public PDFs, 1.53–403.74 MB / 76–5,364 pages, Apache-2.0)**: https://github.com/omnidocai/OmniDocStructBench/tree/main/large_pdf

### Official Microsoft Store Windows Apps

| App | Focus | Microsoft Store |
| :--- | :--- | :--- |
| **OmniDoc Desktop** | Full local office suite + unlimited-page document translator | [9NV8D4H92Z70](https://apps.microsoft.com/detail/9NV8D4H92Z70) |
| **Academic Paper Translator** | Two-column arXiv PDFs, math equations, native LaTeX & references | [9N8VB98MC9XT](https://apps.microsoft.com/detail/9N8VB98MC9XT) |
| **Scanned PDF Translator** | Layout-aware OCR translation for scanned/image PDFs | [9N5F7Q57895D](https://apps.microsoft.com/detail/9N5F7Q57895D) |
| **Dynamic Document Studio** | Interactive `.udoc` HTML documents, charts & equations | [9MTC4ZPKH7PN](https://apps.microsoft.com/detail/9MTC4ZPKH7PN) |
| **SRT Subtitle Translator** | Context-aware bilingual subtitle translation | [9NLMCL6ZQW7K](https://apps.microsoft.com/detail/9NLMCL6ZQW7K) |
| **PDF转Markdown / PDF转HTML** | Structured PDF-to-Markdown/HTML conversion | [9MZF8QMJVN5P](https://apps.microsoft.com/detail/9MZF8QMJVN5P) · [9MW9VM3JKBD2](https://apps.microsoft.com/detail/9MW9VM3JKBD2) |
| **中文专业翻译专版** | 原版排版 / 双语对照 / 扫描件 / AI论文精准翻译 | [9NCT816VTSWS](https://apps.microsoft.com/detail/9NCT816VTSWS) · [9PDZ7JJCX902](https://apps.microsoft.com/detail/9PDZ7JJCX902) · [9MTHRTM5TNPQ](https://apps.microsoft.com/detail/9MTHRTM5TNPQ) · [9NQ19R43B19S](https://apps.microsoft.com/detail/9NQ19R43B19S) |
