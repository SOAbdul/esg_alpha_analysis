# ESG Alpha Analysis

This repository examines whether **ESG (Environmental, Social, Governance) scores** impact stock performance. Using a dataset of stock returns and ESG ratings, it explores the relationship between ESG and financial performance.


## Features

- **Data Preprocessing**
  - Load stock return and ESG dataset (`Full data.csv`)
  - Winsorize ESG scores (clip extreme outliers at 10th and 90th percentiles)
  - Extract yearly returns from monthly returns

- **Financial Calculations**
  - Compute yearly stock returns per Ticker
  - Compute benchmark yearly market returns
  - Merge ESG scores with return data

- **Statistical Analysis**
  - Linear regression of ESG vs stock performance
  - Compare ESG-based performance against market returns

- **Visualization**
  - Distribution of ESG scores
  - ESG vs Returns scatterplots
  - ESG–performance trends across years

---

## Project Structure

- `esg_alpha_analysis.ipynb` → Main notebook with the analysis  
- `Full data.csv` → Input dataset  
- `requirements.txt` → Python dependencies 
