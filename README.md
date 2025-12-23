# Movie Recommendation System

A content-based movie recommendation system that suggests films based on their metadata, such as genres, keywords, cast, and crew. This project utilizes the TMDB 5000 Movies dataset and features a web interface built with Streamlit.

## 🚀 Features

**Content-Based Filtering**: Recommends movies similar to a user-selected title using TF-IDF vectorization and Cosine Similarity.
**Interactive UI**: A sleek web interface to search and view recommendations.
**Poster Integration**: Dynamically fetches and displays movie posters using the TMDB API.
**Top 10 Suggestions**: Provides a 2x5 grid layout of the most relevant movie recommendations.

## 🛠️ Technologies Used

**Python**: Core programming language.
**Pandas & NumPy**: Data manipulation and preprocessing.
**Scikit-Learn**: For `TfidfVectorizer` and `cosine_similarity`.
**Streamlit**: For building the web application.
**TMDB API**: To fetch real-time movie posters.

## 📂 Project Structure

* `Movie_Recommendation_System.ipynb`: Jupyter Notebook containing data cleaning, feature engineering, and similarity matrix generation.
* `app.py`: Streamlit application script for the web UI.
* `movie_data.pkl`: Pickled file containing the processed movie DataFrame and the precomputed cosine similarity matrix.

## 🔧 Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
cd movie-recommendation-system

```

### 2. Install dependencies

Ensure you have Python installed, then run:

```bash
pip install pandas numpy scikit-learn streamlit requests

```

### 3. Prepare the Data

Run the Jupyter Notebook to process the `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` files. This will generate the `movie_data.pkl` file required for the app.

### 4. Configure API Key

In `app.py`, replace the `api_key` variable with your own API key from [The Movie Database (TMDB)](https://www.google.com/search?q=https://www.themoviedb.org/settings/api).

```python
api_key = 'YOUR_TMDB_API_KEY'

```

### 5. Run the Application

```bash
streamlit run app.py

```

## 📈 How It Works

1. **Preprocessing**: The system combines genres, keywords, top 3 cast members, and the director into a single "tags" column.
2. **Vectorization**: The text tags are converted into numerical vectors using **TF-IDF (Term Frequency-Inverse Document Frequency)**.
3. **Similarity**: **Cosine Similarity** is calculated between all movie vectors to determine how "close" movies are to each other.
4. **Recommendation**: When a movie is selected, the system finds the 10 movies with the highest similarity scores to that title.

---