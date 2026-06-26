# Reelist — A Movie Recommender System

**Movies_RECSYS_Demo** — Individual project for the Recommender Systems course (ESADE).

Reelist compares five recommendation strategies on the same data and the same
evaluation protocol, then exposes the strongest one through a live, in-browser
demo. The goal is not just to build recommenders but to explain *why* each one
succeeds or fails, and to back that story with consistent, reproducible numbers.

## Live demo

`reelist_demo.html` is a single self-contained file — open it in any browser, no
server required. It runs **real matrix-factorisation recommendations live in the
browser**: item latent factors, biases, and metadata for the top films by rating
count are embedded as JSON, and each user is personalised on the fly by folding
their seed ratings into the latent space (solving a small linear system per user).
Three example personas produce genuinely different recommendations. Movie posters
are fetched from TMDB at runtime — paste a TMDB v3 API key into the in-app
**Posters** dialog to enable them (the demo works without it, falling back gracefully).

## Dataset

[MovieLens Latest Small](https://grouplens.org/datasets/movielens/) — 610 users,
9,742 movies in the catalogue (9,724 actually rated, which is what the models
operate over), ~100,000 ratings.

The dataset is included in this repo under `ml-latest-small/`, redistributed
under the MovieLens usage license (see `ml-latest-small/README.txt`), so the
notebooks run without any extra download. The exact version used mirrors:

```
https://raw.githubusercontent.com/smanihwr/ml-latest-small/master/
```

(`ratings.csv`, `movies.csv`, `tags.csv`, `links.csv`)

## Methods implemented

| # | Method | Notebook | Notes |
|---|--------|----------|-------|
| 1 | Exploratory data analysis | `01_setup_eda.ipynb` | sparsity, rating distribution, long-tail |
| 2 | Non-personalised baselines | `02_non_personalised.ipynb` | popularity-by-count, raw average, Bayesian weighted rating |
| 3 | Collaborative filtering | `03_collaborative_filtering.ipynb` | item-item, Pearson similarity, mean-centering, top-k |
| 4 | Content-based | `04_content_based.ipynb` | TF-IDF on genre + tag soup, centered user profiles, cosine |
| 5 | Matrix factorisation | `05_matrix_factorisation.ipynb` | biased Funk SVD via SGD |
| 6 | Evaluation & comparison | `06_evaluation_summary.ipynb` | all methods on one shared split + beyond-accuracy metrics |

## Evaluation protocol

All five methods are evaluated on a **single shared 80/20 split**
(`random_state=42`), with relevance defined as rating ≥ 4.0, using:

- Accuracy: MAE, RMSE
- Ranking: Precision@10, Recall@10, NDCG@10
- Beyond-accuracy: catalog coverage, intra-list diversity, novelty

## Key findings

- **Collaborative filtering** struggles on ranking — the data is too sparse to
  form reliable neighbourhoods for most users.
- **Content-based** achieves full coverage but poor ranking granularity — genre
  features are too coarse to discriminate *within* a genre.
- **Matrix factorisation** resolves both problems at once: best MAE and clearly
  the strongest ranking metrics of the personalised methods.
- The **popularity baseline's high NDCG is a blockbuster artefact**, not genuine
  personalisation — popular films are disproportionately the ones people rate, so
  the baseline looks deceptively good on ranking metrics.

> Exact metric values are reported in `06_evaluation_summary.ipynb` and the slide
> deck. Verify the figures in your final notebook output before submission.

## Repository contents

```
Movies_RECSYS_Demo/
├── README.md
├── requirements.txt
├── 01_setup_eda.ipynb
├── 02_non_personalised.ipynb
├── 03_collaborative_filtering.ipynb
├── 04_content_based.ipynb
├── 05_matrix_factorisation.ipynb
├── 06_evaluation_summary.ipynb
├── reelist_demo.html              # interactive demo
├── Reelist_Project_Summary.pptx   # slide deck
└── ml-latest-small/              # MovieLens CSVs + license (committed)
```

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order (01 → 06). The demo (`reelist_demo.html`) is standalone
and needs nothing installed.