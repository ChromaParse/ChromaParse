# ChromaParse — Turn Chromatography PDF Reports into Structured Data

> **Automatically extract HPLC/GC peak data from Agilent, Waters, Thermo, and Shimadzu PDF reports into Excel, CSV, or LIMS-ready JSON — supports both cloud SaaS and enterprise private deployment to meet diverse compliance needs, ALCOA+ aligned, with bidirectional traceability.**

---

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-supported-vendors">Supported Vendors</a> •
  <a href="#-key-capabilities">Capabilities</a> •
  <a href="#-use-cases">Use Cases</a> •
  <a href="#-compliance--audit">Compliance</a> •
  <a href="#-performance-benchmarks">Benchmarks</a> •
  <a href="#-comparison-manual-vs-chromaparse">Comparison</a> •
  <a href="#-feature-status">Feature Status</a> •
  <a href="marketing/">Marketing Content Hub →</a>
</p>

---

## The Problem

Every day in pharmaceutical QC labs, CROs, and contract testing facilities, analysts spend **2-3 hours manually typing chromatography peak data from PDF reports into Excel spreadsheets.** This workflow has three fundamental flaws:

1. **Manual transcription errors** — approximately 0.2-0.5% of entries contain mistakes (decimal shifts, transposed digits, skipped rows)
2. **No audit trail** — when an auditor asks "where did this number come from in the original PDF?", there is no verifiable answer
3. **Vendor lock-in** — each instrument brand outputs a different PDF format, requiring analysts to learn multiple software interfaces

ChromaParse solves all three. It is a **security-first, compliance-ready** tool that automatically identifies the instrument vendor, extracts peak data with sub-millisecond precision, and produces an ALCOA+ compliant evidence package — all without sending data to the cloud.

---

## Quick Start

### ☁️ Cloud SaaS Mode (Ready to Use)
➡️ **Visit [ChromaParse.com](https://chromaparse.com) to start extracting data from your chromatography PDFs immediately.**
- **No installation required** — works entirely in your browser with full extraction capabilities
- **Built-in compliance** — features ALCOA+ audit trails and bidirectional traceability out of the box

### 🔒 Enterprise Private Deployment (Absolute Isolation)
For pharmaceutical companies that mandate air-gapped environments or strictly prohibit data from leaving the internal network.
- **100% on-premise** — runs entirely within your isolated network or private server
- **Seamless internal integration** — connect directly to your local LIMS/ELN via REST API
- **For enterprise deployment:** see [Deployment Guide](https://chromaparse.com/deploy).

---

## Supported Vendors

ChromaParse automatically recognizes PDF reports from the four major chromatography workstation vendors, plus falls back to a generic parser for unknown formats.

| Vendor | Software | Auto-Detection Method | Parser Engine |
|--------|----------|-----------------------|:-------------:|
| **Agilent** | ChemStation, OpenLab | Keyword fingerprint + monospaced table pattern | Regex parser (99%+ accuracy) |
| **Waters** | Empower 3, Empower 2 | Keyword fingerprint + dual-column detection | Table extraction + column mapping (99%+ accuracy) |
| **Thermo Fisher** | Chromeleon 7, Synergy | Keyword fingerprint + bordered table detection | Table extraction + header mapping (99%+ accuracy) |
| **Shimadzu** | LabSolutions, LCSolution | Keyword fingerprint | Generic pdfplumber (~95% accuracy) |
| **Unknown format** | Any tabular PDF | Structural pattern recognition | pdfplumber to Docling AI fallback |

### Extracted Data Fields

All column names are **automatically normalized** to a standard schema regardless of the source vendor:

| Standard Field | Also Known As (Vendor-Specific Names) |
|---------------|---------------------------------------|
| `peak_no` | Peak#, No. |
| `retention_time` | RT, RetTime, R.Time, Ret. Time |
| `area` | Peak Area, Corr.Area |
| `area_percent` | Area%, %Area, Rel.Area |
| `height` | Peak Height |
| `peak_name` | Name, Component |
| `width` | Peak Width, FWHM |
| `symmetry` | Tailing Factor, Asym. |
| `theoretical_plates` | Plates, N, Plate Count |
| `resolution` | Resolution |
| `concentration` | Amount, Conc. |

---

## Key Capabilities

### Dual-Engine Architecture

ChromaParse routes each PDF to the engine best suited for its format:

```
Upload PDF
  -> Read first 3 pages -> Vendor fingerprint matching
  -> Check for text layer
  |
  +--- Text layer + Known vendor -> Vendor-specific parser (pdfplumber, milliseconds)
  |                                 (Agilent / Waters / Thermo / Shimadzu)
  |
  +--- Text layer + Unknown -> pdfplumber generic fallback
  |                             +--- Empty result? -> Docling AI (seconds)
  |
  +--- No text layer (scanned) -> PaddleOCR / Tesseract (seconds)
```

- **Fast path (pdfplumber):** Milliseconds per page, coordinate-precise, full bidirectional traceability
- **Deep path (Docling):** IBM's AI document parser with TableFormer model, handles complex layouts, borderless tables, nested headers
- **Scan path (OCR):** PaddleOCR (Chinese + English) or Tesseract — handles printed reports scanned to PDF

### Bidirectional Traceability

Every extracted number is linked to its precise coordinate in the original PDF. Click any value in the peak table -> the PDF viewer jumps to that page and highlights the source number.

### Confidence Scoring

Each extraction batch comes with a confidence score (0-100%) that automatically flags data quality tiers to guide the review workflow:

| Score | Badge | Action |
|-------|:-----:|--------|
| >=92% | Green | High confidence, ready for release |
| 80-92% | Yellow | Medium confidence, review recommended |
| <80% | Red | Low confidence, requires human verification |

The score is a weighted composite of the following dimensions:

| Dimension | Weight | Description |
|-----------|:------:|-------------|
| **Parser confidence** | High | Vendor-specific > generic pdfplumber > Docling AI > OCR |
| **Vendor match strength** | Medium | Keyword fingerprint hits, PDF structural match |
| **Validation pass rate** | High | Results from 5 automatic checks (area % sum, RT monotonicity, etc.) |
| **Field completeness** | Medium | Non-null ratio of critical fields (RT, area, area%) |
| **Row count sanity** | Low | Peak count within reasonable range, filtering noise |
| **Historical hit rate** | Low | Past success rate for the same vendor format

### Automatic Data Validation

| Check | What It Detects | Severity |
|-------|----------------|:--------:|
| Area % sum | Total should ~100% (+/-1.5%) | Error if >1.5% |
| RT monotonicity | Retention times must increase | Error |
| Negative values | Negative areas or heights detected | Warning |
| Null critical columns | Missing RT, area, or area% | Warning |
| Row count sanity | >500 rows triggers warning | Warning |

### One-Click Compliance Audit Package

Export produces a ZIP package containing Excel, audit log, SHA-256 hash, validation report, sample info, and LIMS-ready JSON. All in open formats.

### 100% Offline & Air-Gap Compatible

No cloud storage, no internet required, no user accounts, air-gap ready.

---

## Use Cases

### QC Analyst — Daily Peak Data Extraction

> *"I used to spend 2 hours every morning typing HPLC peak areas into Excel. Now it takes 30 seconds."*

Upload PDF -> auto-parse -> review flagged values -> export to Excel -> done.

### QA Reviewer — Audit-Ready Data Verification

> *"When the auditor asks to trace a peak area back to the original PDF, I click and it highlights the source."*

Review confidence badges -> click to verify any cell -> export audit package.

### Lab IT Manager — Historical Data Migration

> *"ChromaParse extracted all 2,800 reports in 4 hours — 175x faster than manual re-entry."*

Batch upload -> auto-detect vendor -> extract -> unified Excel -> push to LIMS.

### CRO Data Manager — Multi-Vendor Data Harmonization

> *"One tool, one format, no more copy-paste errors."*

Mixed PDFs upload -> auto-detect -> normalized output -> export per client.

### Regulatory Affairs — FDA/NMPA Inspection Preparation

> *"The audit package answers every inspector question."*

Upload PDFs -> extract with traceability -> export audit package -> hand to inspector.

---

## Compliance & Audit

### ALCOA+ Mapping

| Principle | ChromaParse Implementation |
|-----------|---------------------------|
| Attributable | Every action logged with operator, timestamp, event ID |
| Legible | Clean data table + color-coded confidence + PDF view |
| Contemporaneous | Audit events written automatically |
| Original | SHA-256 hash + read-only extraction |
| Accurate | 5 validation checks + confidence scoring |
| + Complete | Multi-batch awareness |
| + Consistent | Deterministic pipeline, same PDF = same result |
| + Enduring | Open format export + append-only audit log |
| + Available | 100% offline, ZIP packages anywhere |

### Data Security

No external API calls, no telemetry, no cloud dependencies, runs on air-gapped networks.

---

## Performance Benchmarks

| Scenario | Engine Used | Response Time | Accuracy |
|----------|-------------|:-------------:|:--------:|
| Agilent ChemStation (20 peaks) | Vendor regex parser | <1 second | >99% |
| Waters Empower (30 peaks) | Vendor table parser | 1-2 seconds | >99% |
| Thermo Chromeleon (25 peaks) | Vendor table parser | 1-2 seconds | >99% |
| Shimadzu LabSolutions (simple) | pdfplumber generic | <1 second | ~95% |
| Unknown complex layout | pdfplumber + Docling AI | 3-10 seconds | ~85-92% |
| Clean scanned report (5 pages) | PaddleOCR | 5-15 seconds | ~70-80% |
| Batch: 50 mixed-vendor PDFs | Automatic routing | 2-5 minutes | >=95% avg |

---

## Comparison: Manual vs ChromaParse

| Aspect | Manual Entry | ChromaParse |
|--------|:------------:|:-----------:|
| Time per 20-sample batch | 2-3 hours | 2-5 minutes |
| Error rate | ~0.2-0.5% | <0.01% |
| Audit trail | None | Full ALCOA+ audit log |
| PDF traceability | None (memory) | Click-to-highlight |
| Multi-vendor support | 4+ software interfaces | One tool, auto-detect |
| Batch processing | Manual, sequential | Automatic, parallel |
| Compliance export | Manual assembly | One-click ZIP package |
| Training time | 2-3 weeks | 30 minutes |
| Data security | N/A (manual) | 100% offline |

---

## Architecture Overview

```
                    PDF
                     |
                     v
              detect_format(pdf)
              (vendor fingerprint)
                     |
        +------------+-------------+
        v                            v
    Known Format                 Unknown Format
  (Agilent/Waters/                   |
   Thermo/Shimadzu)                  v
        |              +-------------+-------------+
        v              v                           v
   Vendor Parser    pdfplumber               --backend docling
   (>99% accuracy)   generic fallback         (on-demand AI)
                     (fast, precise)       +-------+-------+
                                            v               v
                                        Tables -> docling  Metadata -> pdfplumber
                                        (flatten multi-   (KV extraction)
                                         level headers)
                                            +-------+-------+
                                                    v
                                               Merge output
                             |
                             v
                        Unified JSON
                {source_file, format, backend, reports[...]}
```

---

## Feature Status

| Feature | Status |
|---------|:------:|
| PDF upload (text-layer + scanned) | Complete |
| Agilent ChemStation report parsing | Complete |
| Waters Empower report parsing | Complete |
| Thermo Chromeleon report parsing | Complete |
| Shimadzu LabSolutions report parsing | Complete |
| Generic tabular PDF fallback (Docling AI) | Complete |
| Bidirectional traceability (click, PDF highlight) | Complete |
| ALCOA+ audit log | Complete |
| 5 automatic data validation checks | Complete |
| Confidence scoring (green/yellow/red) | Complete |
| One-click compliance audit package (ZIP) | Complete |
| LIMS standard JSON export | Complete |
| Multi-batch auto-split | Complete |
| PaddleOCR / Tesseract scanned support | Complete |
| Batch file processing queue | In development |
| Vendor format visual configuration | In development |
| ELN integration | Planned |
| Multi-user collaboration | Planned |
| Trend analysis dashboard | Planned |

---

## Deployment

ChromaParse runs 100% on your infrastructure, with zero data leaving your network.

Supported modes: **Browser-based**, **Private cloud**, **Air-gapped / offline**, **Docker**

---

## Marketing & Promotional Content

Chinese version: [README.md](README.md)

The Marketing Content Hub contains **36 articles** across 4 languages (EN, ZH, JP, KO):

- **Product introductions** — 4 articles
- **Pain points & use cases** — 9 SEO-optimized articles
- **Compliance** — 6 deep-dives (ALCOA+, 21 CFR Part 11, NMPA, FDA)
- **Customer stories** — 4 case studies
- **Industry insights** — 4 thought-leadership articles
- **Comparisons** — 5 articles (vs manual, vs OCR, vs vendor API)
- **Technology overview** — 4 articles (dual-engine, offline security)

➡️ **Visit the [Marketing Content Hub](marketing/README.md)**

---

<p align="center">
  <a href="#chromaparse--turn-chromatography-pdf-reports-into-structured-data">Back to top</a>
</p>
