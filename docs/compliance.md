# 合规审计

## ALCOA+ 数据完整性原则

ChromaParse 从底层设计遵循 ALCOA+ 原则，适用于 GxP 监管环境。

| 原则 | ChromaParse 实现 |
|:-----|:-----------------|
| **A**ttributable 可追溯 | 每个操作记录操作员、时间戳、事件 ID |
| **L**egible 清晰可读 | 整洁数据表 + 色标置信度 + PDF 并列预览 |
| **C**ontemporaneous 同步 | 操作时自动写入审计日志，无需手动记录 |
| **O**riginal 原始性 | SHA-256 哈希 + 只读提取，不修改原始文件 |
| **A**ccurate 准确性 | 5 项自动数据校验 + 置信度评分 + 异常标记 |
| **+ Complete** 完整性 | 多批次自动识别，无静默跳过 |
| **+ Consistent** 一致性 | 确定性解析流程，同份 PDF 输出同一结果 |
| **+ Enduring** 持久性 | 开放格式导出（XLSX / JSON / TXT），审计日志仅追加写入 |
| **+ Available** 可获取 | 100% 离线，ZIP 包随处存放，无需专有软件打开 |

## 一键合规审计包

导出 ZIP 包内含：

```
ChromaParse_AuditPkg_报告_20260614.zip
├── extracted_data.xlsx       ← 多 Sheet Excel，含样品元数据
├── audit_log.json            ← 所有操作的审计记录（仅追加）
├── original_file_hash.txt    ← 原始 PDF 的 SHA-256 哈希
├── validation_report.txt     ← 数据质量校验结果
├── sample_info.json          ← 仪器/厂商/引擎/置信度元数据
└── lims_export.json          ← 标准化 JSON，可直接 POST 到 LIMS
```

## 21 CFR Part 11

| 要求 | 状态 |
|:-----|:----:|
| 电子记录等同于纸面记录 | ✅ 审计日志不可篡改（仅追加） |
| 电子签名 | ✅ 支持操作员身份标识 |
| 审计追踪 | ✅ 完整记录创建/修改/删除 |
| 系统验证 | ✅ 确定性输出，可重复验证 |
| 数据安全 | ✅ 100% 离线，SHA-256 完整性校验 |

## NMPA 飞检准备

ChromaParse 能帮助企业回答飞检中的常见问题：

1. 原始数据在哪？ → SHA-256 哈希可验证
2. 数据谁处理的？ → 审计日志含操作员和时间戳
3. 处理过程可追溯吗？ → 每个数据点可溯源到 PDF 坐标
4. 数据有没有被改过？ → 只读提取，原始文件不受影响
5. 有复核机制吗？ → 置信度评分 + 人工确认流程
