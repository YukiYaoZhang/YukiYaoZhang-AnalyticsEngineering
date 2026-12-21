# Analytics Engineering for Community Library Services

## 1. Project Overview

This project implements a reusable Bronze, Silver and Gold data pipeline for community library service data using Python and pandas in Google Colab. The Gold outputs support operational analysis in Tableau.

## 2. Repository Structure

- `library_data_generator.ipynb`: Original dataset generator.
- `library_pipeline.ipynb`: Data profiling, pipeline implementation and automated validation.
- `README.md`: Instructions for reproducing the pipeline.

## 3. Dataset Preparation

1. Open `library_data_generator.ipynb` in Google Colab.
2. Generate the assigned dataset using the required student ID.
3. Download and extract the generated ZIP file.
4. Upload the four CSV files to the `IB9SR0/raw_data` folder in Google Drive:

   - branches.csv
   - members.csv
   - items.csv
   - loans.csv

The generated datasets are stored separately from the GitHub repository.

## 4. Pipeline Execution

Open `library_pipeline.ipynb` in Google Colab and mount Google Drive.

The project directory is configured as:

```python
ROOT = Path('/content/drive/MyDrive/IB9SR0')
```

If the input files are stored elsewhere, update `ROOT` accordingly.

After preparing the input files, execute the configuration, profiling and pipeline cells in order:

1. Data profiling
2. Bronze layer: `ingest_bronze()`
3. Silver layer: `prepare_silver()`
4. Gold layer: `prepare_gold()`
5. Data quality validation and reproducibility testing

## 5. Expected Output Structure

The pipeline creates the following output structure:

```text
IB9SR0/
├── raw_data/
├── bronze/
│   └── manifest.json
├── silver/
├── gold/
│   ├── gold_loans.csv
│   └── gold_branch_monthly.csv
└── validation_test_log.csv
```

## 6. Tableau Visualisation

Import the following two Gold tables into Tableau:

- `gold_loans.csv`: Transaction-level analysis.
- `gold_branch_monthly.csv`: Monthly branch performance analysis.

Refresh the Tableau data sources after successful pipeline updates.

## 7. Data Quality and Reproducibility

The pipeline performs automated checks on data preservation, primary keys, transformation rules, referential integrity and aggregated business metrics.

The detailed validation results are exported to `validation_test_log.csv`.

For the original assigned dataset, all 33 validation tests passed, and all 15 file fingerprints remained unchanged after a same-input re-run.

Validation results should be reviewed before using updated Gold outputs.
