# Netflix Movies and TV Shows Data Exploration and Trend Analysis

# How Has Netflix's Content Library Grown and Changed?

## About Me
I am a freshman learning how Python can be used to explore a real-world dataset.

## My Question
What is the ratio of movies to TV shows on Netflix, and how has the number of annual additions changed over time?

## My Dataset
This dataset (`netflix_titles.csv`) comes from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows). It contains **8,807 titles** and **12 columns**, including title, type, director, cast, country, date added, release year, rating, duration, genres, and description (covering additions from 2008 to September 2021).

## Python Tools
- Python
- pandas
- matplotlib
- seaborn
- scikit-learn

## Results

### Figure 1. Movies vs. TV Shows Distribution
![Movies vs TV Shows](images/type_distribution.png)

In this dataset, **Movies account for 70% (6,131 titles)** while **TV Shows account for 30% (2,676 titles)**. Movies still make up the majority, though TV shows have grown rapidly in recent years.

### Figure 2. Annual Content Additions (2008–2021)
![Annual Growth](images/annual_growth.png)

Netflix experienced rapid global expansion starting in 2016 and reached a peak of **2,016 new titles in 2019**.

### Figure 3. Top 10 Countries and Content Ratings
![Country and Rating](images/country_rating.png)

The **United States (~32%)** and **India (~11%)** are the largest content sources. Most titles are rated **TV-MA (~36%)** and **TV-14 (~25%)**, targeting mature and teen audiences.

## Code I Can Explain

### 1. Read a CSV file
```python
df = pd.read_csv('data/netflix_titles.csv')
