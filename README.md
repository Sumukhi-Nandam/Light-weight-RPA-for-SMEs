# Lightweight RPA for SMEs

**Financial analytics · UiPath · Spreadsheet automation**

[![Publication DOI](https://img.shields.io/badge/DOI-10.3390%2Finfo17050468-blue)](https://doi.org/10.3390/info17050468)

*A Lightweight Robotic Process Automation Framework for Financial Analytics in Spreadsheet-Centric SMEs*, by Sumukhi Nandam and Carlos D. Paternina-Arboleda, San Diego State University. Published in *Information*, 17(5), 468, on May 12, 2026.

## Overview

The study evaluates a modular UiPath pipeline for small businesses that rely on Excel records. It automates transaction ingestion, validation, financial aggregation, statistical monitoring and reporting without replacing existing spreadsheet infrastructure.

## Published research highlights

| Evaluation metric | Reported result |
| --- | --- |
| Execution time reduction | 88.6–95.5% |
| Error reduction | 93.3–95.5% |
| Estimated operational cost reduction | Up to 88.6% |
| Evaluation scale | Five datasets, 300–3,000 transactions |

These are findings from the peer-reviewed paper, not measurements newly generated from the sample workbook in this repository.

## Architecture and workflow

![System architecture](figures/system_architecture.png)

The workflow progresses from ingestion and validation to profit/loss computation, anomaly monitoring and automated reporting. [View workflow diagram](figures/uipath_workflow.png).

| Implementation stage | Screenshot |
| --- | --- |
| Excel ingestion | [Read Range](screenshots/data_ingestion.png) |
| Financial computation | [Row iteration and aggregation](screenshots/financial_computation.png) |
| Outlook integration | [Send Email](screenshots/microsoft_outlook_integration.png) |
| Report output | [Daily profit and loss report](screenshots/email_report_sample.png) |

## Evaluation and visualizations

![Performance comparison](figures/performance_metrics.png)

Additional supplied research figures: [scalability](figures/scalability_analysis.png), [expense distribution](figures/expense_distribution_donut.png), and [monthly revenue trend](figures/monthly_trend.png). Individual figures reflect their own plotted scenarios and should not be interpreted as the full five-dataset evaluation. Consult the paper for the complete methodology and results.

## Sample dataset

[Download the Excel workbook](data/SME_RPA_Profit_Loss_Dataset.xlsx). It contains 300 transaction records across nine fields, including dates, product categories, quantities, purchase and sales prices, and revenue. See [dataset notes](data/README.md) for field definitions and scope.

## Repository scope

This repository provides the sample dataset, selected diagrams, screenshots and a summary of published findings. It does not distribute executable UiPath XAML files, project dependencies or the full set of experimental inputs and logs. Refer to the published article for the full experimental methodology.

## Citation and reuse

Nandam, S., & Paternina-Arboleda, C. D. (2026). A Lightweight Robotic Process Automation Framework for Financial Analytics in Spreadsheet-Centric SMEs. *Information*, 17(5), 468. https://doi.org/10.3390/info17050468

See [CITATION.cff](CITATION.cff) and the publication for article reuse terms. Dataset reuse permissions are not specified.
