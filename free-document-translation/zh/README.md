<!-- https://translate.omnidoc.top/ -->
# 按文件类型选择翻译方式

> 在线版: [https://translate.omnidoc.top/](https://translate.omnidoc.top/)

不同文件翻译后得到的东西不一样：PDF 和 LaTeX 有双语对照版和纯译文版，Word 保留段落、表格和样式，PPT 每页的标题、文本框和表格一起翻译。先选你的文件类型，翻译统一在 OmniDoc 免费翻译页完成。

[免费开始翻译](https://omnidoc.top/free/translate/) · [下载桌面客户端，不限页数](https://download.omnidoc.top/)

在 omnidoc.top（国内 omnidoc.cn）免费翻译：单个文件最多 2000 页整份上传，每月不限次数，不扣翻译积分。文件页数多，可以下载 OmniDoc 桌面客户端（Windows、macOS、Linux），不限页数。

## 翻译效果

![一篇物理笔记经 OmniDoc 翻译成双语对照文档，在 UniDoc 编辑器中打开](https://omnidoc.top/images/screenshots/zh/translate-bilingual-v2-1280.webp)

OmniDoc 的实际翻译结果：每段先原文后译文，公式留在原位。

## 按文件类型看

- [PDF 翻译 — 双语对照版和纯译文版](pdf.md)
- [Word 文档翻译 — 保留段落、表格和样式](word.md)
- [PPT 翻译 — 演示文稿整篇翻译](ppt.md)
- [LaTeX 论文翻译 — .tex 和 arXiv 源码包](latex.md)

## 翻译后还是原来的样子

### 保留排版

标题、段落、表格和图片保持原位，译文版式尽量和原文件一致。

### 双语对照与纯译文

PDF 和 LaTeX 同时输出两个版本：双语对照方便逐段核对，纯译文方便阅读和转发。

### 表格逐格翻译

表头和单元格分别翻译，表格的行列结构不变。

### 自动识别原文语言

不用指定原文语言，可以译成中文、英文、日文、韩文、法文、德文、西班牙文等 30 多种语言。

**document.md**

```
## Short-Term Energy Outlook

## Overview

| U.S. energy market indicators | 2025 | 2026 | 2027 |
| :--- | :--- | :--- | :--- |
| **Brent crude oil spot price** (dollars per barrel) | $69 | $97 | $86 |
| **Retail gasoline price** (dollars per gallon) | $3.10 | $3.89 | $3.73 |
| **U.S. crude oil production** (million barrels per day) | 13.7 | 13.9 | 14.3 |
…
| **U.S. GDP** (percentage change) | **2.3%** | **2.4%** | **2.8%** |
| **U.S. CO₂ emissions** (billion metric tons) | **4.9** | **4.8** | **4.9** |

Data source: U.S. Energy Information Administration, Short-Term Energy Outlook, November 2026
```

![](https://omnidoc.top/images/free/eia-steo-2026-11-p2-en.webp)

## 文档结构化提取

把 PDF、扫描件和 Office 文件的标题、段落、表格和图片按原文的顺序和层级取出来，得到马上能用的 Markdown 和 JSON。

[免费开始提取](https://extract.omnidoc.top/)

## 三步完成

1. ### 上传文件

   登录 OmniDoc 账号，把文件拖进页面，或点「选择文件」。没有账号也可以直接点「不登录，先试一份」。
2. ### 选择目标语言

   原文语言自动识别。选好要译成的语言，点「开始翻译」。
3. ### 下载译文

   完成后在页面上下载。翻译在后台进行，关掉页面也不影响结果。

## 支持的文件格式

| 文件 | 翻译结果 |
| --- | --- |
| PDF、LaTeX（.tex 或源码包） | 双语对照版和纯译文版 |
| Word、Excel、CSV、EPUB、Markdown、TXT、HTML | 译文文件，保留段落、表格和样式 |
| PowerPoint | 纯译文（演示文稿暂不提供双语对照） |
| SRT、ASS 字幕 | 译文字幕文件 |
| JPG、PNG 图片 | 保留原图背景的译文图片 |

## OmniDoc 桌面版：流畅不卡，Office 格式百分百支持，新国标直接用

免费桌面客户端，Windows、macOS、Linux 都能装，文件在你自己的电脑上打开、编辑、保存。

### 上万页的文档，打字也不卡

一万多页的长文档里照样随手改：每敲一个字约 9 毫秒排好版，跳到任意一页约 3 毫秒。

### 传统 Office XML 百分百支持

.docx、.xlsx、.pptx 原生打开、原生保存，存出来仍是标准 Office 文件；公式、图表、数据透视表照常工作。

### 中国新国标格式直接用

OFD（GB/T 33190）打开、编辑、与 PDF 互转；GB/T 7714—2015 参考文献、GB/T 7713.1 学位论文模板、公文编号 一、（一）1.（1）① 现成可用。

[免费下载桌面版](https://download.omnidoc.top/)

## 常见问题

翻译后排版会变吗？

会尽量保持原有版式。复杂表格、公式和特殊字体可能和原文略有不同，正式使用前建议逐页核对。

扫描版 PDF 能翻译吗？

带文字层的 PDF 效果最好。扫描件可以先用免费结构化提取识别出文字，再翻译。

翻译质量怎么样？

免费翻译使用熙攘 XR-397B 模型，支持整篇文档翻译、扫描件文字识别与版式保留。PDF、LaTeX 可下载双语对照与纯译文两个版本，方便阅读和核对。

免费翻译和付费翻译有什么区别？

付费翻译优先处理，可以选择翻译模型、使用术语表和上下文翻译，适合对译文要求高的文件。

需要登录吗？

不登录可试 21 页以内的文件；免费注册后每个文件可到 2000 页，不扣积分、每月不限次数。上传的文件和结果仅本人可见。

免费版有哪些限制？

在 omnidoc.top（国内 omnidoc.cn）免费翻译：单个文件最多 2000 页整份上传，每月不限次数，不扣翻译积分。文件页数多，可以下载 OmniDoc 桌面客户端（Windows、macOS、Linux），不限页数。

需要安装软件吗？

不需要，在浏览器里就能用。页数多时，可以用 OmniDoc 桌面客户端（Windows、macOS、Linux）。

文件扩展名和实际格式不一致怎么办？

系统按文件内容识别真实格式，例如实际是 Word 的 .pdf 文件会按 .docx 处理。旧版 .doc、.xls、.ppt 请先另存为 .docx、.xlsx、.pptx。

延伸阅读：[实测：9 款工具翻译同一篇带链接框的论文](review/README.md) · [免费文件翻译网站推荐（2026）：8 个平台免费额度对比](https://omnidoc.top/guides/free-file-translation-sites/) · [2026 免费翻译文件网站实测 7 款](https://omnidoc.top/blog/free-file-translation-sites-2026/) · [免费文档翻译网站使用教程：3 步整份翻译](https://omnidoc.top/blog/how-to-translate-pdf-word-free-online-2026/) · [不限页数的免费整份文档翻译方案](https://omnidoc.top/blog/doc2x-deepl-free-document-translation-alternatives-2026/)

## 现在就试

在 omnidoc.top（国内 omnidoc.cn）免费翻译：单个文件最多 2000 页整份上传，每月不限次数，不扣翻译积分。文件页数多，可以下载 OmniDoc 桌面客户端（Windows、macOS、Linux），不限页数。

[免费开始翻译](https://omnidoc.top/free/translate/) · [下载桌面客户端](https://download.omnidoc.top/)
