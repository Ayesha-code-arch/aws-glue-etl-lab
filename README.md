# aws-glue-etl-lab

## Overview
This project documents a hands-on lab from AWS Academy Data Engineering. The goal was to automate an end-to-end extract-transform-load (ETL) workflow on the Global Historical Climatology Network Daily (GHCN‑D) dataset using Amazon Glue, Athena and CloudFormation. The lab emphasises reproducible infrastructure and least‑privilege IAM policies.

## Data
The GHCN‑D dataset contains daily climate observations (temperature, precipitation, etc.) collected worldwide. Raw data were stored in an S3 bucket provided by AWS Academy.

## Tasks and Methods
The lab involved several steps:
- **Glue Crawler:** A Glue crawler scanned the raw S3 bucket to infer the schema and populate the AWS Glue Data Catalogue. Column names were cleaned and renamed to meaningful labels.
- **Athena Querying:** Amazon Athena was used to query the data. An S3 bucket was configured to store query results. A table was converted to Parquet format (post‑1950 records only) to improve performance. Queries computed metrics such as the average maximum temperature.
- **CloudFormation Deployment:** A reusable CloudFormation template created a database and crawler. The stack was deployed via the AWS CLI. During deployment, issues such as an invalid IAM role ARN were debugged and resolved, preventing stack rollback.
- **IAM Review:** A custom IAM policy granting limited Glue, Athena and S3 permissions to a data‑science group was examined to ensure least privilege.
- **Access Validation:** User access was validated by assuming an IAM role as `Mary` via the CLI. Mary successfully listed, viewed and ran the crawler, and confirmed the last run status.

## Results
By following these steps the lab achieved full ETL automation. Converting the dataset to Parquet significantly reduced query time. All tasks executed successfully, and the final lab score was 60/60. The exercise reinforced best practices in cloud-based data engineering, including infrastructure-as-code and principle of least privilege.

## Repository Structure
- `DataAnalysis_AWS2_100_100.docx` – Lab report detailing the tasks, code snippets and results.
- `README.md` – This document.

## Usage
This repository serves as a reference. It does not contain executable code. To replicate the workflow:
1. Provision an AWS account and S3 bucket.
2. Create a Glue crawler to ingest GHCN‑D data.
3. Use Athena to convert the table to Parquet and query the data.
4. Deploy the provided CloudFormation template to automate crawler creation.
5. Review and apply least‑privilege IAM policies.

## Licence
This project is licensed under the MIT Licence. See the `LICENSE` file for details.

## Acknowledgements
This lab was completed through AWS Academy. Thanks to the course instructors for providing datasets and infrastructure.
