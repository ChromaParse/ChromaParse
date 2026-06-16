# REST API 参考

本地 Docker 部署或局域网私有部署后，ChromaParse 容器服务会提供标准的 RESTful 接口，方便实验室 LIMS、ELN 等系统进行自动化数据对接与业务流集成：

## 接口说明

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
