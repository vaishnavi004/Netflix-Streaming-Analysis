# 🎬 Netflix Streaming Analysis — EDA with Python

An end-to-end Exploratory Data Analysis (EDA) project on Netflix's content library, covering catalogue composition, content growth trends, genre preferences, country-wise production, and audience rating patterns using **Pandas**, **Matplotlib**, **Seaborn**, and **Plotly**.

---

## 📌 Problem Statement

Netflix hosts thousands of titles across movies and TV shows spanning multiple countries, genres, and audience ratings. The challenge is to extract meaningful business intelligence from this raw catalogue data — understanding what kind of content dominates the platform, how the library has grown over time, which countries and genres lead production, and what audience ratings are most prevalent.

---

## 📊 KPIs Tracked

| # | KPI | Description |
|---|-----|-------------|
| 1 | **Total Titles** | Total number of movies and TV shows available in the dataset |
| 2 | **Movies vs TV Shows** | Count and percentage split between the two content types |
| 3 | **Content Added Per Year** | Number of titles added to Netflix each calendar year |
| 4 | **Top Producing Countries** | Top 10 countries by number of titles produced |
| 5 | **Content Rating Distribution** | Breakdown of titles by audience rating (TV-MA, TV-14, PG-13, etc.) |
| 6 | **Top Genres** | Top 10 genres by title count across the full catalogue |
| 7 | **Average Movie Duration** | Mean runtime of all movies in minutes |
| 8 | **TV Shows by Seasons** | Distribution of TV shows grouped by number of seasons |

---

## 📈 Charts & Visualisations

| Chart | What It Shows |
|-------|---------------|
| **Movies vs TV Show Distribution** | Bar chart comparing total counts of movies and TV shows — movies dominate the catalogue |
| **Content Added Over Time** | Line chart showing year-by-year additions — Netflix saw rapid expansion post-2016 |
| **Top 10 Genres** | Bar chart of the most common genres — Drama and International Movies lead |
| **Top 10 Producing Countries** | Bar chart of countries by content volume — the US produces the largest share |
| **Content Rating Distribution** | Bar chart of audience ratings — TV-MA and TV-14 are the most common |
| **Movie Duration Distribution** | Histogram of movie runtimes — majority cluster between 80–100 minutes |
| **TV Shows by Number of Seasons** | Bar chart showing most Netflix TV shows have only one season |
| **Release Year vs Year Added (Growth Analysis)** | Scatter plot comparing when content was released vs when it was added to Netflix |

---

## 🛠️ Tech Stack

- **Python 3.x**
- **Pandas** — data loading, cleaning, and aggregation
- **NumPy** — numerical operations and conditional transformations
- **Matplotlib** — static bar charts and histograms
- **Seaborn** — styled statistical plots
- **Plotly Express** — interactive bar, line, histogram, and scatter charts

---

## 📁 Project Structure

```
netflix-streaming-analysis/
│
├── Netflix_Streaming_Analysis.ipynb   # Main Jupyter Notebook with EDA
├── NetFlix.csv                         # Source dataset (not included — add your own)
└── README.md                           # Project documentation
```

> ⚠️ The raw dataset (`NetFlix.csv`) is not included in this repository. You can use the Netflix Movies and TV Shows dataset available on [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows). Key columns used: `title`, `type`, `country`, `date_added`, `rating`, `duration`, `genres`, `show_id`.

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/netflix-streaming-analysis.git
   cd netflix-streaming-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn plotly
   ```

3. **Add the dataset**  
   Place `NetFlix.csv` in the root directory (or update the file path in the notebook).

4. **Launch the notebook**
   ```bash
   jupyter notebook Netflix_Streaming_Analysis.ipynb
   ```

---

## 💡 Key Insights

- **Movies dominate** Netflix's catalogue, significantly outnumbering TV shows.
- Netflix experienced a **sharp content expansion after 2016**, adding thousands of titles annually.
- **Drama and International Movies** are the most represented genres on the platform.
- The **United States** is the single largest content-producing country on Netflix.
- **TV-MA and TV-14** are the most common content ratings, reflecting a predominantly adult-oriented library.
- Most Netflix movies run **between 80–100 minutes**, consistent with standard feature-length conventions.
- The **majority of TV shows have only one season**, suggesting many titles are either limited series or were not renewed.
- Many older titles were added to Netflix well after their original release, showing the platform's strategy of **acquiring back-catalogue content** alongside new releases.

---

## 🙋 About

This project was built as part of a data analytics learning journey, focusing on real-world EDA workflows — from raw data ingestion and cleaning to multi-dimensional visual storytelling.

Feel free to fork, explore, or raise issues!

---

*Built with ❤️ using Python & Jupyter*
