# Global GDP (2020–2025) — SQL Analysis

## Dataset
- **Source:** Kaggle – GDP per Country 2020–2025  
- **Import notes:** Loaded CSV into MySQL Workbench as table `2020-2025`

## Questions & Where to Find Answers
1. **Top 5 countries by GDP in 2025**  
   - SQL: `sql/top_5_gdp_2025.sql`  
   - Result: `results/top_5_gdp_2025.csv`

2. **Top 10 countries with the highest growth (2020→2025)**  
   - SQL: `sql/growth_top10.sql`  
   - Result: `results/growth_top10.csv`  
   - *Metric:* (`2025` - `2020`) sorted DESC.

3. **Top 10 countries by GDP in 2023**  
   - SQL: `sql/top_10_2023.sql`  
   - Result: `results/top_10_2023.csv`

4. **Average GDP in 2025 (global mean)**  
   - SQL: `sql/avg_gdp_2025.sql`  
   - Result: `results/avg_gdp_2025.csv`

5. **Worst 3 performers over five years**  
   - SQL: `sql/worst_3_gdp.sql`  
   - Result: `results/worst_3_gdp.csv`  
   - *Metric:* (`2025` - `2020`) sorted ASC.

6. **Global GDP totals: 2020 vs 2025**  
   - SQL: `sql/total_gdp_2020_2025.sql`  
   - Result: `results/total_gdp_2020_2025.csv