# MOVIE RECOMMENDATION SYSTEM USING MACHINE LEARNING

## Project Overview
This project is a Python-based Movie Recommendation System that recommends similar movies using Content-Based Filtering, TF-IDF Vectorization, and Cosine Similarity.

## Objective
The main objective of this project is to recommend movies similar to a movie entered by the user by analyzing movie features such as genres, keywords, tagline, cast, and director.

## Technologies Used
- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- Difflib

## Dataset Information
- Total Movies: 4,803
- Total Columns: 24
- Dataset includes movie details such as genres, keywords, tagline, cast, director, and other information.

## Methodology
1. Load the movie dataset using Pandas.
2. Select important features: genres, keywords, tagline, cast, and director.
3. Handle missing values by replacing them with empty strings.
4. Combine the selected features into a single column.
5. Convert text data into numerical features using TF-IDF Vectorization.
6. Calculate movie similarity using Cosine Similarity.
7. Use `difflib.get_close_matches()` to handle approximate movie-title spelling.
8. Generate and display similar movie recommendations.

## Model Details
- Recommendation Approach: Content-Based Filtering
- Feature Extraction: TF-IDF Vectorization
- Similarity Technique: Cosine Similarity
- TF-IDF Matrix Shape: 4803 × 7474
- Cosine Similarity Matrix Shape: 4803 × 4803

## Sample Results
**Test Case 1**
- Input Movie: Iron Man
- Matched Movie: Iron Man
- Recommendations Generated: 29

**Test Case 2**
- Input Movie: bat man
- Matched Movie: Batman
- Recommendations Generated: 29

## Project Files
1. `MOVIE_RECOMMENDATION_PPT.pdf` – Project presentation.
2. `MOVIE_RECOMMENDATION_SOURCE_CODE.pdf` – Source code with output screenshots.
3. `MOVIE_DATASET.csv` – Movie dataset.
4. `MOVIE_RECOMMENDATION_NOTEBOOK.ipynb` – Complete Python implementation.
5. `README.md` – Project documentation.

## How to Run
1. Download or clone this repository.
2. Open `MOVIE_RECOMMENDATION_NOTEBOOK.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the dataset file `MOVIE_DATASET.csv` when required.
4. Run the notebook cells in sequence.
5. Enter a movie name to generate similar movie recommendations.

## Conclusion
The Movie Recommendation System successfully recommends similar movies using content-based filtering, TF-IDF vectorization, and cosine similarity. The system also supports approximate movie-title matching to make movie searches more convenient.

## Internship Information
- Organization: Naviotech Solution Pvt. Ltd.
- Domain: Artificial Intelligence (AI)
- Project: Movie Recommendation System Using Machine Learning
