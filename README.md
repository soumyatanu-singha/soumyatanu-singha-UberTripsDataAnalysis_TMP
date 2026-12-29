# UberTripsDataAnalysis_TMP
# Uber Trips Exploratory Data Analysis

## Project Title
**Uber Trips – Exploratory Data Analysis (EDA)**

## Brief Problem Statement
This project explores a dataset containing **50,000 ride records** across six city labels. The objective is to understand the structure and quality of the trip data, describe ride patterns, and examine how trip characteristics relate to ride outcomes.

The analysis was carried out using Python and common data-analysis libraries, primarily Pandas, NumPy, Matplotlib and Seaborn. It includes data inspection and preparation, univariate analysis of individual variables, bivariate and multivariate comparisons, temporal analysis, derived metrics, and selected statistical tests. The findings describe the supplied dataset and should not be interpreted as verified information about Uber's live operations.

## Summary of Findings
- The dataset contains **50,000 records**, **14 original columns**, six city labels, **8,963 driver IDs** and **38,352 rider IDs**.
- No missing values were found in the 14 original columns.
- **85.08%** of rides are marked *Completed*, **9.97%** *Cancelled* and **4.95%** *No-Show*.
- The mean trip distance is approximately **7.01 km**, the mean fare is **15.98** (currency not specified), and the mean recorded trip duration is approximately **21.02 minutes**.
- City and payment-method categories have broadly balanced record volumes.
- The derived average speed is exactly **20 km/h for 49,997 valid records**, suggesting that the duration values may have been generated using a fixed-speed rule. This limits the usefulness of speed comparisons.
- Pickup timestamps are unusually regular: **49,999 adjacent timestamps are exactly one minute apart** when sorted. This pattern should be considered when interpreting temporal demand trends.
- The coordinate distributions are inconsistent with the named city labels, so geographic comparisons and hotspot interpretations are unreliable.
- The dataset is suitable for demonstrating an end-to-end EDA workflow, but its structural regularities and geographic inconsistencies limit real-world operational conclusions.

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy (for selected statistical tests)

## Project Files
- `uber_trips_dataset_50k.csv` — source dataset
- `Uber_Trips_EDA_Detailed.ipynb` — analysis notebook
- `Uber_Trips_EDA_Presentation_Improved.pdf` — presentation of the analysis and findings

---
*All findings are based on the supplied dataset and are subject to its documented data-quality limitations.*
