---
layout: page
title: Movie Recommendations with Neural Networks and Bandits
description: Building and evaluating a streaming-style recommender on MovieLens 1M with Keras and multi-armed bandits
summary: "Built a movie recommender on 1 million MovieLens ratings, comparing baselines, Keras matrix factorization, neural collaborative filtering and genre bandits. Matrix factorization predicted ratings best (RMSE 0.880), but simple popularity still produced the strongest top-10 lists. Thompson Sampling raised the simulated like rate by about 25% over random, showing the trade-off between satisfaction and catalog reach."
img: assets/img/movielens_cover.png
importance: 2
category: media and entertainment
---

**Tools:** Python, TensorFlow/Keras, pandas, NumPy, matplotlib
**Context:** Independent portfolio project, 2026

[📓 Notebook](https://github.com/alyssaplayer/movielens-recommender/blob/main/movielens_recommender.ipynb)

---

## The problem

Streaming platforms need to recommend titles each viewer will enjoy while keeping recommendations fresh rather than repetitive. **Which modeling approach best predicts what a viewer will watch next, and how should a platform balance familiar picks against exploring new content?**

The data is [MovieLens 1M](https://grouplens.org/datasets/movielens/1m/): 1,000,209 ratings from 6,040 users on 3,706 movies (2000–2003), with user age, gender and occupation.

## Exploratory findings

- **Strong popularity bias.** The top 10% of movies receive 44% of all ratings, while most of the catalog has fewer than 100.
- **Genre tastes cluster.** Action and Adventure (r = 0.50), Animation and Children's (0.46) and Action and Sci-Fi (0.40) are the most closely linked tastes. Comedy and Thriller are the most opposed (−0.22).
- **Taste shifts with age.** Genre preference scores were compared across age groups and summarized with PCA.

<!-- Optional figure: long-tail chart or genre correlation heatmap -->

## Approach

1. **Time-based split.** For each user, the last 20% of their ratings (by time) went to the test set, simulating "predict what they watch next" without leaking future behavior.
2. **Baselines.** Global mean, a regularized user and movie bias model, and a popularity ranking.
3. **Keras matrix factorization (MF).** Learned 32-dimension user and movie embeddings plus biases, so dot(user, movie) + biases ≈ rating.
4. **Neural collaborative filtering (NCF).** Replaced the dot product with a small neural network and added demographics and genres to help with cold start.
5. **Genre bandits.** ε-greedy, UCB1 and Thompson Sampling choose which genre to feature next, evaluated offline with the replay method (Li et al., 2011).

Rating accuracy is measured with **RMSE**. Top-10 list quality is measured with **Precision@10, Recall@10 and NDCG@10**, where a hit is a test movie the user rated 4★ or higher.

## Results

| Model | RMSE | Precision@10 | Recall@10 | NDCG@10 |
|---|---|---|---|---|
| Global mean | 1.146 | – | – | – |
| Bias model | 0.922 | 0.032 | 0.018 | 0.033 |
| Popularity | – | **0.083** | **0.048** | **0.093** |
| Keras MF | **0.880** | 0.069 | 0.043 | 0.080 |
| Keras NCF | 0.889 | 0.037 | 0.026 | 0.039 |

| Bandit policy | Matched events | Like rate |
|---|---|---|
| Random | 22,527 | 0.523 |
| ε-greedy (ε = 0.05) | 60,059 | 0.604 |
| ε-greedy (ε = 0.1) | 8,022 | 0.605 |
| UCB1 | 4,946 | 0.648 |
| Thompson Sampling | 3,478 | **0.654** |

<!-- Optional figure: cumulative like rate by bandit policy -->

## Key findings

- **Accuracy doesn't equal engagement.** Matrix factorization predicted ratings best, about 5% better than the bias model, yet popularity still produced the best top-10 lists (NDCG@10 0.093 vs. 0.080). Ranking metrics, not rating accuracy, should drive model choice.
- **More complexity didn't help.** Adding demographics and genres through a neural network made both accuracy and ranking worse than plain matrix factorization, consistent with Rendle et al. (2020). The simpler model is cheaper to train, easier to explain and performed better.
- **Exploration raises satisfaction but narrows reach.** Thompson Sampling lifted the like rate from 0.52 to 0.65 (about 25%), mostly by featuring Film-Noir, Documentary and War. These genres have small, enthusiastic audiences, so a policy optimized only for likes drifts toward niche content.

## Recommendation

Blend matrix factorization with popularity: show popular titles to new or light users, and shift to personalized picks as their history builds. Use a bandit to explore genres, with diversity or reach constraints so it doesn't over-serve niche content.

## Try it yourself

The notebook includes a fold-in step: enter your own ratings for 20 well-known movies, retrain matrix factorization with you as a new user, and get personalized top-15 recommendations.

## Limitations and next steps

- Keras models were ranked on a 1,000-user sample, while baselines used all users.
- Bandit results vary between runs, and the best policies matched relatively few events.
- MovieLens 1M covers 2000–2003, so viewing habits have likely changed. A follow-up applies the same pipeline to MovieLens 32M (ratings through 2023) with a focus on new releases.

## References

Li, L., Chu, W., Langford, J., & Wang, X. (2011). Unbiased offline evaluation of contextual-bandit-based news article recommendation algorithms. In *Proceedings of the Fourth ACM International Conference on Web Search and Data Mining* (pp. 297–306). https://doi.org/10.1145/1935826.1935878

Rendle, S., Krichene, W., Zhang, L., & Anderson, J. (2020). Neural collaborative filtering vs. matrix factorization revisited. In *Proceedings of the 14th ACM Conference on Recommender Systems* (pp. 240–248). https://doi.org/10.1145/3383313.3412488
