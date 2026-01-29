# 🎬 Netflix Movies & TV Shows Data Analysis  

## 📌 Project Overview  

This project performs exploratory data analysis (EDA) and data-driven insights generation on a Netflix movies and TV shows dataset containing 9,800+ titles.
The goal is to understand content trends, genre distribution, popularity patterns, voting behavior, and release-year insights using Python-based data analytics and visualization.

The analysis covers data cleaning, feature engineering, categorical transformation, and visualization to answer key business-style questions about Netflix’s content strategy.

---

## 🗂️ Dataset Details  
Total records: 9,827 (expanded to 25,552 after genre explosion)  

### Features analyzed:  
- Release Year  
- Title  
- Popularity  
- Vote Count  
- Vote Average (categorized)  
- Genre  
 
### Initial inspection confirmed:  
- No missing values  
- No duplicate records  
- Consistent data types after preprocessing   

---

## 🧹 Data Cleaning & Preprocessing  
### Key preprocessing steps included:  
- Converted Release_Date to datetime and extracted year  
- Removed non-analytical columns (Overview, Original_Language, Poster_Url)  

### Categorized Vote_Average into:    
- not_popular, below_avg, average, popular  
- Split multi-genre entries and exploded genres so each movie maps to a single genre per row  
- Cast categorical columns for optimized analysis and memory efficiency   

---

## 📊 Exploratory Data Analysis & Visualizations  
- Used Matplotlib and Seaborn to generate insights-driven visualizations, including:  
- Genre frequency distribution   
- Vote category distribution  
- Popularity trends  
- Release year histogram  
- Highest and lowest popularity titles by genre   

---

## 🔍 Key Insights  
- Drama is the most frequent genre, accounting for 14%+ of total content.  
- Movies categorized as “popular” form approximately 25.5% of the dataset.  
- Spider-Man: No Way Home has the highest popularity score, spanning Action, Adventure, and Science Fiction genres.  
- 2020 recorded the highest number of releases, indicating peak content production.  
- Lower popularity titles were observed across Music, Drama, History, War, and Sci-Fi genres, highlighting diverse performance trends   

---

## 🛠️ Technologies Used  
- Python  
- Pandas & NumPy – Data manipulation  
- Matplotlib & Seaborn – Visualization   
- Jupyter Notebook – Analysis workflow  

---

## 📈 Skills Demonstrated  
- Exploratory Data Analysis (EDA)  
- Data Cleaning & Feature Engineering  
- Categorical Data Handling  
- Data Visualization  
- Analytical Thinking & Insight Generation  

---

## 🚀 How to Run  
```bash 
pip install pandas numpy matplotlib seaborn
```

Open the Jupyter Notebook and run all cells sequentially. 

---

