 Movie Recommendation System

Cognevance Technologies – Level 1 AI/ML Project

 Project Overview
This project builds a Movie Recommendation System using Python and Collaborative Filtering. It analyzes movie ratings and user preferences to recommend movies that users may enjoy.

 Project Objectives
- Clean and preprocess movie rating data.
- Analyze user ratings and movie genres.
- Build a collaborative filtering recommendation algorithm.
- Generate personalized movie recommendations.
- Evaluate recommendation system performance.
- Visualize movie trends and results.

 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

Dataset
The project uses the MovieLens Latest Small dataset.

Dataset files:
- movies.csv
- ratings.csv
- movies_clean.csv
- ratings_clean.csv

 Project Workflow

1. Data Collection – Collected MovieLens movie and rating data.
2. Data Cleaning – Removed missing values and duplicate records.
3. Exploratory Data Analysis – Analyzed rating distributions, popular movies, and genres.
4. Recommendation Algorithm – Implemented user-based collaborative filtering using cosine similarity.
5. Model Evaluation – Evaluated the system using MAE, RMSE, and coverage.
6. Visualization – Created charts and recommendation result files.

 Model Evaluation Results

| Metric | Result |
|---|---:|
| MAE | 0.7449 |
| RMSE | 0.9648 |
| Coverage | 95.91% |

These are the results obtained during this project's evaluation run.

Project Structure

cognevance_MovieRecommendationSystem/

│
├── dataset/
│   ├── movies.csv
│   ├── ratings.csv
│   ├── movies_clean.csv
│   └── ratings_clean.csv
│
├── outputs/
│   ├── model_performance.png
│   ├── movie_genre_analysis.png
│   ├── rating_distribution.png
│   ├── top_10_popular_movies.png
│   └── recommendation results
│
├── report/
│   └── Project_Report.pdf
│
├── Movie_Recommendation_System.ipynb
├── README.md
└── requirements.txt

 How to Run
1. Download or clone this repository.
2. Open `Movie_Recommendation_System.ipynb` in Google Colab.
3. Upload or provide the required dataset files.
4. Run the notebook cells in order.
5. View the recommendation results and visualizations.

Author -
Divya Hile

Conclusion
This project demonstrates how collaborative filtering can be used to build a personalized movie recommendation system using Python and machine learning techniques.
