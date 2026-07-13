# Assignment 20: Movie Recommendation System

## Dataset

**Dataset:** TMDB 5000 Movie Dataset

**Source:** Kaggle

https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

### Files Used

* `tmdb_5000_movies.csv`
* `tmdb_5000_credits.csv`

## Technologies Used

* Python
* Pandas
* Scikit-learn
* Streamlit

## Project Features

* Loaded and combined the movie and credits datasets.
* Performed data preprocessing and feature selection.
* Created a combined text feature for each movie.
* Converted text into numerical vectors using TF-IDF.
* Calculated cosine similarity between movies.
* Built a content-based movie recommendation system.
* Developed a simple Streamlit web application.
* Deployed the application using Render.

## How to Run

1. Install the required libraries:

```bash
pip install -r requirements.txt
```

2. Start the Streamlit application:

```bash
streamlit run app.py
```

## GitHub Repository

https://github.com/PRABHU-23GH/GenAI_Ass20.git

## Live Demo

https://genai-asssignements-tutedude.onrender.com/

## What I Learned

* How to clean and prepare movie datasets for building a recommendation system.
* How TF-IDF converts text into numerical features.
* How cosine similarity measures the similarity between movies.
* How a content-based recommendation system suggests movies with similar characteristics.
* How to build and deploy a simple Streamlit application.

## Conclusion

This assignment helped me understand the complete workflow of building a content-based movie recommendation system. I learned how to preprocess the dataset, generate movie similarities using TF-IDF and cosine similarity, and display recommendations through a Streamlit application. Deploying the project on Render also gave me practical experience in sharing a machine learning project online.
