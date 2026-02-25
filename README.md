# 🎬 Netflix Content Strategy Analysis

![download](https://user-images.githubusercontent.com/103982094/209927060-8c7923cd-1c36-40ac-a7a6-c16ff7f9192f.png)

## 📌 Project Overview

This project performs an exploratory data analysis (EDA) on Netflix's content library to uncover trends in content type, ratings, countries of origin, popular genres, top cast members, and prolific directors. The dataset contains over **6,200 titles** spanning movies and TV shows added to Netflix from 2008 to 2021.

The goal is to understand how Netflix has shaped its content strategy over the years — what it produces, who it features, and where in the world it sources its content from.

---

## 📂 Dataset

- **Source:** [Netflix Movies and TV Shows – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **File:** `netflix_titles.csv`
- **Records:** 6,235 titles
- **Columns:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading, cleaning, manipulation |
| NumPy | Numerical operations |
| Matplotlib | Static visualizations |
| Seaborn | Statistical plots |
| WordCloud | Text-based visual analysis |

---

## 🔍 Analysis Performed

### 1. Data Cleaning
- Checked for and handled null values
- Removed duplicate records
- Converted `date_added` to proper datetime format
- Extracted `day`, `month`, and `year` from the date column

### 2. Content Type Distribution
- Compared the volume of **Movies vs. TV Shows** using count plots and a pie chart
- Movies make up the majority of Netflix's library

### 3. Rating Analysis
- Visualized the distribution of content ratings (TV-MA, TV-14, TV-PG, R, PG-13, etc.)
- Explored the **relationship between content type and rating** to see which ratings dominate in Movies vs. TV Shows

### 4. Word Cloud Visualizations
- **Countries:** Identified which countries produce the most Netflix content
- **Cast:** Highlighted the most frequently appearing actors across the platform
- **Directors:** Revealed the most prolific directors on Netflix
- **Categories/Genres:** Showed the most common genre tags across all titles

---

## 📊 Key Visualizations

- 📈 Count plot — Movies vs. TV Shows
- 🥧 Pie chart — Content type distribution
- 📊 Count plot — Rating distribution
- 🔗 Grouped bar chart — Rating vs. Content Type
- ☁️ Word clouds — Country, Cast, Directors, Categories

---

## 💡 Key Insights

- **Movies dominate** Netflix's library, making up roughly 70% of all titles
- **TV-MA** is the most common rating, indicating Netflix heavily targets adult audiences
- **United States, India, and the United Kingdom** are the top content-producing countries
- Genre tags like **International Movies, Dramas, and Comedies** appear most frequently across the platform
- A small group of directors and cast members appear repeatedly, suggesting Netflix builds long-term relationships with certain creators

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/netflix-content-strategy-analysis.git
   cd netflix-content-strategy-analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn wordcloud
   ```

3. Open the notebook:
   ```bash
   jupyter notebook Netflix_Data_Analysis.ipynb
   ```

4. Make sure `netflix_titles.csv` is in the same directory as the notebook, or update the file path in the first cell.

---

## 📁 Project Structure

```
netflix-content-strategy-analysis/
│
├── Netflix_Data_Analysis.ipynb   # Main analysis notebook
├── netflix_titles.csv            # Dataset
├── netflix_banner.png            # Project banner image
└── README.md                     # Project documentation
```

---

## 👤 Author

**Lokesh Pandey**  
Data Analyst | Python | SQL | Power BI  
📧 [Pandeylokesh87@gmail.com]  
🔗 [LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
