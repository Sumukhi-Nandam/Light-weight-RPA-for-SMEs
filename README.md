# Lightweight RPA for SMEs

**Financial analytics · UiPath · Spreadsheet automation**

[![Publication DOI](https://img.shields.io/badge/DOI-10.3390%2Finfo17050468-blue)](https://doi.org/10.3390/info17050468)

Research companion to *A Lightweight Robotic Process Automation Framework for Financial Analytics in Spreadsheet-Centric SMEs*, by Sumukhi Nandam and Carlos D. Paternina-Arboleda, San Diego State University. Published in *Information*, 17(5), 468, on May 12, 2026.

## Overview

The study evaluates a modular UiPath pipeline for small businesses that rely on Excel records. It automates transaction ingestion, validation, financial aggregation, statistical monitoring and reporting without replacing existing spreadsheet infrastructure.

## Published research highlights

| Evaluation metric | Reported result |
| --- | --- |
| Execution time reduction | 88.6–95.5% |
| Error reduction | 93.3–95.5% |
| Estimated operational cost reduction | Up to 88.6% |
| Evaluation scale | Five datasets, 300–3,000 transactions |

These are findings from the peer-reviewed paper, not newly generated benchmarks.

## Architecture and workflow

```mermaid
flowchart LR
 A[Data ingestion] --> B[Validation]
 B --> C[Financial computation]
 C --> D[Anomaly detection]
 D --> E[Automated reporting]
```

The original study uses UiPath Studio, Excel and Microsoft 365 integration. The manuscript describes the full workflow and experimental methodology.

## Companion materials

- [Dataset field definitions](data/README.md)
- [Citation metadata](CITATION.cff)

The sample workbook, selected workflow screenshots and research figures are prepared for upload. Executable UiPath XAML files, project dependencies and the complete experimental datasets are not distributed in this repository. Consult the paper's Data Availability Statement for research data access. This repository is a documentation companion, not an independently executable replication package.

## Citation and reuse

Nandam, S., & Paternina-Arboleda, C. D. (2026). A Lightweight Robotic Process Automation Framework for Financial Analytics in Spreadsheet-Centric SMEs. *Information*, 17(5), 468. https://doi.org/10.3390/info17050468

The article is published under CC BY. No separate software license is asserted.
