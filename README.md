# 🎬 Movie Recommendation System

A content-based movie recommendation system built using Python and Machine Learning. The application recommends similar movies based on genres and user-generated tags using TF-IDF Vectorization and Cosine Similarity.

## 📌 Project Overview

This project aims to recommend movies to users based on their selected movie. It analyzes movie genres and tags, converts textual information into numerical representations, and calculates similarity scores to identify relevant recommendations.

## 🚀 Features

- Content-based movie recommendations
- TF-IDF text vectorization
- Cosine similarity calculation
- Movie genre analysis
- Movie ratings and rating counts
- Interactive Gradio interface
- Genre-overlap evaluation

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Gradio

## 📂 Dataset

MovieLens Latest Small dataset by GroupLens Research.

Dataset includes:
- Movies
- User ratings
- Movie tags

Dataset source: https://grouplens.org/datasets/movielens/

## ⚙️ Methodology

1. Dataset collection and preprocessing
2. Exploratory Data Analysis
3. Combining movie genres and tags
4. TF-IDF Vectorization
5. Cosine Similarity calculation
6. Movie recommendation generation
7. Model evaluation
8. Interactive application development

## 🧠 Recommendation Algorithm

**TF-IDF Vectorization:** Converts movie-related textual features into numerical vectors.

**Cosine Similarity:** Calculates similarity between movie feature vectors.

The system returns the five most similar movies for a selected movie.

## 📊 Evaluation

The recommendation engine is evaluated using genre overlap (Jaccard similarity) and TF-IDF similarity scores.

## ▶️ How to Run

1. Open the Google Colab notebook.
2. Run the notebook cells sequentially.
3. Download and load the MovieLens dataset.
4. Build the recommendation engine.
5. Launch the Gradio application.
6. Select a movie and explore recommendations.

## 📁 Project Structure

```text
Movie-Recommendation-System/
├── Movie_Recommendation_System.ipynb
├── README.md
├── requirements.txt
├── screenshots/
│   ├── interface.png
│   └── recommendations.png
└── LICENSE
```

## 🔮 Future Improvements

- Integrate movie posters using a movie database API.
- Improve recommendations using additional movie metadata.
- Implement collaborative filtering.
- Develop a standalone web application.
- Deploy the application online.

## 👨‍💻 Author

Sanjeev S Nadgir

Electronics and Communication Engineering Student

GitHub: https://github.com/sanjeev321206-crypto

---

⭐ If you find this project interesting, consider giving the repository a star!
