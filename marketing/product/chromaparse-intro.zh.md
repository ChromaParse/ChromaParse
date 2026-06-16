# ChromaParse：让色谱PDF里的数据重新活起来

> **关键词：** 色谱PDF转Excel、HPLC峰面积提取、实验室数据自动化、色谱报告解析

---

## 一个每天都在发生的问题

如果你是药企 QC 实验室的化验员、CRO 的数据管理员，或者第三方检测机构的报告审核员，下面这个场景你一定不陌生：

> *"每天早上打开 HPLC 的 PDF 报告，对着峰表，把保留时间、峰面积、峰高、含量一个个敲进 Excel。"*

这不是个别现象。这是成千上万的实验室工作者每天重复的日常工作。一个数字敲错——小数点位错、少一位、多一位——就可能影响一批药品的放行决策。

## 为什么到了 2026 年还在手抄？

Agilent、Waters、Thermo、岛津——四大色谱工作站厂商的软件都能生成报告，但都输出为 PDF 格式。问题在于：

- 各家格式完全不同——列名、布局、编码各行其是
- 原厂 License 到期——旧报告打不开，数据永远困在 PDF 里
- 公司安全政策不允许上传公网——ChatGPT、通用 OCR 工具全被 IT 封杀
- 审计要求数据可溯源——每个数字都要能找到原始 PDF 中的位置

## ChromaParse 是什么

ChromaParse 是一个完全离线、合规优先的色谱 PDF 解析工具。它能自动识别各大厂商的色谱报告，将峰表数据提取为结构化的 Excel/CSV 文件。

### 支持的仪器厂商

| 厂商 | 软件 | 格式 |
|------|------|:----:|
| 安捷伦 Agilent | ChemStation, OpenLab | PDF |
| 沃特世 Waters | Empower 3 / 2 | PDF |
| 赛默飞 Thermo Fisher | Chromeleon 7 | PDF |
| 岛津 Shimadzu | LabSolutions | PDF |
| 通用格式 | 任意表格型 PDF | PDF |

### 核心功能一览

- 双引擎解析——pdfplumber 快路径（毫秒级）+ Docling AI 深路径（秒级）
- 扫描件支持——PDF 没有文本层？PaddleOCR / Tesseract 自动处理
- 双向溯源高亮——每个提取的数字都有坐标证据，点击即可定位到原始 PDF
- 置信度评分——绿（>=92%）/ 黄（80-92%）/ 红（<80%）三档，一目了然
- 一键合规审计包——导出 ZIP 内含 Excel + 审计日志 + SHA-256 哈希 + 校验报告 + LIMS 数据
- 完全离线运行——数据不出本机，适合药企内网部署

## 快速上手

ChromaParse 完全运行在本地机器上，不上传任何数据到云端。

➡️ **立即体验：** 打开 [ChromaParse.com](https://chromaparse.com) 免费试用

上传一份色谱 PDF，数据立刻出来。

---

*ChromaParse —— 把色谱数据从 PDF 里解放出来。*

🔗 GitHub 仓库 · 反馈问题
