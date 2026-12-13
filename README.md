# EcoPulse AI — Global Inflation and Energy Price Analytics

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![API Integration](https://img.shields.io/badge/API%20Integration-0078D4?style=for-the-badge)
![Economics](https://img.shields.io/badge/Economics-008080?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-6A5ACD?style=for-the-badge)

## Project Overview

EcoPulse AI is an interactive macroeconomic analytics platform designed to investigate the relationship between global inflation and energy price dynamics.

The project integrates economic and financial data through automated APIs, combining Consumer Price Index (CPI) indicators with Brent crude oil prices to explore historical trends, economic volatility, and relationships between energy markets and inflation.

Developed using Python and Streamlit, EcoPulse AI combines economic research, automated data acquisition, exploratory data analysis, statistical visualization, and interactive dashboard development within a unified analytical framework.

## Project Objectives

- Automate the acquisition of macroeconomic and financial data.
- Analyze historical inflation and energy price trends.
- Investigate relationships between Brent crude oil prices and inflation indicators.
- Integrate economic datasets from multiple sources.
- Develop reproducible economic data processing workflows.
- Visualize macroeconomic trends and market volatility.
- Build an interactive Streamlit dashboard for economic analysis.
- Demonstrate the application of computational tools in macroeconomic research.

## Dashboard and Analytical Preview

![EcoPulse AI Economic Analysis](EcoPulse_Analysis_Chart.png)

The visualization provides a comparative view of energy price movements and inflation trends, supporting exploratory analysis of macroeconomic relationships.

## Key Features

- Automated economic data acquisition through APIs.
- World Bank economic indicator integration.
- Brent crude oil price tracking.
- Multi-source economic data integration.
- Time-based data alignment.
- Exploratory economic data analysis.
- Comparative inflation and energy price visualizations.
- Interactive Streamlit dashboard.
- Dynamic timeframe selection.
- Locally stored economic datasets.
- Reproducible Jupyter Notebook-based analysis.

## Data Sources

### 1. World Bank API

The World Bank API provides access to international economic indicators, including Consumer Price Index-related data.

The automated acquisition process reduces reliance on manual dataset downloads and supports periodic updates when new economic observations become available.

**Official Source:** [World Bank Open Data](https://data.worldbank.org/)

### 2. Financial Market Data

Brent crude oil price observations are retrieved through financial data connectors to examine changes in international energy markets.

These observations provide a foundation for investigating relationships between energy price movements and inflation dynamics.

### 3. Integrated Economic Dataset

Economic and energy market observations are combined into a unified analytical dataset for comparative analysis.

| Dataset | Description |
|---|---|
| [Global_Inflation_CPI.csv](Global_Inflation_CPI.csv) | Consumer Price Index-related economic observations |
| [Brent_Crude_Oil_Prices.csv](Brent_Crude_Oil_Prices.csv) | Historical Brent crude oil price observations |
| [EcoPulse_Master_Dataset.csv](EcoPulse_Master_Dataset.csv) | Integrated economic and energy price dataset |

Data availability and update frequency depend on the respective API providers and publication schedules.

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Economic data processing and application development |
| Pandas | Data transformation, merging, and time-based analysis |
| NumPy | Numerical computation |
| Matplotlib | Economic trend visualization |
| Seaborn | Statistical data visualization |
| Requests and API Clients | Automated external data acquisition |
| Streamlit | Interactive dashboard development |
| Jupyter Notebook | Exploratory analysis and methodology documentation |
| World Bank API | Macroeconomic data acquisition |
| Git and GitHub | Version control and project documentation |

## System Architecture

```mermaid
flowchart TD
    A[World Bank API] --> C[Automated Data Acquisition]
    B[Financial Data API] --> C
    C --> D[Data Preparation]
    D --> E[Time-Based Data Alignment]
    E --> F[Integrated Economic Dataset]
    F --> G[Exploratory Data Analysis]
    G --> H[Economic Trend Visualization]
    H --> I[Streamlit Dashboard]
    I --> J[Macroeconomic Insights]
```

## Analytical Methodology

### 1. Automated Data Acquisition

Economic indicators and energy price observations are retrieved programmatically from external data sources.

This approach provides a structured alternative to manual data collection and supports repeatable analytical workflows.

### 2. Data Preparation

Retrieved economic observations are organized into structured datasets suitable for comparative analysis.

The preparation process supports consistent variable representation and integration across different data sources.

### 3. Data Integration

Inflation indicators and Brent crude oil prices are aligned within a common temporal framework.

The integrated dataset enables comparative analysis of macroeconomic trends and energy market movements.

### 4. Exploratory Data Analysis

Exploratory analysis focuses on identifying:

- Historical inflation trends.
- Changes in international energy prices.
- Economic volatility.
- Similarities and differences between economic indicators.
- Potential statistical relationships between energy prices and inflation.

### 5. Economic Relationship Analysis

The project examines how Brent crude oil price movements coincide with changes in inflation indicators.

Energy prices are economically relevant because they can influence transportation, industrial production, logistics, and other production costs.

However, observed statistical associations do not independently establish causal relationships.

### 6. Interactive Dashboard Development

Streamlit provides an interactive interface for exploring economic observations and comparing selected reporting periods.

The dashboard translates analytical outputs into accessible visual information for economic research and decision-support applications.

## Interactive Dashboard Features

| Component | Analytical Function |
|---|---|
| Inflation Analysis | Explore historical economic indicator trends |
| Energy Price Analysis | Examine Brent crude oil price movements |
| Comparative Visualization | Compare economic and energy market dynamics |
| Timeframe Selection | Explore selected historical periods |
| API Integration | Retrieve available updated economic observations |
| Economic Trend Charts | Identify changes and patterns over time |

## Economic Research Framework

EcoPulse AI explores economic concepts relevant to macroeconomic and energy market analysis.

### Cost-Push Inflation

Increasing energy costs can contribute to higher production and transportation expenses, potentially creating inflationary pressures within an economy.

### Energy Market Volatility

Changes in international crude oil prices can influence economic activity, production costs, household expenditure, and financial market conditions.

### Macroeconomic Interdependence

Inflation and energy prices interact with broader economic factors, including exchange rates, monetary policy, aggregate demand, global supply chains, and geopolitical developments.

The project provides an exploratory framework for examining these relationships rather than establishing a complete structural economic model.

## Practical Applications

| Domain | Potential Application |
|---|---|
| Macroeconomic Research | Monitoring and interpreting economic trends |
| Energy Economics | Investigating energy price volatility |
| Financial Analytics | Exploring relationships between economic and market indicators |
| Business Intelligence | Developing economic monitoring dashboards |
| Economic Policy Research | Supporting exploratory policy analysis |
| Market Research | Understanding broader economic conditions |
| Risk Analytics | Investigating exposure to inflation and energy price changes |
| International Economics | Comparing global economic developments |

## Repository Structure

```text
EcoPulse_AI_Project/
├── Brent_Crude_Oil_Prices.csv
├── EcoPulse_Analysis_Chart.png
├── EcoPulse_Core_Engine.ipynb
├── EcoPulse_Master_Dataset.csv
├── Global_Inflation_CPI.csv
├── app.py
└── README.md
```

### File Description

| File | Description |
|---|---|
| `EcoPulse_Core_Engine.ipynb` | API integration, dataset preparation, merging, and exploratory analysis |
| `app.py` | Interactive Streamlit dashboard |
| `EcoPulse_Master_Dataset.csv` | Integrated macroeconomic and energy price dataset |
| `Global_Inflation_CPI.csv` | Economic indicator dataset |
| `Brent_Crude_Oil_Prices.csv` | Brent crude oil price dataset |
| `EcoPulse_Analysis_Chart.png` | Economic analysis visualization |
| `README.md` | Project documentation and execution instructions |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sunbalsharif52/EcoPulse_AI_Project.git
```

### 2. Navigate to the Project Directory

```bash
cd EcoPulse_AI_Project
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

### 4. Install Python Libraries

```bash
python -m pip install pandas numpy matplotlib seaborn streamlit requests notebook ipykernel
```

Install any additional API client libraries imported by the application or notebook.

### 5. Launch the Streamlit Dashboard

```bash
streamlit run app.py
```

Open the local application URL displayed in the terminal, typically:

```text
http://localhost:8501
```

### 6. Explore the Core Analytical Notebook

Open `EcoPulse_Core_Engine.ipynb` using Jupyter Notebook or Visual Studio Code.

The notebook documents the economic data acquisition, integration, and exploratory analysis workflow.

An active internet connection is required for API-based data retrieval. Additional configuration may be required depending on the financial data provider.

## Project Limitations

- Economic indicators may be published at different frequencies and with reporting delays.
- API availability depends on external service providers.
- Consumer Price Index levels and inflation rates are distinct economic measures and must be interpreted appropriately.
- Comparing datasets with different reporting frequencies requires careful temporal alignment.
- Statistical associations do not establish causation.
- Inflation is influenced by multiple macroeconomic factors beyond energy prices.
- Historical economic relationships may change over time.
- The dashboard is intended for analytical and educational purposes rather than investment or official policy recommendations.

## Future Enhancements

- Incorporate GDP growth, exchange rates, interest rates, and unemployment indicators.
- Extend cross-country inflation comparisons.
- Implement lagged correlation analysis.
- Apply time-series stationarity tests.
- Introduce ARIMA and SARIMA forecasting models.
- Develop Vector Autoregression (VAR) models.
- Investigate Granger causality between economic indicators.
- Compare traditional econometric and machine learning forecasting techniques.
- Introduce prediction intervals and systematic forecasting evaluation.
- Integrate automated data refresh scheduling.
- Implement robust API error handling and data validation.
- Deploy the Streamlit application to a cloud platform.
- Develop an expanded macroeconomic intelligence platform.

## Skills Demonstrated

- Python Programming
- Macroeconomic Analysis
- Energy Economics
- Automated API Integration
- Economic Data Acquisition
- Multi-Source Data Integration
- Data Preparation and Transformation
- Exploratory Data Analysis
- Time-Based Data Analysis
- Statistical Data Visualization
- Streamlit Application Development
- Interactive Dashboard Development
- Business Intelligence
- Financial Data Analytics
- Economic Research Methodology
- Git and GitHub

## Data Source Acknowledgement

This project incorporates publicly accessible economic indicators from the World Bank and financial market data obtained through API-based data connectors.

Data remains subject to the applicable source providers' terms and conditions.

## Author

**Sunbal Sharif**

Economics | Data Analytics | Econometrics | Machine Learning | Business Intelligence

Focused on integrating economic theory, statistical modelling, computational techniques, and business intelligence technologies to investigate real-world macroeconomic, financial, and socioeconomic challenges.

**GitHub:** [sunbalsharif52](https://github.com/sunbalsharif52)

---

*Connecting global economic indicators, energy market dynamics, and computational analytics to support data-driven economic research.*


https://github.com/user-attachments/assets/25e4b0ab-a4a4-4d4e-b91d-0c4a150cc25c


