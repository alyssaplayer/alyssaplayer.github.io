---
layout: page
title: News Topic Classification with BERT
description: Classifying 200,000 HuffPost articles into 32 topics with CNNs and fine-tuned BERT
summary: Built and compared three NLP model families to auto-tag HuffPost news articles into 32 imbalanced topic categories. Fine-tuned BERT reached 74% accuracy and 0.66 macro-F1 on held-out test data, beating a from-scratch CNN by 0.11 macro-F1. Error analysis showed most remaining mistakes came from overlapping, audience-based labels rather than model weakness.
img: assets/img/huffpost_cover.png
importance: 3
category: media and entertainment
---

**Tools:** Python, TensorFlow/Keras, Hugging Face Transformers, scikit-learn, pandas, Google Colab (T4 GPU)
**Context:** Boston University, MS Data Science (DX703 final project), Fall 2026

[📓 Notebook](https://github.com/alyssaplayer/BU_OMDS_APlayerRepo/blob/main/DX703_Final_Project_Notebook_APlayer_%28Part_A%29.ipynb) · [📄 Technical report (PDF)](/assets/pdf/HuffPost_News_Classification_Report.pdf)

---

## The problem

News and content platforms rely on accurate topic tags for recommendations, site navigation and contextual ad placement. Tagging by hand doesn't scale. **Can a model read a headline and short description and assign the right section automatically?**

The data is the [HuffPost News Category dataset](https://arxiv.org/abs/2209.11429) (Misra, 2022): about 200,000 articles from 2012–2018. The classes are highly imbalanced. POLITICS is 16.3% of articles, while EDUCATION is 0.5%. Because a model could score well on accuracy just by favoring large classes, I used **macro-F1** (which weights every class equally) as the primary metric.

## Data preparation

- **Cleaned** to 200,125 articles by dropping very short texts, conflicting-label duplicates and near-duplicates.
- **Merged renamed sections.** Exploratory analysis showed several categories replaced one another over time (e.g., WORLDPOST → THE WORLDPOST → WORLD NEWS). Merging them reduced 41 labels to 32.
- **Split** 80/10/10 (stratified, seed 42) with zero text overlap between splits. Vocabulary and class weights were fit on training data only.

<!-- Optional figure: category frequency by year -->
<!-- <img src="/assets/img/huffpost_category_by_year.png" class="img-fluid rounded z-depth-1" alt="Category frequency by year"> -->

## Approach

I compared three model families on the same validation set and metric:

1. **Baseline:** averaged word embeddings (bag-of-words style; ignores word order).
2. **Custom 1D CNN** trained from scratch, with parallel 2–5 word "phrase detectors" (Kim, 2014). I used it to test one hypothesis: *balanced class weights over-correct for imbalance, and softer square-root weights will improve macro-F1.*
3. **BERT** (bert-base-uncased), used two ways: as a frozen feature extractor, and fully fine-tuned on news text.

## Results

| Model | Validation macro-F1 | Accuracy | Lowest class recall | Training time |
|---|---|---|---|---|
| Baseline (averaged embeddings) | 0.506 | 58.3% | 0.33 | 2 min |
| CNN, balanced weights | 0.526 | 59.4% | — | 3 min |
| CNN, square-root weights | 0.552 | 65.2% | 0.23 | 4 min |
| BERT, frozen | 0.573 | 66.6% | — | 6 min |
| **BERT, fine-tuned (final)** | **0.663** | **73.8%** | **0.45** | 43 min |

On the **held-out test set**, the fine-tuned BERT scored **0.659 macro-F1 and 74.0% accuracy**, almost identical to validation, so the model selection didn't overfit.

<!-- Optional figure: per-class F1 comparison (Fig. 4 in report) -->
<!-- <img src="/assets/img/huffpost_class_f1.png" class="img-fluid rounded z-depth-1" alt="Per-class F1 by model"> -->

## Key findings

- **Pretraining mattered most.** Fine-tuned BERT beat the best from-scratch model by 0.11 macro-F1 and was best on all 32 classes. The biggest gains were on categories that depend on phrasing rather than keywords (FIFTY +0.23 F1, GOOD NEWS +0.21).
- **Adapting the model mattered too.** Frozen BERT features were only slightly better than the CNN. The general-purpose representations needed fine-tuning to fit news text.
- **The training objective mattered more than the architecture.** Switching to square-root class weights improved the CNN more than replacing averaged embeddings with convolutions did. The hypothesis was supported: precision rose on 7 of the 8 weakest classes.
- **The remaining errors are mostly a labeling problem.** Labels such as FIFTY, WOMEN and LATINO VOICES describe an *audience*, not a topic, and were involved in about 40% of test errors. Many "mistakes" were defensible. For example, "Trump's Twitter Army" (labeled POLITICS) was predicted as MEDIA.

## What I'd recommend

At 74% accuracy, the model is best used as a **suggestion tool for editors**, not fully automatic labeling, especially for audience-based sections. It's cheap to run (the full 20,000-article test set classified in 23 seconds), so human review and periodic retraining are affordable.

**Next steps:**

- Restructure the label space: merge consistently confused pairs (COLLEGE/EDUCATION, MONEY/BUSINESS) and treat audience labels as a separate, multi-label task.
- Test on a time-based split (train on 2012–2016, test on 2017–2018) to measure how much performance drops on future articles.
- Tune class-weight strength as a hyperparameter and repeat the best runs across several seeds.

---

*References: Devlin et al. (2019), BERT; Kim (2014), CNNs for sentence classification; Misra (2022), News Category Dataset. Full reference list in the technical report.*
