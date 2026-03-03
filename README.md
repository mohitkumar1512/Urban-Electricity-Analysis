# Lahore Electricity Analysis

Analysis project for Lahore Electricity Distribution Company Limited (LESCO) electricity consumption data.

## Dataset

You can use the Kaggle source dataset: [Lahore Electricity Data](https://www.kaggle.com/datasets/moizali01/lahore-electricity-data)

This project assumes the raw file is already available locally.

## Project Structure

```
lahore-electricity/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/           # Place lesco.csv here
│   └── processed/     # Cleaned data outputs here
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_socioeconomic.ipynb
├── src/
│   └── lesco/
│       ├── __init__.py
│       ├── config.py
│       └── scrape/
│           ├── __init__.py
│           └── scraper.py
└── scripts/
    └── scrape_lesco.py
```

**Note:** Data files (`.csv`) are not included in the repository due to their large size. Download them from Kaggle (link above) or scrape fresh data.

## Quick Start 

1. Install dependencies:

	```bash
	pip install -r requirements.txt
	```

2. Place your raw dataset at:

	```
	data/raw/lesco.csv
	```

3. Open and run notebooks:
	- `notebooks/01_eda.ipynb`
	- `notebooks/02_socioeconomic.ipynb`

4. In `01_eda.ipynb`, run the cleaning section to save:

	```
	data/processed/lesco_long.csv
	```

## Optional: Scraping

If you ever need to collect fresh data from the LESCO site, run:

```bash
python scripts/scrape_lesco.py
```
Note: You might have to adjust the scrapper since lesco website has changed since we collected the dataset.

## Data Period

Analysis covers **August 2022 to July 2023** (12 months).

## Reference Article

- [A Study of Lahore's Electricity Consumption Trends and Insights](https://medium.com/@zubairsalman7/a-study-of-lahores-electricity-consumption-trends-and-insights-feac2ea78a19)