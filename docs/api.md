# API 参考

## Python SDK

### 初始化

```python
from chromaparse import ChromaParse

client = ChromaParse(
    confidence_threshold=0.90,  # 最低置信度阈值
    enable_ocr=True,            # 启用 OCR 扫描件支持
    temp_dir="/tmp/chromaparse" # 临时目录
)
```

### 解析 PDF

```python
result = client.parse("report.pdf")
# 或传入二进制数据
result = client.parse_bytes(pdf_bytes)
# 或批量处理
results = client.batch_parse(["r1.pdf", "r2.pdf", "r3.pdf"])
```

### 结果对象

| 属性 | 类型 | 说明 |
|:-----|:-----|:-----|
| `peaks` | `List[Dict]` | 峰表数据列表 |
| `metadata` | `Dict` | 样品元数据（样品名、进样时间、仪器等）|
| `confidence` | `float` | 整体置信度评分 (0-1) |
| `vendor` | `str` | 识别到的厂商名称 |
| `engine` | `str` | 使用的解析引擎 |
| `validations` | `List[Dict]` | 自动校验结果 |
| `source_hash` | `str` | 源文件 SHA-256 哈希 |

```python
result.to_excel("output.xlsx")
result.to_csv("output.csv")
result.to_json("output.json")
result.export_audit_package("audit_pkg.zip")
```

### 获取厂商列表

```python
vendor = client.detect_format("report.pdf")
# 返回: "agilent" | "waters" | "thermo" | "shimadzu" | "unknown"

vendors = client.list_supported_vendors()
# 返回: ["agilent", "waters", "thermo", "shimadzu"]
```

## CLI 命令参考

```bash
chromaparse parse <file>         # 解析单个 PDF
chromaparse batch <directory>    # 批量解析目录
chromaparse audit <file>         # 生成合规审计包
chromaparse vendors              # 列出支持厂商
chromaparse config               # 查看/修改配置
chromaparse --version            # 查看版本
```

## REST API

本地部署后提供 REST 接口：

| 方法 | 路径 | 说明 |
|:-----|:-----|:-----|
| `POST` | `/api/parse` | 上传 PDF 并解析 |
| `POST` | `/api/batch` | 批量解析 |
| `GET`  | `/api/vendors` | 获取支持厂商列表 |
| `GET`  | `/api/health` | 健康检查 |

### `/api/parse` 请求示例

```bash
curl -X POST http://localhost:8501/api/parse \
  -F "file=@report.pdf" \
  -F "format=json"
```

### 响应格式

```json
{
  "success": true,
  "data": {
    "vendor": "agilent",
    "engine": "vendor_specific",
    "confidence": 0.99,
    "peaks": [
      {"peak_no": 1, "retention_time": 2.34, "area": 123456, "area_percent": 45.2, "height": 7890}
    ],
    "metadata": {
      "sample_name": "Sample-001",
      "instrument": "Agilent 1260 Infinity"
    },
    "source_hash": "sha256:..."
  }
}
```
