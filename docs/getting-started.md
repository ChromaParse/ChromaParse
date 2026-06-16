# 快速上手

## 浏览器即用（无需安装）

1. 打开 [ChromaParse.com](https://chromaparse.com)
2. 上传一份色谱 PDF 报告（Agilent / Waters / Thermo / 岛津）
3. 系统自动识别厂商并提取峰表数据
4. 复核数据 → 导出 Excel / CSV / JSON

整个过程 **数据不出本地**，无需注册账号。

## 命令行模式

```bash
# 安装
pip install chromaparse

# 解析单文件
chromaparse parse "report.pdf" -o data.xlsx

# 批量解析目录
chromaparse batch ./reports/ -o ./output/
```

## 浏览器即用（无需安装）

1. 打开 [ChromaParse.com](https://chromaparse.com)
2. 上传一份色谱 PDF 报告
3. 自动识别厂商并提取峰表数据
4. 复核数据 → 导出 Excel / CSV / JSON / LIMS JSON

> **提示：** 所有处理在浏览器本地完成，PDF 不会上传到任何服务器。

## 效果验证

| 场景 | 手工录入 | ChromaParse |
|:----|:--------:|:-----------:|
| 20 份 Agilent 报告 | ~2 小时 | ~30 秒 |
| 错误率 | ~0.2-0.5% | <0.01% |
| 审计溯源 | 无 | 点击即高亮 |
