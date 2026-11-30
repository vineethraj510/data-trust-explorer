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

## Important note

The findings are generated from synthetic data and are intended to demonstrate analysis and engineering thinking. They are not findings about Kindsight or any real fundraising organisation.

## Author

An independent learning project by Vineeth.
