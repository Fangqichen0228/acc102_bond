# U.S. Corporate Bond Credit Risk Analysis (2023–2025)

## 1. Problem & User
This project analyzes credit risk dynamics in the U.S. corporate bond market from 2023 to 2025, helping investors and financial analysts understand credit spread patterns, industry risk differences, and yield-risk relationships using real market data.

## 2. Data
- **Data Source**: WRDS (Wharton Research Data Services), FISD Corporate Bond Database
- **Access Date**: April 23, 2026
- **Core Variables**: credit_rating, yield_to_maturity, credit_spread, industry_sector, year
- **Data Storage**: Raw and cleaned WRDS data are saved in the local `/data` folder

## 3. Methods
- Import required Python libraries including pandas, numpy, wrds, matplotlib and seaborn
- Connect to the official WRDS database to extract real corporate bond data
- Perform data cleaning: remove missing values, filter invalid data and standardize indicators
- Use descriptive statistics to analyze bond risk across rating, industry and year
- Create visualizations including bar charts and line plots to display risk trends
- Summarize quantitative results and investment-related findings

## 4. Key Findings
- Lower credit ratings correspond to higher credit spreads and higher bond yields, showing a clear risk-return trade-off.
- Different industries present significant differences in average credit spread, reflecting heterogeneous sector risk.
- Corporate bond credit spreads gradually changed from 2023 to 2025, showing obvious periodic characteristics.
- Real WRDS market data reveals more realistic risk volatility compared with simulated dummy data.

## 5. How to run
- Install required Python packages including wrds, pandas, matplotlib and seaborn before execution.
- Configure WRDS Access: Update the WRDS_USERNAME variable in the notebook with your valid institutional WRDS account.
- Execute the Notebook: Open and run acc102_bond_analysis.ipynb in Jupyter Notebook.
- View Results: All cleaned datasets, statistics, and visualizations will be saved to the ./data and ./figures folders.

## 6. Product link / Demo
GitHub Repository: https://github.com/Fangqichen0228/ACC102-Bond-Analysis
Interactive Demo: Full analysis workflow is available in acc102_bond_analysis.ipynb, including all data pulls, cleaning steps, and visualizations.

## 7. Limitations & next steps
Limitations: The dataset is limited to 2000 observations for performance, and some advanced bond metrics (e.g., duration, call provisions) are excluded from this analysis.
Next steps: Expand the time range and sample size, add macroeconomic indicators, and adopt more advanced regression models to explore the influencing factors of corporate bond credit risk.