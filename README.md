# Zomato Restaurant Exploratory Data Analysis

An exploratory data analysis of Zomato restaurant listings in India using Python, Pandas, Matplotlib, and Seaborn.

## Dataset

The source dataset is the Indian restaurants dataset from Zomato. Download `Indian-Resturants.csv` from [Google Drive](https://drive.google.com/file/d/1rEkayuF89_5yodom5v1MQdpX2x2BKs3U/view) and place it in the project directory.

> The dataset used to generate the saved notebook outputs contains a subset of Indian cities. The findings below describe that notebook's cleaned dataset and should not be interpreted as a complete national market analysis.

## Project Overview

The notebook examines restaurant chains, establishment types, cities, cuisines, highlights, ratings, costs, and customer engagement.

## Analysis Performed

- Data loading and duplicate removal
- Missing-value handling
- Restaurant chain analysis
- Establishment and city analysis
- Cuisine and highlight analysis
- Rating and cost distributions
- Price-versus-rating analysis
- Correlation analysis

## Key Findings in the Saved Notebook

- 17,809 restaurant rows are present before duplicate removal.
- 4,677 unique restaurants remain after deduplicating on `res_id`.
- Domino's Pizza is the largest restaurant chain in the saved dataset.
- Quick Bites and Casual Dining are the largest establishment categories.
- North Indian is the most common cuisine.
- Delivery, takeaway, indoor seating, and digital payment options are prominent restaurant highlights.
- Most restaurants fall in the lower-to-mid cost range.
- Restaurant cost and price range are strongly correlated.
- Higher dining costs do not necessarily produce higher ratings.

## Project Files

- `ZomatoEDA.ipynb` - Data cleaning and exploratory analysis
- `requirements.txt` - Python dependencies

## Getting Started

1. Create and activate a Python environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Place the dataset in the project directory as `Indian-Resturants.csv`.
4. Open `ZomatoEDA.ipynb` and run all cells.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- WordCloud
- Jupyter Notebook

## Author

**Saurabh Shukla**
Aspiring Data Analyst | Python | SQL | Power BI | Excel
