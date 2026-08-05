# Automated Crypto Market Analytics & API Pipeline

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)

An end-to-end Python data pipeline that extracts live financial market metrics from REST APIs, normalizes nested JSON payloads, performs automated data cleaning and feature engineering, generates exploratory visualizations, and appends unique records to an analytical data lake.

---

## Key Features & Architecture
- **API Extraction:** Fetches real-time market metrics from CoinGecko REST API using `requests`.
- **JSON Normalization:** Flattens nested JSON structures into tabular pandas DataFrames.
- **Data Hygiene:** Handles null values, renames columns to standardized snake_case, converts ISO timestamps, and calculates custom financial liquidity metrics.
- **Exploratory Analytics:** Analyzes market concentration, top gainers, price spreads, and volume-to-market-cap turnover ratios.
- **Visualizations:** Publication-grade charts using `seaborn` and `matplotlib` (bar charts, box plots, histograms, scatter plots, heatmaps).
- **Automated Data Lake:** Append-only CSV storage engine equipped with compound key deduplication to track historical changes without data corruption.
- **Defensive Engineering:** Includes retry loops and `try-except` blocks for network resilience.

---

## 🏗️ Project Architecture

```mermaid
flowchart TD

A["Public REST API<br>CoinGecko"]
B["HTTP GET Request<br>Python Requests"]
C["JSON Response<br>Nested Data"]
D["JSON Normalization"]
E["Pandas DataFrame"]
F["Data Cleaning"]
G["Analysis Ready Dataset"]
H["Exploratory Data Analysis"]
I["Data Visualization"]
J["Export CSV or Excel"]
K["Automation Script"]
L["Historical Dataset"]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G

G --> H
G --> I
G --> J

J --> K
K --> L
```
## Workflow Diagram
```text
[CoinGecko API] -> [Requests HTTP GET] -> [JSON Normalization] 
                -> [Data Cleaning & Feature Engineering] 
                -> [EDA & Visualizations] -> [Deduplicated Data Lake Storage]

```

## 🛠️ Technologies Used

| Category | Technologies |
|----------|--------------|
| **Programming Language** | Python 3.8+ |
| **Data Extraction** | requests, json |
| **Data Processing** | pandas, numpy |
| **Data Visualization** | matplotlib, seaborn |
| **Data Storage & Utilities** | datetime, os, openpyxl |
| **Development Environment** | Jupyter Notebook |
| **Data Source** | CoinGecko Public REST API |

---

## 🚀 Quickstart

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Automated-API-Data-Analytics-Pipeline.git
```

### 2️⃣ Navigate to the Project Folder

```bash
cd Automated-API-Data-Analytics-Pipeline
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Launch Jupyter Notebook

```bash
jupyter notebook Automated_API_Analytics_Project.ipynb
```

### 5️⃣ Run the Notebook

Execute each cell sequentially to:

- 📡 Extract live cryptocurrency market data from the CoinGecko API
- 🧹 Clean and preprocess the dataset
- 📊 Perform exploratory data analysis (EDA)
- 📈 Generate insightful visualizations
- 💾 Export cleaned data to CSV
- 🤖 Simulate an automated data pipeline with historical data storage

---

## 📦 Output Files

Running the notebook will generate the following files:

| File | Description |
|------|-------------|
| `cleaned_crypto_market_data.csv` | Cleaned snapshot of the latest API data |
| `crypto_historical_datalake.csv` | Appended historical dataset for trend analysis |
| `outputs/*.png` | High-quality visualizations generated during EDA |

---

## 📌 Requirements

Install all required Python libraries using:

```bash
pip install -r requirements.txt
```

The project uses:

- requests
- pandas
- numpy
- matplotlib
- seaborn
- openpyxl

## 📊 Sample Visualization Insights

The pipeline automatically generates high-quality visualizations to help analyze cryptocurrency market trends and exports them to the **`outputs/`** directory.

Generated visualizations include:

- 📈 **Top 10 Cryptocurrencies by Market Capitalization**
- 📊 **24-Hour Price Change Distribution**
- 📉 **Trading Volume vs. Market Capitalization Scatter Plot**
- 🔥 **Feature Correlation Heatmap**

These visualizations demonstrate how exploratory data analysis (EDA) can uncover trends, relationships, and patterns within real-world API data.

---

## 🚀 Future Improvements

Planned enhancements for future versions of this project include:

- [ ] Store historical data in a PostgreSQL database instead of CSV files.
- [ ] Build an interactive Streamlit dashboard for real-time cryptocurrency analytics.
- [ ] Automate daily data collection using Apache Airflow.
- [ ] Deploy the pipeline on AWS or another cloud platform.
- [ ] Integrate multiple cryptocurrency APIs for richer market insights.
- [ ] Add unit tests and logging for production-ready reliability.
- [ ] Containerize the project using Docker.
- [ ] Schedule automated updates with GitHub Actions or cron jobs.

---

## 👨‍💻 Author

**Aadhya**  
Aspiring Data Analyst | AI & ML Engineering Student

---

## 🙏 Acknowledgments

- **Data Source:** CoinGecko Public API
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Requests
- **Development Environment:** Jupyter Notebook
- **Inspiration:** Built as an end-to-end Data Analytics portfolio project to demonstrate API integration, data cleaning, exploratory data analysis, visualization, and automation workflows.

---

