# Data Description

## Dataset Overview
This analysis uses a global video game sales dataset that contains sales information for individual game titles across multiple geographic regions.

Each row in the dataset represents a single video game title, with sales figures reported in millions of copies sold.

The dataset is suitable for analyzing market size, sales distribution, and revenue concentration across regions and titles.

---

## Key Columns

- **NA_Sales**  
  Sales in North America (in millions of copies).

- **EU_Sales**  
  Sales in Europe (in millions of copies).

- **JP_Sales**  
  Sales in Japan (in millions of copies).

- **Other_Sales**  
  Sales in other regions (in millions of copies).

- **Global_Sales**  
  Total global sales, calculated as the sum of regional sales.

---

## Data Characteristics

- Sales values are continuous and non-negative.
- A large proportion of games have very low or zero sales in certain regions.
- The distribution of sales is highly right-skewed, with a small number of games achieving very high sales.
- Global_Sales is dominated by performance in North America and Europe.

---

## Assumptions & Limitations

- Sales figures are assumed to be accurate and comparable across regions.
- The dataset does not account for marketing spend, release timing, or platform differences.
- Sales are aggregated at the title level and do not reflect profitability or costs.
- The analysis focuses on descriptive patterns rather than causal inference.

---

## Usage in This Analysis

The dataset is used to:
- Compare total revenue contributions by region
- Examine sales distribution and skewness
- Evaluate differences between average and median performance
- Measure revenue concentration using Pareto (80/20-style) analysis
