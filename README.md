# Movie Recommendation System

## Project Overview
This project is a Movie Recommendation System built using Python and Machine Learning techniques. It recommends movies based on genre similarity and also provides a popularity-based recommendation method.

## Objectives
- Recommend movies similar to a selected movie.
- Use genre information to calculate movie similarity.
- Apply cosine similarity to identify similar movies.
- Display popular movies using average ratings.
- Understand the limitations of recommendation systems.

## Dataset
This project uses the **MovieLens Latest Small Dataset**, provided by GroupLens Research.

Dataset source: https://grouplens.org/datasets/movielens/latest/

Files used:
- `movies.csv` – Contains movie IDs, titles, and genres.
- `ratings.csv` – Contains user IDs, movie IDs, ratings, and timestamps.

Dataset information:
- 9,742 movies
- 100,836 ratings

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TF-IDF / genre feature processing
- Cosine Similarity

## Recommendation Techniques

### 1. Content-Based Filtering
- Movie genres are converted into numerical feature vectors.
- MultiLabelBinarizer is used to encode genres.
- Cosine similarity calculates similarity between movies.
- The system recommends the five most similar movies.

### 2. Popularity-Based Recommendation
- Average ratings are calculated for each movie.
- Movies with fewer than 50 ratings are excluded.
- Movies are sorted by average rating.
- The highest-rated movies are displayed.

The minimum threshold of 50 ratings helps reduce the influence of movies with very few ratings. This is a project-level choice, not a universal rule.

## How to Run
1. Open the notebook in Google Colab.
2. Run the cells from top to bottom.
3. Load the MovieLens dataset.
4. Generate genre features and the similarity matrix.
5. Call the recommendation function with a movie title.

Example:

```python
recommend("Toy Story (1995)", n=5)
```

For popular movies:

```python
popular_recommend(n=10)
```

## Example Testing
The recommendation system was tested using:

1. Toy Story (1995)
2. Jumanji (1995)
3. Heat (1995)

The recommendations were evaluated by checking whether the suggested movies shared similar genres with the selected movie.

**Add your actual recommendation outputs or screenshots here before submission.**

## Evaluation
The content-based model recommends movies using genre similarity. The popularity-based method identifies highly rated movies with at least 50 ratings.

The system provides useful genre-based recommendations, but it does not understand movie plots, actors, or individual user preferences.

## Cold-Start Problem
The cold-start problem occurs when the system does not have enough information about a new user or a new movie. A new user may not have rated any movies, making it difficult to understand their interests. A new movie may also lack ratings or genre information.

This content-based system can recommend movies to a new user if they select a movie they like. However, a new movie needs genre information before it can be compared effectively.

## Project Structure

```text
Movie-Recommendation-System/
│
├── Movie_Recommendation_System.ipynb
├── README.md
└── .gitignore
```

## Dataset Credit and Usage Terms
The MovieLens dataset is provided by GroupLens Research, University of Minnesota.

Please review the usage conditions in the dataset's included `README.txt` file before redistributing or using the data. The terms restrict commercial or revenue-bearing use without prior permission and require the dataset's conditions to be retained if it is redistributed.

Reference:
Harper, F. M., and Konstan, J. A. (2015). The MovieLens Datasets: History and Context. ACM Transactions on Interactive Intelligent Systems, 5(4).

## Conclusion
This project demonstrates how content-based filtering and popularity-based recommendations can be implemented using Python. It provides a foundation for understanding movie recommendation systems and similarity-based machine learning techniques.
