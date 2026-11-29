# Automated Invoice Processing & Data Reconciliation Tracker 

Accounts Receivable audit and reconciliation project analyzing 50,000 raw invoice records across 2019–2020 using Excel and Power BI to track settlement status, late-payment exposure, and receivable risk concentration.

## Overview

Accounts receivable teams often deal with un-cleared open items, missing identifiers, duplicate/empty columns, and inconsistent customer naming that skew aging and collection priorities. This tracker reconciles raw invoice records into settled receivables, flags overdue settlements, and highlights high-value risk tiers across business entities, currencies, and payment terms.

## Tools & Stack

* **Excel:** Microsoft Excel (Power Query, Pivot Tables , ai assisted macros  )
* **Business Intelligence:** Power BI (interactive KPI views, risk tier & aging visuals, entity/period breakdowns)
* **Documentation & Reporting:** Microsoft Word / Executive Audit Summary

## Key Metrics & Reconciliation Snapshot (2019–2020)

Out of **50,000** raw invoice records ingested, **10,000** open records without clearing dates (`isOpen = 1`) and **6** records missing invoice IDs were excluded from settled reconciliation, leaving **39,994** reconciled invoices.

| Metric | Value | Notes & Breakdown |
| :--- | :--- | :--- |
| **Reconciled Invoices** | 39,994 | From 50,000 raw rows (10,000 open & 6 null-ID excluded) |
| **Total Receivable Value** | $1,282,574,716.72 | USD: $1,106,412,673.92 (36,818) \| CAD: $176,162,042.80 (3,176) |
| **Mean / Median Value** | $32,069.18 / $17,283.50 | Reflects high-value enterprise retail transactions |
| **On-Time vs. Late** | 23,236 (58.10%) / 16,758 (41.90%) | On time: $710,880,792.95 \| Late (overdue): $571,693,923.77 |
| **Risk Tier Exposure** | High: 9,095 \| Med: 16,701 \| Low: 14,198 | High-Risk accounts for $815,087,390.69 (63.55% of value) |

## Key Findings & Data Quality Notes

* **High-Risk Concentration:** High-Risk invoices represent **22.74%** of reconciled volume (9,095 records) but drive **63.55%** ($815.09M) of total dollar value, compared to Medium Risk ($421.40M; 32.86%) and Low Risk ($46.09M; 3.59%).
* **Late Settlement Exposure:** **41.90%** of reconciled invoices (16,758 records totaling $571.69M) cleared after their due date, while **58.10%** (23,236 records totaling $710.88M) were paid on time.
* **Entity & Period Split:** Business code **U001** accounts for **90.49%** of reconciled invoices (36,190; $1,091.29M) and **CA02** accounts for **7.94%** (3,174; $176.15M). By business year, **2019** covers 34,709 invoices ($1,120.08M) and **2020** covers 5,285 invoices ($162.50M).
* **Customer Name Variants:** Naming variations of **WAL-MAR** make up 9,581 invoices and **$216.37M** (16.87% of total reconciled value).
* **Schema & Data Quality Gaps:** `area_business` is completely blank, and `document_create_date` duplicates `document_create_date.1`.

## Recommended Actions

* **Prioritize High-Risk & Overdue Accounts:** Focus collections and follow-ups on High-Risk receivables ($815.09M) and late settlements ($571.69M), especially across top payment terms **NAA8** (16,016 invoices) and **NAH4** (10,593 invoices).
* **Standardize Master Data & Pipeline:** Map customer naming variants to a unified master customer ID, monitor the 10,000 open records in a separate open-item pipeline, and drop empty or duplicate columns (`area_business`, `document_create_date.1`) during ingestion.



## Dashboard Preview


![Automated Invoice Processing and Data Reconciliation Tracker](
assets/automated_dashboard.png)
![Automated Invoice Processing and Data Reconciliation Tracker](
assets/automated_dashboardd2.png)


## Repository Structure

```text
automated-invoice-reconciliation/
├──Power BI dashboard /      # Power bi dashboard (.pbix)
├── Excel workbook /      # Excel workbook, Power Query steps, Pivot Tables , VBA macros(.xlsm)
├── word report/       # word report(.docx)
├── assets/     # dashboard images (.png)
└── README.md   # Project documentation