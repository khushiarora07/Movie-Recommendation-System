# 🎬 Movie Recommendation System

A **content-based movie recommendation system** built with Python and Machine Learning. The system recommends movies similar to a selected movie by analyzing its **overview, genres, keywords, cast, and director**.

## 📌 Overview

The project uses the TMDB 5000 Movies and Credits datasets. Movie information is cleaned and transformed into meaningful features, which are combined into a single **tags** feature for recommendation.

## 🚀 Features

* Content-based movie recommendations
* Movie similarity using **Cosine Similarity**
* Uses movie genres, keywords, cast, director, and overview
* Recommends the **top 10 similar movies**
* Data preprocessing and feature engineering using Pandas

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **NLP / Text Processing**
* **Cosine Similarity**
* **Jupyter Notebook**

## ⚙️ How It Works

1. Load the TMDB movie and credits datasets.
2. Merge the datasets using the movie title.
3. Select relevant movie features such as `overview`, `genres`, `keywords`, `cast`, and `crew`.
4. Clean and transform the feature data.
5. Combine the features into a single `tags` column.
6. Convert the text features into numerical vectors.
7. Calculate similarity between movies using **Cosine Similarity**.
8. Return the top 10 most similar movies.

## 📊 Example

For a selected movie such as **Titanic**, the system generates a list of similar movies based on their content and features.

## 📁 Project Structure

```text
Movie-Recommendation-System/
│
├── Movie_Recommendation_System.ipynb
├── tmdb_5000_movies.csv.zip
├── tmdb_5000_credits.csv.zip
├── README.md
└── requirements.txt
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Movie-Recommendation-System.git
cd Movie-Recommendation-System
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

Open:

```text
Movie_Recommendation_System.ipynb
```

and execute the cells sequentially.

## 🔮 Future Improvements

* Add a Streamlit web interface
* Add movie posters and additional metadata
* Improve recommendation ranking
* Implement hybrid recommendation techniques
* Deploy the application online

## 👩‍💻 Author

**Khushi Arora**

B.Tech – Computer Science & Engineering
