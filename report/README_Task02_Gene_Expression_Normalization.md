
# SWYNEX Bioinformatics Internship – Task 02
## Normalize Expression Data

### 1. Project Overview
This task focuses on normalizing a simulated gene expression dataset
using library-size normalization (Counts Per Million – CPM).

The dataset was supplied by SWYNEX Technologies for educational
internship practice.

### 2. Dataset Information
- Input file: practice-data.csv
- Total records: 160
- Original columns: 5
- Data type: Synthetic practice data
- No real patient or clinical information was used.

### 3. Tools and Technologies
- Google Colab
- Python
- Pandas
- NumPy
- Python version: 3.13.18
- Pandas version: 2.2.3
- NumPy version: 2.4.6

### 4. Methodology
The original dataset was inspected for missing values, duplicate rows,
negative raw counts, zero raw counts and invalid library sizes.

A separate working copy was created.

Counts Per Million (CPM) normalization was performed using:

CPM = (Raw Count / Library Size) × 1,000,000

The normalized values were saved in a new column named
normalized_count_cpm.

### 5. Zero-Count Inspection
The dataset was inspected for records with zero raw counts.

Result: 0 zero-count records were found.

### 6. Validation
Five validation cases were performed:

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal input | PASS |
| T02 | Empty input | PASS |
| T03 | Negative raw count | PASS |
| T04 | Zero library size | PASS |
| T05 | Missing raw count | PASS |

All five validation cases passed.

### 7. Output Files
- normalized_gene_expression.csv
- completed-validation-5-tests.csv
- Output contains 160 records and 6 columns.
- Original input data was preserved unchanged.

### 8. Assumptions and Limitations
- CPM normalization uses library size to adjust raw counts.
- The method does not account for gene length, composition bias,
  batch effects or biological variability.
- No differential expression analysis was performed.
- The dataset is synthetic and intended only for educational practice.
- Results should not be interpreted as real biological or clinical evidence.

### 9. Reproducibility
The workflow can be reproduced using the supplied practice-data.csv
and the accompanying Google Colab notebook.

### 10. Data Provenance
Source: practice-data.csv supplied by SWYNEX Technologies.
The dataset was used as an educational practice input.
No external biological dataset was introduced.
