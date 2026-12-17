---
layout: page
title: "Profit vs. Satisfaction in E-Commerce"
description: MS Data Science capstone — what drives order profit and customer reviews across two online retailers
summary: Capstone project analyzing both sides of the e-commerce trade-off. On a US retailer's sales data, gradient boosting explained 90% of order-level profit (vs. 39% for a linear model) and flagged low-profit orders with 90% accuracy; discounting was the strongest drag on profit. On ~110,000 Olist marketplace orders, late delivery was the dominant driver of poor reviews. Recommendations covered discount limits, regional furniture pricing, and proactive delivery communication.
img: assets/img/ecommerce_capstone_cover.png
importance: 1
category: business insights
---

**Tools:** Python, pandas, scikit-learn (regression, classification, PCA, clustering), matplotlib/seaborn
**Context:** Boston University, MS Data Science — Integrated Capstone (DX799), Fall 2026

[📓 US E-Commerce notebook](https://github.com/alyssaplayer/BU_OMDS_APlayerRepo/blob/main/Capstone/DX799_Capstone_USRecords_FINALVERSION.ipynb) · [📓 Olist notebook](https://github.com/alyssaplayer/BU_OMDS_APlayerRepo/blob/main/Capstone/DX799_Capstone_OList_Marketing_FINALVERSION.ipynb) · [📄 Full report (PDF)](/assets/pdf/Ecommerce_Capstone_Report.pdf)

---

## The question

Online retailers have to balance **profit** against the **customer satisfaction** that drives repeat business. Deep discounts can lift sales but hurt margins. Late deliveries can cost a customer for good.

I looked at both sides using two public datasets:

| | US E-Commerce | Olist (Brazil) |
|---|---|---|
| **Question** | What drives order-level profit? | What drives customer review scores? |
| **Data** | 3,312 order lines, 2020 | ~110,000 order items, 2016–2018 |
| **Target** | Profit ($) | Review score (1–5 stars) |
| **Stakeholders** | Regional sales, demand analytics, supply chain | Logistics, marketing analytics, seller operations |

The datasets can't be linked, so each answers one half of the question.

## Approach

- **Cleaning:** Profit was heavily skewed (from –$3,390 to $6,720), so I capped it at the 1st and 99th percentiles rather than dropping real large orders. For Olist, I joined 8 relational tables (orders, items, products, sellers, customers, payments, reviews) into one dataset.
- **Feature engineering:** I focused on things a team can act on. For the US data: discount, sub-category, region, ship mode, order timing. For Olist: *delivery delay* (actual vs. promised date), carrier handoff time, listing quality and seller history.
- **Modeling:** Each dataset was compared against simple baselines (linear regression and majority-class guessing), then tree-based models (random forest, gradient boosting), KNN and SVM, all evaluated on held-out data.
- **Unsupervised:** PCA, and K-means, hierarchical and DBSCAN clustering, to look for hidden customer segments.

## Results

**Profit is highly predictable.**

| Model | Test R² | RMSE |
|---|---|---|
| Linear regression (baseline) | 0.39 | $91.21 |
| KNN | 0.51 | — |
| **Gradient boosting** | **0.90** | **$36.81** |

A random forest sorted orders into high vs. low profit with **90.1% accuracy** (vs. 54.8% for guessing and 78.0% for logistic regression). Gradient boosting cut prediction error by 60% compared with the linear model.

**Satisfaction is harder to predict.** The best model (random forest) was right **63.8%** of the time, vs. 58.1% for always predicting 5 stars. It reliably separated very happy (5★) from very unhappy (1★) customers, but couldn't tell the middle ratings apart.

<!-- Optional figure: feature importances for both models (Fig. 4 in report) -->
<!-- <img src="/assets/img/capstone_feature_importance.png" class="img-fluid rounded z-depth-1" alt="Random forest feature importances"> -->

## Key findings

- **Discounting is the biggest drag on profit.** Sales and discount dominated the profit model. Tables and Supplies were the sub-categories most associated with lower profit.
- **Technology was the most profitable category in every region.** Furniture *lost money on average* in the Central and South regions.
- **Delivery timeliness drives satisfaction.** Delivery delay was the strongest predictor of review score, about twice as important as any other feature.
- **First impressions are everything for Olist.** Only 3.4% of orders came from returning customers, so the first delivery is effectively the only chance to earn repeat business.
- **No hidden segments.** Clustering mostly rediscovered existing labels like sub-category. The existing categories already capture the structure in the data.

## Recommendations

**For the US retailer**
- Set discount limits for low-margin sub-categories, with approval needed above a threshold.
- Review furniture pricing and fulfillment in the Central and South regions.
- Prioritize technology in inventory and marketing.
- Use the classifier as a pre-approval check to flag likely low-profit orders *before* a discount is applied.

**For Olist**
- Set more realistic delivery estimates on routes that are often late, and track carrier handoff time as an early warning.
- Contact customers proactively when an order is running late, before they leave a review.
- Score sellers only on their past orders, with minimum-review thresholds so small sellers aren't unfairly penalized.

## Limitations & next steps

- Some Olist features (seller average score, review response time) leak information from the review itself, so the satisfaction results are an **upper bound**. The next step is to rebuild them using only information available at the time of the order, and to split by order rather than by row.
- Undelivered orders (disproportionately 1-star) had to be excluded, so the model describes customers who received their orders.
- Feature importances show association, not causation. Discount limits and delivery-window changes should be tested with A/B experiments before rollout.
- Product cost data would separate margin from discount effects, and text analysis of review comments could pinpoint specific complaints.

---

*Data: Ahmad (2020), US E-Commerce Records 2020, Kaggle; Olist (2018), Brazilian E-Commerce Public Dataset, Kaggle. Full references in the report.*
