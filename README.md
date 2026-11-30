# Automated Invoice Processing & Data Reconciliation Tracker 

Accounts Receivable audit and reconciliation project analyzing 50,000 raw invoice records across 2019–2020 using Excel and Power BI to track settlement status, late-payment exposure, and receivable risk concentration.

## Overview

Accounts receivable teams often deal with un-cleared open items, missing identifiers, duplicate/empty columns, and inconsistent customer naming that skew aging and collection priorities. This tracker reconciles raw invoice records into settled receivables, flags overdue settlements, and highlights high-value risk tiers across business entities, currencies, and payment terms.

## Tools & Stack

* **Excel:** Microsoft Excel (Power Query, Pivot Tables , ai assisted macros  )
* **Business Intelligence:** Power BI (interactive KPI views, risk tier & aging visuals, entity/period breakdowns)
* **Documentation & Reporting:** Microsoft Word / Executive Audit Summary

## Key Metrics & Reconciliation Snapshot (2019–2020)

Out of **50,000** raw invoice records ingested, **10,000** open records without clearing dates (`isOpen = 1`), **6** records missing invoice IDs, and **842** duplicate invoice IDs were excluded from reconciliation, leaving **39,152** unique reconciled invoices.

| Metric | Value | Notes & Breakdown |
| :--- | :--- | :--- |
| **Reconciled Invoices** | 39,152 | From 50,000 raw rows (10,000 open, 6 null-ID & 842 duplicate-ID records excluded) |
| **Total Receivable Value** | $1,255,304,025.86 | USD: $1,082,678,512.16 (36,034) \| CAD: $172,625,513.70 (3,118) |
| **Mean / Median Value** | $32,062.32 / $17,253.13 | Reflects high-value enterprise retail transactions |
| **On-Time vs. Late** | 22,740 (58.08%) / 16,412 (41.92%) | On time: $694,677,543.85 \| Late (overdue): $560,626,482.01 |
| **Risk Tier Exposure** | High: 8,908 \| Med: 16,311 \| Low: 13,933 | High-Risk accounts for $798,614,179.27 (63.62% of value) |

## Key Findings & Data Quality Notes

* **High-Risk Concentration:** High-Risk invoices represent **22.75%** of reconciled volume (8,908 records) but drive **63.62%** ($798.61M) of total dollar value, compared to Medium Risk ($411.42M; 32.77%) and Low Risk ($45.27M; 3.61%).

* **Late Settlement Exposure:** **41.92%** of reconciled invoices (16,412 records totaling $560.63M) cleared after their due date, while **58.08%** (22,740 records totaling $694.68M) were paid on time.

* **Entity & Period Split:** Business code **U001** accounts for **90.46%** of reconciled invoices (35,417; $1,067.86M) and **CA02** accounts for **7.96%** (3,116; $172.62M). By business year, **2019** covers 33,969 invoices ($1,095.61M) and **2020** covers 5,183 invoices ($159.69M).

* **Customer Name Variants:** Naming variations of **WAL-MAR** make up 9,388 invoices and **$211.53M** (16.85% of total reconciled value).

* **Schema & Data Quality Gaps:** `area_business` is completely blank, and `document_create_date` duplicates `document_create_date.1`.

## Recommended Actions

* **Prioritize High-Risk & Overdue Accounts:** Focus collections and follow-ups on High-Risk receivables ($798.61M) and late settlements ($560.63M), especially across top payment terms **NAA8** (15,651 invoices) and **NAH4** (10,374 invoices).

* **Standardize Master Data & Pipeline:** Map customer naming variants to a unified master customer ID, monitor the 10,000 open records in a separate open-item pipeline, and drop empty or duplicate columns (`area_business`, `document_create_date.1`) during ingestion.


## Dashboard Preview


![Automated Invoice Processing and Data Reconciliation Tracker](
assets/automated_dashboard1.png)
![Automated Invoice Processing and Data Reconciliation Tracker](
assets/automated_dashboard2.png)


## Repository Structure

```text
automated-invoice-reconciliation/
├──Power BI dashboard /      # Power bi dashboard (.pbix)
├── Excel workbook /      # Excel workbook, Power Query steps, Pivot Tables , VBA macros(.xlsm)
├── word report/       # word report(.docx)
├── assets/     # dashboard images (.png)
└── README.md   # Project documentation