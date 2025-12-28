

# Netflix Recommendation System

This repository contains a **content‑based recommendation engine** for Netflix titles, built using vectorized metadata and cosine similarity to suggest similar movies and TV shows.[1][2]

## Project Overview

- Goal: Recommend titles similar to a user‑selected show or movie based on metadata (director, cast, genres, description).  
- Approach: Content‑based filtering using TF‑IDF and CountVectorizer on a unified metadata **soup** field, followed by cosine similarity.[2][1]
- Scale: 8,807 unique Netflix titles from the Kaggle dataset.[1][2]

## Dataset

- Source: Kaggle Netflix titles dataset.  
- Total entries: 8,807 titles (Movies and TV Shows).[2][1]
- Key attributes used:  
  - `title`  
  - `director`  
  - `cast`  
  - `listed_in` (genres)  
  - `description`[2]
- Processed file: `netflix_processed.csv` – cleaned, deduplicated, and with consolidated metadata.[3][2]

## Data Preprocessing

1. Column selection: kept only the text fields needed for recommendations (title, director, cast, genres, description).[2]
2. Missing values: imputed empty strings for missing `director` and `cast` to preserve rows.[2]
3. Deduplication: removed duplicate titles to reduce noise.[2]
4. Metadata **soup**: combined director, cast, genres, and description into a single text field for vectorization.[1][2]

## Vectorization & Similarity

- **TF‑IDF**:  
  - Transforms the soup into weighted term vectors (TF‑IDF), down‑weighting very common words and highlighting distinctive terms.[1][2]
  - Resulting matrix: 8,807 × 49,941 features.[1][2]

- **CountVectorizer**:  
  - Builds raw term frequency vectors over the same feature space.[1][2]
  - Resulting matrix: 8,807 × 49,941 features.[1][2]

- **Cosine similarity**:  
  - Computes similarity between titles as the cosine of the angle between their vectors, ranging from 0 (dissimilar) to 1 (identical).[2][1]

## Recommendation Engine

Two parallel functions (implemented in `netflixrecosystem.ipynb`):[4][2]

- `get_recommendations_tfidf(title, n_recs=10)`  
  - Uses TF‑IDF matrix and cosine similarity.  
- `get_recommendations_count(title, n_recs=10)`  
  - Uses CountVectorizer matrix and cosine similarity.  

Both functions:[2]
1. Normalize the input title and locate its index.  
2. Compute similarity scores to all other titles.  
3. Sort scores in descending order.  
4. Return the top‑N titles with: `title`, `director`, `listed_in`, `description`, and `similarity_score`.  

An additional helper `recommend_interactive(model="tfidf", n_recs=10)` enables simple CLI‑style queries inside the notebook.[5][2]

## Example: “Breaking Bad”

For the input title **"Breaking Bad"**, the system returns highly relevant crime‑drama recommendations:[5][1][2]

- Both methods rank **“Better Call Saul”** as the top recommendation, reflecting the shared universe and strong thematic overlap.  
- TF‑IDF surfaces titles like *The Lincoln Lawyer* and *Girlfriend’s Day*, emphasizing rarer descriptive features.  
- CountVectorizer highlights *Re:Mind* and *Get Shorty*, capturing genre and plot frequency patterns.  

## Files in This Repository

- `netflixrecosystem.ipynb` – main notebook with preprocessing, vectorization, similarity, and recommendation functions.[4]
- `netflix_processed.csv` – processed dataset with consolidated metadata soup.[3][2]
- `Netflix-Recommendation-Report.pdf` – detailed report covering methodology, results, and future work.[2]
- `Netflix-Recommendations.pptx` – presentation summarizing the system and key findings.[1]

## Usage

1. Install dependencies (example):

```bash
pip install pandas numpy scikit-learn
```

2. Place `netflix_processed.csv` in the project directory (or update the path in the notebook).[3][4]

3. Open `netflixrecosystem.ipynb` and run all cells to:[4]
   - Load the data  
   - Build TF‑IDF and CountVectorizer matrices  
   - Precompute cosine similarity matrices  
   - Use the recommendation functions  

4. Get recommendations in the notebook:

```python
get_recommendations_tfidf("Breaking Bad", n_recs=10)
get_recommendations_count("Breaking Bad", n_recs=10)
```

5. Use the interactive interface:

```python
recommend_interactive(model="tfidf", n_recs=10)
```

## Future Improvements

- Add collaborative filtering and build a **hybrid** system combining content and user behavior.[1][2]
- Introduce temporal weighting to favor recent titles and trends.[1][2]
- Extend metadata with visual and audio features (posters, trailers, soundtracks).[2][1]
- Deploy as an API or web app, and run A/B tests to measure impact on user engagement.[1][2]

---
