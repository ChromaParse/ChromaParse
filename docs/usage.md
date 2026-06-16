# 使用指南

## 浏览器界面

### 基本流程

1. **上传 PDF** — 拖拽或点击上传，支持单文件或批量
2. **自动解析** — 系统自动识别厂商，路由到最佳引擎
3. **复核结果** — 查看峰表，置信度颜色标识（🟢🟡🔴）
4. **溯源验证** — 点击任意数据单元格，PDF 预览跳转并高亮来源
5. **导出数据** — 选择导出格式（Excel / CSV / JSON / LIMS JSON）

### 导出格式

| 格式 | 说明 | 适用场景 |
|:----|:----|:---------|
| Excel (.xlsx) | 多 Sheet 工作簿，含样品元数据 | 日常分析报告 |
| CSV (.csv) | 逗号分隔纯文本 | 数据归档、旧系统导入 |
| LIMS JSON (.json) | 标准化 JSON Schema | LIMS 系统对接 |
| 审计包 (.zip) | 含 Excel + 审计日志 + Hash + 校验报告 | 合规检查准备 |

## CLI 命令行

```bash
# 解析单个 PDF
chromaparse parse "report.pdf" -o result.xlsx

# 批量解析 PDF 目录
chromaparse batch ./reports/ -o ./output/

# 指定输出格式
chromaparse parse "report.pdf" --format json -o result.json

# 生成合规审计包
chromaparse audit "report.pdf" -o audit_pkg.zip

# 查看支持厂商列表
chromaparse vendors
```

### CLI 选项

| 参数 | 说明 |
|:----|:----|
| `-o, --output` | 输出路径 |
| `--format` | 输出格式：xlsx / csv / json / lims-json |
| `--confidence` | 最低置信度阈值（默认 0.0）|
| `--vendor` | 强制指定厂商，跳过自动识别 |
| `--verbose` | 详细日志输出 |

## Python SDK

```python
from chromaparse import ChromaParse

# 初始化
client = ChromaParse()

# 解析 PDF
result = client.parse("report.pdf")

# 获取峰表
peaks = result.peaks  # List[Dict]
print(f"提取到 {len(peaks)} 个峰")

# 获取置信度
print(f"置信度: {result.confidence}")

# 导出数据
result.to_excel("output.xlsx")
result.to_json("output.json")

# 生成审计包
result.export_audit_package("audit_pkg.zip")
```

## 配置

| 配置项 | 默认值 | 说明 |
|:-------|:------:|:-----|
| `confidence_threshold` | 0.90 | 解析结果的最低置信度阈值 |
| `output_format` | xlsx | 默认导出格式 |
| `enable_ocr` | true | 是否启用 OCR 扫描件支持 |
| `batch_threads` | 4 | 批量处理的并行线程数 |
| `max_pages` | 50 | 单份 PDF 的最大解析页数 |
