🎬 CineMatch – AI-Based Movie Recommendation System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?logo=streamlit" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/Machine%20Learning-TF--IDF-orange" />
  <img src="https://img.shields.io/badge/API-TMDB-01B4E4" />
</p>

📌 Overview

CineMatch is an AI-powered movie recommendation system designed to help users discover movies based on their interests and preferences.

The application combines Machine Learning techniques with real-time movie information from The Movie Database (TMDB) API to provide an interactive movie discovery experience.

It uses TF-IDF vectorization and Cosine Similarity to identify movies with similar content. It also provides genre-based recommendations using TMDB data.

With CineMatch, users can search for movies, explore trending titles, view detailed movie information, and discover similar movies through an intuitive interface.

✨ Features

🔍 Movie Search: Search movies by title or keywords.

💡 Smart Suggestions: Get movie suggestions while searching.

🎯 AI-Based Recommendations: Discover similar movies using TF-IDF and Cosine Similarity.

🎭 Genre-Based Recommendations: Explore movies belonging to similar genres.

🏠 Movie Discovery: Browse Trending, Popular, Top Rated, Now Playing and Upcoming movies.

🎬 Movie Details: View movie descriptions, release dates, genres and posters.

🖼️ Movie Posters: Display movie posters and backdrops using TMDB.

📱 Interactive Interface: Explore movies through a Streamlit-based application.

⚡ API Integration: Fetch movie information dynamically through TMDB.

🔗 Shareable Movie Pages: Movie detail views support URL query parameters.

🛠️ Technology Stack

Category

Technologies

Programming Language

Python

Frontend

Streamlit

Backend

FastAPI

Machine Learning

Scikit-learn

NLP / Text Processing

TF-IDF Vectorization

Recommendation Algorithm

Cosine Similarity

Data Processing

Pandas, NumPy

Sparse Matrix

SciPy

API Integration

TMDB API

HTTP Requests

Requests, HTTPX

Environment Management

python-dotenv

Deployment Configuration

Render

🧠 Recommendation System

CineMatch uses two recommendation approaches to help users discover movies.

1. Content-Based Filtering

Content-based filtering recommends movies based on similarities in their textual representations.

The system uses TF-IDF (Term Frequency–Inverse Document Frequency) to convert movie content into numerical vectors.

The similarity between movie vectors is calculated using Cosine Similarity.

Workflow:

Load the prepared movie dataset.

Load the saved TF-IDF vectorizer and feature matrix.

Identify the selected movie in the local dataset.

Retrieve its TF-IDF vector.

Calculate similarity scores with other movies.

Sort the scores in descending order.

Return the most similar movies.

Example implementation:

```python
query_vector = tfidf_matrix[index]

scores = (tfidf_matrix @ query_vector.T).toarray().ravel()

similar_movies = np.argsort(-scores)
```

2. Genre-Based Recommendation

CineMatch also provides recommendations based on movie genres.

The system fetches movie details from TMDB, identifies the first listed genre, and uses the TMDB Discover API to retrieve other popular movies belonging to that genre.

Workflow:

Fetch selected movie details.

Extract its primary genre.

Retrieve movies belonging to that genre.

Sort results by popularity.

Exclude the selected movie.

Display recommended movies.

3. Text-Based Fallback

When a selected movie is not available in the local dataset, the backend attempts to generate recommendations using its saved TF-IDF vectorizer and available movie text.

This helps extend recommendations beyond exact title matches in the local dataset.

🏗️ System Architecture

```text
USER
|
v
STREAMLIT FRONTEND
app.py
|
| HTTP Requests
v
FASTAPI BACKEND
main.py
|
+--------+--------+
|                 |
v                 v
LOCAL ML MODEL       TMDB API
|                 |
TF-IDF Matrix      Movie Search
Movie Dataset      Movie Details
Title Index        Movie Posters
|             Genre Discovery
+--------+--------+
|
v
RECOMMENDATION RESULTS
|
v
STREAMLIT UI
```

📂 Project Structure

```text
movie-recommendation/
│
├── app.py                  # Streamlit frontend application
│
├── main.py                 # FastAPI backend and ML logic
│
├── requirements.txt        # Project dependencies
├── requirement.txt         # Additional dependency file
│
├── render.yaml             # Render deployment configuration
├── .gitignore              # Git ignored files
│
├── movies_metadata.csv     # Movie metadata dataset
│
├── df.pkl                  # Prepared movie DataFrame
├── indices.pkl             # Movie title index mapping
├── tfidf.pkl               # Saved TF-IDF vectorizer
├── tfidf_matrix.pkl        # Precomputed TF-IDF matrix
│
└── README.md               # Project documentation
```

📊 Dataset and Model Files

The project includes movie metadata and preprocessed machine-learning artifacts.

File

Description

movies_metadata.csv

Movie metadata dataset

df.pkl

Prepared movie DataFrame

indices.pkl

Movie title-to-index mapping

tfidf.pkl

Trained TF-IDF vectorizer

tfidf_matrix.pkl

Precomputed movie feature matrix

These pickle files are loaded by the FastAPI backend when the application starts.

⚙️ Installation and Setup

Follow these steps to run CineMatch locally.

Step 1: Clone the Repository

```bash
git clone https://github.com/shrvan28/movie-recommendation.git
```

Step 2: Navigate to the Project Directory

```bash
cd movie-recommendation
```

Step 3: Create a Virtual Environment

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Ubuntu / Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

Step 5: Configure TMDB API

Create a .env file in the project root directory.

Add your TMDB API key:

```env
TMDB_API_KEY=your_tmdb_api_key
```

Get your API key from:

https://www.themoviedb.org/

Important: Keep your API key private. Never upload your .env file to GitHub.

Step 6: Run the FastAPI Backend

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Backend URL:

http://127.0.0.1:8000

API Documentation:

http://127.0.0.1:8000/docs

Step 7: Run the Streamlit Frontend

Open another terminal and execute:

```bash
streamlit run app.py
```

Application URL:

http://localhost:8501

Congratulations! Your CineMatch application is now running locally.

🔌 API Endpoints

The FastAPI backend provides the following endpoints:

Method

Endpoint

Description

GET

/

API status

GET

/health

Health check

GET

/home

Fetch movie categories

GET

/tmdb/search

Search movies

GET

/movie/id/{tmdb_id}

Get movie details

GET

/recommend/genre

Genre-based recommendations

GET

/recommend/tfidf

TF-IDF recommendations

GET

/movie/search

Movie details and recommendation bundle

☁️ Deployment

The repository includes a render.yaml configuration for the FastAPI backend.

Backend Deployment – Render

Create an account on Render.

Connect your GitHub account.

Select the CineMatch repository.

Configure the backend using render.yaml.

Add TMDB_API_KEY as an environment variable.

Deploy the application.

Frontend Deployment – Streamlit Community Cloud

Open Streamlit Community Cloud.

Connect your GitHub account.

Select the movie-recommendation repository.

Select main as the branch.

Set app.py as the main application file.

Configure API_BASE with your deployed FastAPI backend URL.

Deploy the application.

🚀 Future Enhancements

Integrate collaborative filtering for more personalized recommendations.

Develop a hybrid recommendation engine combining content-based and collaborative filtering.

Add user registration and login functionality.

Implement user watchlists and favourite movies.

Add movie ratings and reviews.

Improve recommendation quality using user feedback.

Add filters for language, release year, ratings and popularity.

Introduce recommendation evaluation metrics such as Precision@K and Recall@K.

Add a reproducible model-training and preprocessing notebook.

Improve automated testing and production API security.

⚠️ Current Limitations

Content-based recommendations depend on the coverage of the local dataset.

Movies not present in the local title index use a text-based fallback.

Genre-based recommendations currently use the first listed genre.

Some movie posters or metadata may not be available.

Recommendation quality depends on the prepared TF-IDF artifacts.

🙏 Acknowledgements

The Movie Database (TMDB) – Movie information and API.

Streamlit – Interactive frontend framework.

FastAPI – Backend API framework.

Scikit-learn – Machine Learning tools.

Python – Core programming language.

👨‍💻 Author

Shrvan Pawar

GitHub: @shrvan28

Repository: CineMatch – Movie Recommendation System

<p align="center">
  ⭐ If you like this project, consider giving it a star!
</p>

<p align="center">
  Made with ❤️ using Python and Machine Learning
</p>
