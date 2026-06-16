# 常见问题

## 产品相关

### ChromaParse 支持哪些色谱工作站？

目前已支持：Agilent ChemStation / OpenLab、Waters Empower 3 / 2、Thermo Chromeleon 7、Shimadzu LabSolutions。未知格式会自动进入通用解析器兜底。

### 数据会上传到云端吗？

不会。所有处理在浏览器本地或本地服务器完成，PDF 文件不上传任何外部服务器。

### 需要安装吗？

浏览器版本无需安装，直接打开 [ChromaParse.com](https://chromaparse.com) 即可使用。企业部署可选择 Docker 或 pip 安装。

### 支持批量处理吗？

支持。SaaS 版本可批量上传多个 PDF，企业版 CLI 支持目录批量处理。

## 技术相关

### 解析准确率如何？

已知厂商格式 >99%，通用格式 ~85-92%。每批数据附带置信度评分（🟢🟡🔴），指导复核流程。

### 支持扫描件吗？

支持。使用 PaddleOCR（中英文）或 Tesseract 识别纸质报告扫描件。

### 导出格式有哪些？

Excel (.xlsx)、CSV (.csv)、JSON (.json)、LIMS 标准 JSON。

### 支持 Linux/Mac 吗？

浏览器版本跨平台。CLI 版本支持 Windows、Linux、macOS。

## 合规相关

### ChromaParse 能帮助满足 21 CFR Part 11 要求吗？

是的。审计日志仅追加、操作员身份标识、SHA-256 完整性校验、确定性输出。

### 能帮助准备 NMPA 飞检吗？

能。审计包可回答"原始数据在哪""谁处理的""可追溯吗"等飞检高频问题。

### 可以部署在隔离网络（断网环境）吗？

可以。所有模型预装在镜像中，无需联网下载。

## 故障排除

### 解析结果为空，怎么办？

可能原因：PDF 为加密文件、图片格式不含文本层、非标准色谱报告格式。尝试使用 OCR 模式或查看 [ChromaParse.com](https://chromaparse.com) 的支持论坛。

### 解析速度慢？

建议降低 PDF 页数或分批次上传。单份 PDF 超过 50 页可能影响解析速度。

### 报告格式不被识别？

请在 [ChromaParse.com](https://chromaparse.com) 反馈您的报告样本，我们会考虑扩展支持。
