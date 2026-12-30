# Movie Recommendation System

## Project Overview
A Content-Based Movie Recommendation System built using Python and Machine Learning. It recommends similar movies based on genres, keywords, cast, crew, and movie overview.

## Dataset
Used the TMDB 5000 Movie Dataset:
-tmdb_5000_movies.csv
-tmdb_5000_credits.csv

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Jupyter Notebook

## Methodology
1. Data Cleaning and Preprocessing
2. Feature Extraction from genres, keywords, cast, crew, and overview.
3. Feature Engineering by combining selected features into a single tags column.
4. Text preprocessing using Stemming.
5. CountVectorizer for text vectorization.
6. Cosine Similarity for calculating movie similarity.
7. Fuzzy Matching for handling misspelled movie titles.

## How It Works
The user enters a movie title, and the system recommends the top 5 most similar movies based on cosine similarity scores.

## Project Structure
```text
Movie-Recommendation-System/
├── Movie_Recommend.ipynb
├── Movie.csv
├── Credit.csv
├── requirements.txt
└── README.md
```

## How to Run
1. Clone the repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open the Jupyter Notebook.
4. Run all cells sequentially.


Dipika Vishwakarma
