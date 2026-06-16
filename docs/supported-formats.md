# 支持格式

## 已支持厂商

| 厂商 | 软件 | 解析引擎 | 准确率 |
|:----|:----|:--------:|:------:|
| **Agilent 安捷伦** | ChemStation, OpenLab | 正则行解析器 | >99% |
| **Waters 沃特世** | Empower 3 / 2 | 表提取 + 列映射 | >99% |
| **Thermo 赛默飞** | Chromeleon 7, Synergy | 表提取 + 表头映射 | >99% |
| **Shimadzu 岛津** | LabSolutions, LCSolution | pdfplumber 通用 | ~95% |
| **未知格式** | 任意表格 PDF | Docling AI 兜底 | ~85-92% |

## 自动识别方式

ChromaParse 读取 PDF 前 3 页，通过关键词指纹匹配自动识别厂商：

- **Agilent** — 匹配 "ChemStation"、"OpenLab"、"Agilent Technologies" 等关键词，配合等宽表格模式
- **Waters** — 匹配 "Empower"、"Waters"、"Peak Results" 等关键词，配合双栏检测
- **Thermo** — 匹配 "Chromeleon"、"Thermo Scientific" 等关键词，配合边框检测
- **Shimadzu** — 匹配 "LabSolutions"、"Shimadzu" 等关键词

## 提取字段归一化

无论输入来自哪个厂商，输出字段名统一为标准名称：

| 标准字段 | Agilent | Waters | Thermo | 岛津 |
|:---------|:--------|:-------|:-------|:-----|
| `peak_no` | Peak# | No. | Peak# | ピーク番号 |
| `retention_time` | RT | RetTime | R.Time | 保持時間 |
| `area` | Area | Peak Area | Corr.Area | 面積 |
| `area_percent` | Area% | %Area | Rel.Area | 面積% |
| `height` | Height | Peak Height | Height | 高さ |
| `peak_name` | Name | Component | Peak Name | 成分名 |
| `width` | — | FWHM | Peak Width | 半値幅 |
| `symmetry` | — | Tailing | Symmetry | 対称性 |
| `theoretical_plates` | — | Plates | N | 理論段数 |
| `concentration` | Amount | Conc. | Amount | 濃度 |

## 扫描件支持

纸质报告扫描件：通过 PaddleOCR（中英文）或 Tesseract 识别。
