# Product Recommendation System

How well can a recommender recover a product missing from a customer's purchase history? This project compares collaborative filtering, product description similarity, and a hybrid model on online retail transactions.

## Hybrid model

[Explore the hybrid notebook](Hybrid.ipynb). The model uses truncated SVD to learn purchasing patterns and TF-IDF to represent product descriptions. It combines the two scores with a 70% weight on collaborative filtering and 30% on content similarity.

| Metric | Saved notebook result |
| --- | ---: |
| Precision@30 | 1.09% |
| Recall@30 | 32.56% |
| Catalog coverage | 78.52% |

The model recovered the held-out product in roughly one out of three recommendation lists. The random holdout measures recovery of historical purchases. It does not establish how accurately the model predicts future orders.

## Run locally

Use the [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) by Daqing Chen. Export the Excel worksheet as UTF-8 CSV named `online_retail.csv` in the project folder, preserving the original headers. Transaction files are excluded from the public repository.

From the project folder, run these commands in a Python virtual environment.

```sh
python -m pip install -r requirements.txt
jupyter lab
```

1. [Collaborative.ipynb](Collaborative.ipynb) cleans online_retail.csv, writes cleaned_data.csv, and explores interaction sparsity.
2. [Collab_randomsplit.ipynb](Collab_randomsplit.ipynb) tests user–item and item–item recommendations with SVD.
3. [Content.ipynb](Content.ipynb) ranks products using TF-IDF and cosine similarity.
4. [Hybrid.ipynb](Hybrid.ipynb) blends both approaches and evaluates the ranked lists.

Run each notebook from top to bottom in a fresh kernel. The last three notebooks use cleaned_data.csv independently.
