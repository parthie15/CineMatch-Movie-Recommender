# 🎬 CineMatch — Hybrid Movie Recommendation System

An interactive movie discovery and recommendation platform built using **Python, Machine Learning, and Streamlit**.

CineMatch helps users discover movies based on their interests using multiple recommendation techniques, including content-based filtering, collaborative filtering, and popularity-based ranking.

The project explores different recommendation approaches and combines recommendation signals to generate personalized movie suggestions through an interactive web application.

---

## ✨ Features

- **Personalized Recommendations:** Discover movies using user rating patterns and collaborative filtering.
- **Content-Based Filtering:** Find similar movies using genres and tags with TF-IDF vectorization and cosine similarity.
- **Collaborative Filtering:** Explore user-based and item-based recommendation techniques using movie rating data.
- **Hybrid Recommendations:** Combine content similarity, item-based recommendation scores, and popularity.
- **Movie Discovery:** Search movies by title, filter by genre, and sort by ratings or popularity.
- **Recommendation Insights:** View movie ratings, rating counts, content match, popularity, and overall recommendation scores.
- **Personal Watchlist:** Save and remove movies using persistent SQLite database storage.
- **Interactive Interface:** Explore and discover movies through a Streamlit web application.

---

## 🖥️ Application Screenshots

### 1. Home Page

![CineMatch Home](screenshots/home.png)

### 2. Movie Recommendations

![Movie Recommendations](screenshots/recommendations.png)

### 3. Recommendation Scoring

![Recommendation Scores](screenshots/recommendation-scores.png)

### 4. Personal Watchlist

![My Watchlist](screenshots/watchlist.png)

---

## 🧠 Recommendation Techniques

CineMatch explores five recommendation approaches:

| Technique | Description |
|---|---|
| Content-Based Filtering | Uses movie genres and tags to identify similar movies |
| User-Based Collaborative Filtering | Finds users with similar rating patterns |
| Item-Based Collaborative Filtering | Identifies relationships between movies using user ratings |
| Popularity-Based Filtering | Recommends movies based on popularity and rating statistics |
| Hybrid Recommendation | Combines content, item-based, and popularity signals |

### Hybrid Recommendation Algorithm

The experimental hybrid model combines percentile-ranked scores from three recommendation signals:

| Component | Weight |
|---|---:|
| Content Similarity | 25% |
| Item-Based Recommendation | 25% |
| Popularity | 50% |

The combined scores are used to rank candidate movies and generate recommendations.

---

## 📊 Model Evaluation

The recommendation approaches were evaluated using the **MovieLens Latest Small dataset**.

### Dataset Statistics

| Dataset Information | Count |
|---|---:|
| Movies | 9,742 |
| Ratings | 100,836 |
| Users | 610 |
| Training Ratings | 80,419 |
| Final Test Ratings | 20,417 |

The dataset was divided into training, validation, and test sets. Model development used the training and validation data, while the final evaluation was performed on the held-out test set.

### Final Test Results

The models were compared using Precision@10, Recall@10, and NDCG@10.

| Model | Precision@10 | Recall@10 | NDCG@10 |
|---|---:|---:|---:|
| Content-Based | 0.0050 | 0.0020 | 0.0049 |
| Popularity | 0.1070 | 0.0816 | 0.1351 |
| User-Based CF | 0.0002 | 0.0000 | 0.0002 |
| Item-Based CF | 0.0082 | 0.0088 | 0.0117 |
| **Hybrid** | **0.0338** | **0.0344** | **0.0407** |

### Rating Prediction Performance

Collaborative filtering was also evaluated using Root Mean Squared Error (RMSE).

| Prediction Method | RMSE |
|---|---:|
| Global Average Baseline | 1.0500 |
| User Average Baseline | 0.9489 |
| Collaborative Filtering | **0.8824** |

The collaborative filtering model achieved a lower RMSE than both baseline approaches on the evaluated predictions.

### Evaluation Insights

- The hybrid approach outperformed the other personalized recommendation approaches in the final ranking evaluation.
- The popularity baseline achieved the strongest overall ranking metrics.
- Collaborative filtering achieved better rating prediction performance than the global-average and user-average baselines.
- The evaluation demonstrates the differences between rating prediction accuracy and recommendation ranking quality.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning and similarity calculations |
| TF-IDF | Text feature extraction |
| Cosine Similarity | Movie and user similarity calculations |
| Nearest Neighbors | Item-based recommendation |
| SQLite | Persistent watchlist storage |

---

## 📂 Project Structure

```text
CineMatch/
│
├── app.py                  # Main Streamlit application
├── evaluate_model.py       # Model evaluation script
├── database.py             # SQLite database operations
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
│
├── data/
│   ├── movies.csv
│   ├── ratings.csv
│   ├── tags.csv
│   ├── links.csv
│   └── movie_posters.csv   # Optional poster data
│
└── screenshots/
    ├── home.png
    ├── recommendations.png
    ├── recommendation-scores.png
    └── watchlist.png
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/parthie15/CineMatch-Movie-Recommender.git

cd CineMatch-Movie-Recommender
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the Dataset

Download the **MovieLens Latest Small** dataset from GroupLens:

https://grouplens.org/datasets/movielens/

Extract the dataset and place the required CSV files inside the project's `data/` directory.

Required files:

- movies.csv
- ratings.csv
- tags.csv
- links.csv

The `movie_posters.csv` file is optional.

### 4. Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

### 5. Run Model Evaluation

To evaluate the recommendation models:

```bash
python evaluate_model.py
```

---

## 🎯 Project Objectives

The primary objectives of CineMatch were:

- Understand and implement different recommendation system techniques.
- Explore content-based and collaborative filtering approaches.
- Develop a hybrid recommendation strategy.
- Evaluate recommendation quality using machine learning evaluation metrics.
- Build an interactive application that demonstrates recommendation algorithms in a practical setting.
- Implement persistent data storage using SQLite.

---

## 🚀 Future Improvements

- Improve recommendation ranking and personalization.
- Explore matrix factorization techniques such as Singular Value Decomposition (SVD).
- Introduce user authentication and individual watchlists.
- Deploy the application for public access.
- Improve movie poster availability and metadata integration.

---

## 👨‍💻 Author

**Developed as a Data Science and Machine Learning project.**

GitHub: [@parthie15](https://github.com/parthie15)

**Repository:** [CineMatch — Movie Recommendation System](https://github.com/parthie15/CineMatch-Movie-Recommender)

---

*Built with Python, Machine Learning, and Streamlit.*