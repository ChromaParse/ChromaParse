# ChromaParse: Turn Chromatography PDF Reports into Structured Data in Seconds

> **Keywords:** chromatography PDF to Excel, HPLC data extraction, GC peak area extractor, laboratory data automation

---

## The Problem That Won't Go Away

If you work in a pharmaceutical QC lab, a CRO, or a contract testing laboratory, you know the pain:

> *"Every morning, I open a PDF report from the HPLC, look at the peak table, and manually type the retention times, peak areas, and heights into an Excel spreadsheet."*

This isn't a rare workflow. It's the **daily reality** for thousands of lab analysts, QA reviewers, and data managers worldwide. One wrong digit — a decimal point in the wrong place — and a batch release decision could be based on bad data.

## Why This Still Happens

The major chromatography workstation vendors — Agilent ChemStation/OpenLab, Waters Empower, Thermo Chromeleon, Shimadzu LabSolutions — all output reports as PDF. But:

- **No two vendors use the same PDF format** — column names, layouts, and encoding differ wildly
- **Original software licenses expire**, leaving legacy PDF reports stranded
- **IT security policies block cloud-based solutions**, ruling out generic AI PDF tools
- **Auditors require proof** that every extracted value can be traced back to its source

## What ChromaParse Does

ChromaParse is an **offline-first, compliance-ready** tool that automatically recognizes chromatography PDF reports and extracts peak data into clean, structured Excel/CSV files.

### Supported Instruments

| Vendor | Software | Format |
|--------|----------|--------|
| Agilent | ChemStation, OpenLab | PDF |
| Waters | Empower 3, Empower 2 | PDF |
| Thermo Fisher | Chromeleon 7 | PDF |
| Shimadzu | LabSolutions | PDF |
| Generic | Any tabular PDF | PDF |

### What Gets Extracted

- Peak number, name, retention time (RT)
- Peak area, height, area %
- Width, resolution, symmetry, theoretical plates
- Sample metadata (injection date, method, operator, instrument)
- **Batch-aware**: multi-sample reports split into individual results

## Real-World Impact

| Before ChromaParse | After ChromaParse |
|---|---|
| 2 hours of manual data entry per day | 30 seconds of automated parsing |
| 1-in-500 transcription error rate | Machine-precise extraction + validation alerts |
| No audit trail for extracted data | Complete ALCOA+ compliant audit package |
| Cannot trace a value back to source PDF | Click any cell, PDF auto-highlights the source |

## Key Capabilities

- **Dual parsing engine** — pdfplumber for fast text-based PDFs (milliseconds), Docling AI for complex layouts (seconds)
- **Scanner support** — no text layer? PaddleOCR/Tesseract handles printed reports
- **Bidirectional traceability** — every extracted number linked to its position in the original PDF
- **Confidence scoring** — green (>=92%), yellow (80-92%), red (<80%) at a glance
- **Smart validation** — area % sum check, RT monotonicity, negative value detection
- **One-click audit package** — ZIP contains Excel, audit log, SHA-256 hash, validation report, LIMS data
- **100% offline** — runs on your machine, no data ever leaves your network
- **LIMS JSON interface** — standardized output ready for any LIMS API

## Who Is It For?

- **QC Analysts** — tired of copying numbers from PDFs into spreadsheets
- **QA Reviewers** — need proof that extracted data matches the original report
- **Lab IT Managers** — looking to automate the PDF-to-LIMS pipeline
- **CRO Data Managers** — receiving reports in 5 different formats from 5 clients
- **Regulatory Affairs** — preparing for FDA/NMPA audits with complete data integrity evidence

## Get Started

➡️ **Try it free:** Visit [ChromaParse.com](https://chromaparse.com) for an online trial, or choose local deployment to keep data within your network.

Upload a PDF, get your data. That's it.

---

*ChromaParse — Free your chromatography data from PDF prison.*

🔗 [ChromaParse.com](https://chromaparse.com) · [Documentation](https://github.com/ChromaParse/ChromaParse/issues)
