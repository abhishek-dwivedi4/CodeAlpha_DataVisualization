# CodeAlpha_DataVisualization
**CodeAlpha Data Analytics Internship — Task 3: Data Visualization**

A data story — **"Health & Wealth of Nations, 1952–2007"** — built from the Gapminder dataset (142 countries, 1,704 rows). Notebook: `Data_Visualization_Gapminder.ipynb`

![Dashboard](images/dashboard.png)

## Visuals
| # | Chart | What it shows |
|---|---|---|
| 1 | Line chart | Life expectancy by continent over time |
| 2 | Bubble chart | GDP per capita vs life expectancy (2007), bubble = population |
| 3 | Horizontal bar | Biggest gains and declines in life expectancy |
| 4 | Box + strip plot | Spread of life expectancy inside each continent |
| 5 | Stacked area | Population growth by continent |
| — | Dashboard | All key visuals in one image |

## The story
1. World life expectancy rose by about **20 years** (≈49 → 69).
2. Wealth and health are strongly linked (**r ≈ 0.81** with log GDP), and the biggest gains come at low incomes.
3. Progress is not guaranteed: Southern African countries (Zimbabwe, Swaziland) were **worse in 2007 than in 1952**.
4. Health spending gives the biggest return in low-income countries.

## Tools
Python, Pandas, Matplotlib, Seaborn

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Data_Visualization_Gapminder.ipynb
```
Dataset source: Gapminder (via plotly/datasets on GitHub).
