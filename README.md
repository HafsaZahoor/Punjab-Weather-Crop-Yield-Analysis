# Punjab Weather & Crop Yield Analysis (2000–2022)

An agricultural data analytics project focused on exploring the relationship between weather conditions and crop production across Punjab, Pakistan. The project includes an interactive Streamlit dashboard for exploratory analysis and a companion technical report documenting a PySpark and Apache Kafka data-pipeline workflow.

## Project Overview

Agricultural productivity is influenced by several factors, including temperature, rainfall, humidity, and extreme weather events. This project explores these relationships using a district- and crop-level dataset covering **2000–2022**.

The interactive dashboard allows users to filter the dataset and examine crop yield, production, weather patterns, and district-level trends through interactive visualizations and summary metrics.

> **Architecture note:** The Streamlit dashboard in this repository archive loads and analyzes CSV data with **Pandas** and visualizes results with **Plotly**. The accompanying technical report documents a separate **Apache Kafka + PySpark** pipeline workflow. The dashboard does not currently consume data directly from Kafka or PySpark.

## Project Highlights

- Interactive dashboard built with Streamlit.
- Dataset exploration across 23 years (2000–2022).
- Filters for year range, district, crop, and weather-damage level.
- Key performance indicators for total production, average yield, rainfall, and temperature.
- Crop-wise, district-wise, and year-wise analysis.
- Weather-impact exploration and a numerical correlation matrix.
- CSV upload support with required-column validation.
- Download option for the filtered dataset.

## Dataset

**File:** `data/Punjab_Weather_Crop_Yield_2000_2022.csv`

The supplied dataset contains **1,150 records** and **14 columns**, spanning **10 districts** and **5 crop types**.

| Field | Description |
|---|---|
| `Year` | Calendar year (2000–2022) |
| `District` | District in Punjab |
| `Crop` | Crop type |
| `Area_ha` | Harvested area in hectares |
| `Production_tonnes` | Total production in metric tonnes |
| `Yield_t_ha` | Crop yield in tonnes per hectare |
| `Avg_Temp_C` | Average temperature in °C |
| `Rainfall_mm` | Rainfall in millimetres |
| `Humidity_%` | Relative humidity (%) |
| `Rainfall_Deviation_%` | Deviation from historical rainfall average (%) |
| `Temp_Anomaly_C` | Temperature anomaly in °C |
| `Extreme_Events_Count` | Number of extreme weather events |
| `Yield_Change_%` | Percentage change in yield |
| `Weather_Damage_Level` | Weather-damage category |

The dashboard checks for the required columns and converts numeric fields before analysis. Missing values in the key fields `Year`, `District`, `Crop`, and `Yield_t_ha` are excluded during cleaning.

## Dashboard Features

### 1. Overview
- Average crop-yield trend by year.
- Top 10 districts by average yield.
- Total production by crop.

### 2. Crop Analysis
- Average yield by crop.
- Crop-level summary table, including record count, average harvested area, total production, and average yield change.

### 3. Weather Impact
- Temperature-versus-yield scatter plot.
- Average yield by weather-damage category.
- Correlation matrix for numeric agricultural and weather variables.

### 4. District Analysis
- District-wise average yield.
- District summary table with record count, production, rainfall, and temperature.

### 5. Dataset Explorer
- Interactive filtered data table.
- Download filtered records as a CSV file.

### Interactive Filters
Use the sidebar to filter the dashboard by:
- Year range
- District
- Crop
- Weather-damage level

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application programming language |
| Streamlit | Interactive dashboard and user interface |
| Pandas | Data loading, cleaning, filtering, and aggregation |
| Plotly Express | Interactive data visualizations |
| Apache PySpark 3.5.1 | Distributed data processing documented in the companion pipeline report |
| Apache Kafka 3.7.0 (KRaft) | Message streaming documented in the companion pipeline report |
| Matplotlib / Seaborn | Visualizations documented in the companion notebook/report |

## Repository Structure

```text
punjab_bda_streamlit_app/
├── app.py
├── requirements.txt
├── README.md
├── data/
│   └── Punjab_Weather_Crop_Yield_2000_2022.csv
└── .streamlit/
    └── config.toml
```

## Getting Started

### Prerequisites

- Python 3.11 or 3.12
- pip
- Visual Studio Code or another Python IDE

### 1. Clone the repository

```bash
git clone <REPOSITORY_URL>
cd punjab_bda_streamlit_app
```

Replace `<REPOSITORY_URL>` with the HTTPS or SSH URL of your GitHub repository.

### 2. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

If PowerShell prevents environment activation, run the following command for the current user, then activate the environment again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the dashboard

```bash
streamlit run app.py
```

Open the local URL printed in the terminal (normally `http://localhost:8501`).

## Using Your Own Dataset

The dashboard loads the included CSV automatically from the `data/` directory. To analyze another dataset:

1. Open the dashboard.
2. Use **Upload a CSV file** in the sidebar.
3. Select a CSV containing all 14 required columns listed in the Dataset section.
4. Apply the available filters to explore the uploaded data.

The dashboard displays an error if required columns are missing. The filtered dataset can be downloaded from the **Data** tab.

## Data Pipeline — Companion Technical Work

The companion technical report describes an eight-stage workflow:

1. Read the source CSV.
2. Serialize records as JSON through a Kafka producer.
3. Publish records to a Kafka topic.
4. Store and manage messages through a Kafka broker running in KRaft mode.
5. Read Kafka messages with the PySpark Kafka connector.
6. Parse JSON values using an explicit Spark schema.
7. Build a typed Spark DataFrame.
8. Perform exploratory analysis and generate visualizations.

The report identifies Apache PySpark 3.5.1, Apache Kafka 3.7.0 (KRaft), Python 3.12, and a Google Colab environment. Refer to the technical report and notebook for the exact implementation and execution details of that workflow.

## Project Team

- **Muhammad Anas**
- **Hafsa Zahoor**

## Scope and Notes

- The analysis covers the dataset period 2000–2022.
- Dashboard calculations are based on the records currently loaded and the filters selected by the user.
- Correlation indicates statistical association; it does not establish causation.
- The Streamlit application and the Kafka/PySpark pipeline are documented as related project components, but they are not connected as a live end-to-end streaming application in the supplied dashboard code.

## Future Improvements

- Connect the dashboard to a persistent data store or a live streaming output.
- Add automated data-quality checks and a reproducible pipeline execution script.
- Add model-based yield forecasting with clearly documented evaluation metrics.
- Provide deployment configuration and automated tests.

## License

No license has been specified. If you intend to make this repository reusable by others, add an appropriate `LICENSE` file before publishing.
