# Los Angeles Crime Analysis

## Project Overview

This project focuses on exploratory data analysis (EDA) of crime records in Los Angeles, California, using Python. The analysis aims to identify patterns in crime occurrences based on time, geographical areas, and victim age groups.

The project was developed as part of the **DataCamp Data Science learning program**.

## Dataset

The project uses the `crimes.csv` dataset, which is a modified version of publicly available data from **Los Angeles Open Data**.

- **Total Records:** 185,715
- **Total Columns:** 12
- **Crime Date Range:** January 2020 – July 2023

### Dataset Features

| Column | Description |
|---|---|
| `DR_NO` | Division of Records Number |
| `Date Rptd` | Date the crime was reported |
| `DATE OCC` | Date the crime occurred |
| `TIME OCC` | Time the crime occurred |
| `AREA NAME` | LAPD geographical area |
| `Crm Cd Desc` | Description of the crime |
| `Vict Age` | Age of the victim |
| `Vict Sex` | Gender of the victim |
| `Vict Descent` | Descent of the victim |
| `Weapon Desc` | Description of the weapon used, if applicable |
| `Status Desc` | Status of the crime investigation |
| `LOCATION` | Street address where the crime occurred |

## Objectives

The analysis addresses three main questions:

1. **Peak Crime Hour:** At what hour do crimes occur most frequently?
2. **Night Crime Locations:** Which LAPD area has the highest number of crimes committed between 10 PM and 3:59 AM?
3. **Victim Age Distribution:** How are crime incidents distributed across different victim age groups?

## Analysis and Key Findings

### 1. Peak Crime Hour

The occurrence time was extracted from the `TIME OCC` column to identify the hour with the highest number of reported incidents.

- **Peak Crime Hour: 12 PM (Noon)**

A count plot was created using Seaborn to visualize the distribution of crimes throughout the day.

### 2. Night Crime Analysis

Night-time crimes were filtered using the following hours:

- 22:00
- 23:00
- 00:00
- 01:00
- 02:00
- 03:00

The incidents were grouped by `AREA NAME` to identify the area with the highest number of night-time crimes.

- **Area with the highest night-time crime volume: Central**

### 3. Victim Age Distribution

Victims were divided into seven age groups using `pandas.cut()`:

| Age Group | Number of Incidents |
|---|---:|
| 0–17 | 4,528 |
| 18–25 | 28,291 |
| 26–34 | 47,470 |
| 35–44 | 42,157 |
| 45–54 | 28,353 |
| 55–64 | 20,169 |
| 65+ | 14,747 |

The **26–34 age group** has the highest number of recorded incidents among the defined age categories.

## Technologies and Libraries

The project uses the following Python libraries:

- **Python** – Main programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Interactive analysis environment

## Project Structure

```text
LACrimeAnalysis/
│
├── crimes.csv
├── notebook.ipynb
├── la_skyline.jpg
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/LACrimeAnalysis.git
```

2. Navigate to the project directory:

```bash
cd LACrimeAnalysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `notebook.ipynb` and run the cells sequentially.

Make sure `crimes.csv` is located in the same directory as the notebook.

## Disclaimer

This project is intended for educational and exploratory data analysis purposes. The findings represent patterns within the provided dataset and should not be interpreted as definitive measures of actual crime rates or individual risk.

## Acknowledgements

- **DataCamp** – Project framework and learning materials.
- **Los Angeles Open Data** – Original public data source.

