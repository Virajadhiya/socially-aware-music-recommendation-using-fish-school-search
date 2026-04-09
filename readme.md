# Socially Influenced Music Recommendation using Fish School Search (FSS)

## Project Overview

This project implements a **music recommendation system using the Last.fm 1K dataset**, combining:

* **Matrix Factorization**
* **Fish School Search (FSS) Optimization**
* **Graph-based Social Influence Modeling**
* **User Centrality Analysis**

The system predicts user preferences for artists using **implicit feedback (play counts)** and improves latent factor optimization by incorporating **social influence derived from user listening similarity graphs**.

---

## Main Idea

Traditional recommender systems treat all users equally.

This project introduces **social importance into optimization** by giving higher influence to users who are more central in the listening network.

The workflow is:

Raw Last.fm Listening Data
→ User–Artist Graph
→ User Projection
→ Centrality Computation
→ Social Influence Scores
→ Fish School Search Optimization
→ Matrix Factorization
→ Recommendation Generation

---

## Dataset Used

Dataset: Last.fm user listening dataset

Files used:

* `userid-timestamp-artid-artname-traid-traname.tsv`
* `userid-profile.tsv`

---

## Dataset Access

Due to file size limitations, dataset is not included in this repository.

Place these files inside project folder:

* userid-timestamp-artid-artname-traid-traname.tsv
* userid-profile.tsv


## Features

### 1. Data Preprocessing

* Loads raw Last.fm listening logs
* Cleans missing artist identifiers
* Creates artist keys using artist name when MBID is missing
* Aggregates listening counts per user–artist pair
* Applies log transformation to reduce heavy-tail bias

---

### 2. Graph Construction

A bipartite graph is built:

* User nodes
* Artist nodes

Then projected into:

* User–User similarity graph

Users are connected when they listen to common artists.

---

### 3. Centrality-Based Social Influence

Supported centrality metrics:

* PageRank
* Eigenvector Centrality
* Degree Centrality

Normalized influence scores are computed for all users.

---

### 4. Matrix Factorization

Each user and artist is represented using latent factors:

* User latent matrix U
* Artist latent matrix V

Prediction formula:

R̂(u,i) = U(u) · V(i)

---

### 5. Fish School Search Optimization

Each fish represents one complete candidate latent factor solution.

Fish perform:

* Individual movement
* Feeding
* Collective volitive movement

Fitness function:

* RMSE on implicit feedback targets

---

### 6. Socially Weighted Optimization (Innovation)

Fish movement is influenced by user centrality.

High-influence users contribute more strongly during barycenter calculation.

This makes socially important users guide optimization more.

---

## Mathematical Components

### RMSE

Used as fitness function.

### Latent Factors

Hidden dimensions representing:

* User preference patterns
* Artist characteristics

### Influence-weighted barycenter

Fish movement is weighted by:

fitness × social influence

---

## Project Structure

* Data Loading
* Preprocessing
* Graph Modeling
* Centrality Computation
* Matrix Factorization
* Fish School Search Training
* Convergence Visualization

---

## Output

The model produces:

* Learned user latent factors
* Learned artist latent factors
* Predicted user–artist scores
* Recommendation-ready ranking scores

---

## Technologies Used

* Python
* NumPy
* Pandas
* NetworkX
* Matplotlib
* Pickle

---

## Running the Project

### Install dependencies

```bash
pip install numpy pandas matplotlib networkx
```

### Run notebook

Open notebook in:

* Kaggle
* Jupyter Notebook
* Google Colab

---

## Kaggle Dataset Path

```python
DATA_DIR = Path("/kaggle/input/datasets/virajadhiya/sc-innovative")
```

---

## Training Output

The model shows:

* RMSE convergence over epochs
* Influence distribution histogram
* Top influential users

---

## Research Contribution

This project integrates:

* Graph centrality
* Swarm intelligence
* Collaborative filtering

to create a socially-aware recommendation framework.

---

## Future Improvements

* Add top-N recommendation generation
* Compare with SVD / ALS
* Tune latent factor size
* Scale using sparse matrices

---

## Author

Viraj Adhiya
