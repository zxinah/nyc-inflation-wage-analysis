
# Inflation, Wage Growth, and Purchasing Power in New York (2015–2025)

## Project Overview

Rising wages do not necessarily translate into improved purchasing power. This project investigates whether wage growth has kept pace with inflation in the New York metropolitan area between 2015 and 2025.

By integrating publicly available economic datasets, this analysis examines the relationship between nominal earnings, consumer prices, and inflation-adjusted wages to better understand changes in workers' purchasing power over time.

## Research Objectives

- Examine long term trends in wages and consumer prices.
- Determine whether wage growth has kept pace with inflation.
- Calculate inflation-adjusted hourly earnings.
- Identify periods of declining purchasing power.
- Evaluate statistical evidence of differences between wage growth and inflation.
- Communicate economic findings through reproducible analysis and data visualization.

## Data Sources

| Source | Dataset | Format |
|---|---|---|
| Federal Reserve Economic Data (FRED) | Average Hourly Earnings of Private Sector Employees | CSV |
| Bureau of Labor Statistics (BLS) | Consumer Price Index for All Urban Consumers (CPI-U) | JSON / REST API |

The analysis covers the New York metropolitan area from 2015 through 2025.

- [FRED](https://fred.stlouisfed.org/)
- [BLS Public Data API](https://www.bls.gov/developers/)

## Methodology

The project follows the OSEMN data science framework.

### 1. Obtain

- Acquired wage data through FRED.
- Retrieved CPI data programmatically through the BLS API.
- Processed structured CSV and nested JSON data.

### 2. Scrub

- Cleaned and standardized variables.
- Converted monthly CPI observations into annual measures, using official annual values where available.
- Validated temporal coverage and checked for missing and duplicate observations.
- Integrated wage and inflation datasets by year.

### 3. Explore

- Conducted exploratory data analysis.
- Indexed wages and consumer prices to a common 2015 baseline.
- Calculated annual wage growth and inflation rates.
- Examined annual wage growth gaps.
- Calculated inflation adjusted hourly earnings in constant 2015 dollars.

### 4. Model

- Conducted paired t-tests to evaluate differences between annual wage growth and inflation.
- Applied linear regression to examine trends in real hourly earnings.
- Used autocorrelation diagnostics to investigate potential temporal dependence.

### 5. Interpret

- Evaluated long term purchasing power.
- Identified periods of economic pressure.
- Communicated findings through statistical summaries and visualizations.
- Considered methodological limitations and implications.

## Key Findings

| Metric | Result |
|---|---:|
| Study Period | 2015–2025 |
| Annual Observations | 11 |
| Nominal Wage Growth | +32.61% |
| Consumer Price Growth | +32.60% |
| Real Wage Growth | +0.01% |
| Nominal Hourly Earnings, 2015 | $30.02 |
| Nominal Hourly Earnings, 2025 | $39.81 |
| Largest Annual Wage Growth Shortfall | -3.89 percentage points (2022) |
| Paired t-test p-value | 0.996 |
| Real Wage Trend p-value | 0.969 |

Despite substantial nominal wage growth, purchasing power remained nearly unchanged over the study period.

Inflation exceeded wage growth for three consecutive years from 2022 through 2024, illustrating how periods of rising consumer prices can erode the economic benefits of higher nominal earnings.

The statistical tests did not identify a significant average difference between annual wage growth and inflation or a significant linear trend in real wages. However, the small sample size and potential temporal dependence limit the strength of these conclusions.

## Technical Challenges

### API Connectivity

The BLS API initially returned an HTTP/2 header-related error. This issue was resolved by configuring the HTTP request to use HTTP/1.1, enabling successful data retrieval.

### Missing Economic Observations

The October 2025 CPI observation was unavailable. Rather than imputing an unsupported value, the analysis incorporated the official published annual CPI measure.

### Temporal Dependence

Autocorrelation diagnostics indicated potential dependence between consecutive annual observations, highlighting the limitations of conventional statistical inference when working with economic time-series data.

## Technologies

- R
- Tidyverse
- dplyr
- tidyr
- ggplot2
- httr
- jsonlite
- REST APIs
- Statistical Modeling
- Time-Series Diagnostics
- R Markdown
- Git and GitHub

## Limitations

- Average hourly earnings do not represent individual or household income.
- Aggregate wage data may obscure differences across occupations and demographic groups.
- CPI measures broad consumer price changes rather than individual household expenses.
- Wage and CPI geographic coverage may differ.
- Annual aggregation may conceal short-term economic fluctuations.
- The limited number of annual observations restricts statistical power.

## Conclusion

Although nominal hourly earnings increased substantially between 2015 and 2025, inflation offset nearly all of these gains in the New York metropolitan area.

The findings demonstrate the importance of evaluating economic progress using inflation-adjusted measures rather than nominal earnings alone.

This project illustrates how publicly available economic data, statistical methods, and reproducible computational workflows can support meaningful analysis of labor market conditions and purchasing power.

## Published Analysis

[View the Complete Analysis on RPubs](https://rpubs.com/zainah/1479207)

## Author

**Zaina Hassan**

Master of Science in Data Science  
CUNY School of Professional Studies

[GitHub Profile](https://github.com/zxinah) |
[Data Science Portfolio](https://github.com/zxinah/portfolio)
