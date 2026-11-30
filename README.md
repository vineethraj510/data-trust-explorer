# Fundraising Data Quality & Payment Integrity

An independent data engineering exercise exploring data quality challenges in fundraising workflows.

## Why I built this

After learning more about fundraising technology and the products Kindsight develops, I became interested in how reliable donor, donation and payment data supports reporting, customer experiences and emerging AI capabilities.

I created this small project to explore some of those data engineering considerations using fictional data.

This is an independent exercise based on publicly available information. It is not affiliated with Kindsight and does not represent its internal systems or data.

## What this project explores

- **Donor data quality:** Identify missing attributes and potential duplicate donor profiles within the same organization.
- **Data relationships:** Validate relationships between donors and donations.
- **Payment integrity:** Identify unmatched payment events, repeated transaction identifiers and amount or currency mismatches.
- **Multi-tenant considerations:** Ensure records are evaluated within the correct organization.
- **Engineering considerations:** Explore data validation, idempotent processing, reconciliation and human review.

## Dataset

The project uses fictional, locally generated datasets:

| File | Records |
|---|---:|
| donors.csv | 5,000 |
| donations.csv | 10,000 |
| payments.csv | 10,500 |

No real donor, customer or payment information is included.

## Tools used

- Python
- Pandas
- SQL
- DuckDB
- Jupyter Notebook / Google Colab

## How to explore

1. Download or clone this repository.
2. Open `notebooks/Fundraising_Data_Quality_Payment_Integrity.ipynb` in Google Colab or Jupyter.
3. Run the notebook cells in order.
4. Review the data quality checks and payment reconciliation findings.


## Engineering Workflow

This project follows a simple analytical workflow to explore data quality and payment integrity across fundraising datasets.

```text
Synthetic Source Data
(Donors, Donations, Payments)
          |
          v
    Python / Pandas
 (Loading and Profiling)
          |
          v
      SQL / DuckDB
 (Validation and Analysis)
          |
          v
    Data Quality Checks
          |
          v
     Findings & Review
```

The analysis focuses on donor identity, organisation-level data relationships, payment reconciliation and transaction consistency.

## Key Engineering Observations

### 1. Donor Identity and Duplicate Detection

- Matching email addresses can help identify potential duplicate donor records.
- A matching email does not automatically mean two records should be merged.
- Identity matching should consider organisation boundaries and additional business context.
- Potential duplicates should be flagged for review rather than automatically corrected.

### 2. Organisation-Level Data Relationships

- Records should be matched using the appropriate organisation or tenant identifier.
- Matching records across different organisations can lead to incorrect relationships.
- Tenant-aware joins help demonstrate how data relationships should respect organisational boundaries.

### 3. Payment Integrity and Reconciliation

- Settled payment events should be reconciled against their corresponding donation records.
- Unmatched payments should be flagged for investigation.
- Amount and currency differences should be treated as exceptions requiring further review.
- Reconciliation results should remain traceable.

### 4. Repeated Payment Events and Idempotency

- Repeated processor transaction identifiers require investigation.
- Repeated events may represent duplicate deliveries or legitimate payment status updates.
- Processing should account for idempotency and avoid blindly deleting repeated records.

### 5. Data Quality and AI Readiness

- Reliable data is important for reporting, analytics and AI-powered experiences.
- Inconsistent donor, donation or payment information can affect downstream insights.
- Data quality, traceability and appropriate data access are important foundations for trustworthy applications.

## Production Engineering Considerations

If this analytical exercise were extended into a production data pipeline, I would consider:

- Implementing incremental ingestion and processing.
- Introducing data contracts and schema validation.
- Maintaining exception records with reason codes, timestamps and resolution status.
- Adding automated data quality tests and reconciliation checks.
- Implementing monitoring for data freshness, volume and unexpected changes.
- Designing tenant-aware access controls.
- Using stable event identifiers and idempotent processing.
- Evaluating the implementation using PySpark and Delta Lake for larger datasets.

These are proposed production considerations, not features implemented in this exercise.

## Limitations

- All datasets are synthetic and do not contain real customer information.
- The exercise uses Python, pandas, SQL and DuckDB.
- It is an analytical case study, not a deployed production pipeline.
- Payment reconciliation uses simplified amount and currency comparisons.
- Tenant identifiers demonstrate tenant-aware matching but do not implement actual access controls.
- No production monitoring, automated alerting or exception-management workflow is deployed.

## Future Improvements

Potential extensions include:

1. Porting the transformations to PySpark and Delta Lake.
2. Implementing incremental processing and automated tests.
3. Building a persistent payment exception-management workflow.
4. Adding data freshness and volume monitoring.
5. Extending reconciliation to consider refunds, partial captures, chargebacks and foreign exchange.

## Project Disclaimer

This is an independent learning and engineering exercise created using synthetic data. It is not affiliated with Kindsight and does not represent its internal architecture, systems, customer data or known engineering challenges.


## Author

An independent learning project by Vineeth.


## Key Findings

The analysis identified several data quality and payment integrity exceptions:

| Check | Finding |
|---|---:|
| Duplicate donor IDs | 0 |
| Missing donor email addresses | 28 |
| Potential duplicate donor email groups | 50 |
| Orphan donation records | 0 |
| Unmatched settled payment events | 300 |
| Settled payment amount/currency mismatches | 122 |
| Repeated processor transaction ID groups | 200 |


