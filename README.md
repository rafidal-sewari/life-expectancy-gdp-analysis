# Life Expectancy & GDP Analysis: A Machine Learning Approach

## Project Overview

This project investigates the relationship between a country's economic prosperity (GDP per capita) and its population's life expectancy, while accounting for regional factors. Using machine learning techniques, we built a predictive model to forecast life expectancy based on economic development and geographic characteristics.

**Key Finding**: Our LASSO regression model achieved an evaluation RMSE of 3.64 years, indicating strong predictive capability across diverse global datasets.

## Research Questions

- How do a country's location (region) and GDP per capita impact life expectancy?
- Can we predict life expectancy using economic indicators and regional characteristics?
- What is the relative importance of economic development versus geographic factors?

## Dataset

This analysis combines two publicly available datasets:

1. **Maddison Project Database** — Historical GDP per capita estimates (1950–present)
2. **United Nations World Population Prospects** — Life expectancy data by country and year (1950–present)

### Data Summary
- **Original observations**: 21,586 (GDP) + 18,722 (Life expectancy)
- **Final dataset**: 11,545 observations across multiple countries and decades
- **Time period**: 1950–2022
- **Missing data**: Removed observations missing both GDP and life expectancy; retained observations with at least one valid measure

### Data Processing

Income and life expectancy categories were created as follows:

- **Income Levels**: Low (<$2,000), Medium (<$8,000), High (≥$8,000)
- **Life Expectancy Categories**: Low (<55 years), Medium (<70 years), High (≥70 years)

## Methods

### Exploratory Analysis
- Geographic maps comparing GDP and life expectancy categories in 2022
- Time-series visualization of life expectancy trends by region (1950–2022)

### Predictive Model: LASSO Regression

We employed **LASSO (Least Absolute Shrinkage and Selection Operator)** regression for its ability to:
- Handle high-dimensional data through automatic variable selection
- Prevent overfitting via L1 regularization
- Provide interpretable coefficient estimates

**Model Specification**:
```
life_expectancy ~ 
  poly(Year, 2, raw = TRUE) * gdp_per_capita +
  poly(Year, 2, raw = TRUE) * Region +
  gdp_per_capita * Region +
  gdp_category +
  Entity
```

**Key Features**:
- Quadratic time trends to capture non-linear growth over time
- GDP × Region interactions to account for varying economic returns across geographies
- Country fixed effects (Entity) to control for unobserved time-invariant heterogeneity

**Model Selection**:
- 10-fold cross-validation on training set (90% of data)
- Held-out evaluation sample (10% of data)
- Optimal lambda selected to minimize CV error

## Results

### Evaluation Metrics
- **Training RMSE**: Decreases with increasing model complexity
- **Test RMSE (CV)**: U-shaped relationship with complexity, indicating optimal λ
- **Evaluation RMSE (10% holdout)**: **3.64 years**

### Key Findings

1. **Geographic Disparities**: Sub-Saharan Africa shows persistently low life expectancy and GDP despite global improvements since 1950

2. **Regional Trends**: All regions show increasing life expectancy over time, with North America demonstrating the steepest growth

3. **Economic-Health Link**: Medium life expectancy countries often overlap with low-to-medium GDP countries, suggesting strong economic-health correlation

4. **Predictive Power**: Model predictions deviate by ~3.64 years on average, indicating robust predictive capability across diverse countries

## Files in This Repository

```
├── Final_Project_EC242.Rmd          # Main R Markdown analysis
├── gdp-per-capita-maddison-project-database.csv
├── life-expectancy-unwpp.csv
├── README.md                         # This file
└── .gitignore
```

## Requirements & Dependencies

### R Version
- R 4.0+

### Required Libraries
```r
dplyr           # Data manipulation
ggplot2         # Data visualization
sf              # Spatial features
rnaturalearth   # Natural Earth geographic data
rnaturalearthdata # Natural Earth data
countrycode     # Country code conversion
glmnet          # LASSO & elastic net regression
Matrix          # Sparse matrix operations
```

### Installation
To install all dependencies, run:
```r
packages <- c("dplyr", "ggplot2", "sf", "rnaturalearth", 
              "rnaturalearthdata", "countrycode", "glmnet", "Matrix")
install.packages(packages)
```

## How to Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/life-expectancy-gdp-analysis.git
   cd life-expectancy-gdp-analysis
   ```

2. **Open R or RStudio** and set your working directory:
   ```r
   setwd("path/to/life-expectancy-gdp-analysis")
   ```

3. **Run the analysis**:
   ```r
   # Option A: Knit the R Markdown file
   rmarkdown::render("Final_Project_EC242.Rmd", output_format = "pdf_document")
   
   # Option B: Source the file in R
   source("Final_Project_EC242.Rmd")
   ```

4. **Output**: A PDF report with all figures, tables, and results will be generated.

## Visualizations

The analysis includes the following figures:

- **Figure 1**: Global map of life expectancy categories (2022)
- **Figure 2**: Global map of GDP categories (2022)
- **Figure 3**: Life expectancy trends by region over time (1950–2022)
- **Figure 4**: Train vs. test RMSE across model complexity (LASSO)

## Authors

- Daniel Lane
- Rafid Al-Sewari
- Alveera Ahmed

## License

This project is provided as-is for educational and research purposes.

## References

- **Maddison Project Database**: Bolt, J., Inklaar, R., de Jong, H., & van Zanden, J. L. (2018). Rebasing 'Maddison': new income comparisons and the shape of long-run economic development.
- **United Nations World Population Prospects**: UN Department of Economic and Social Affairs, Population Division.

## Contact & Questions

For questions or suggestions about this analysis, feel free to open an issue on the GitHub repository.

---

**Last Updated**: May 2026
