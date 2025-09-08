# Neuro-Symbolic Recommendation System

This repository contains the implementation of our **Neuro-Symbolic Machine Learning project**, developed as part of CS6964 at the University of Utah. The project explores a hybrid approach combining **neural networks, symbolic reasoning, and contrastive learning** to build smarter, more interpretable recommendation systems.

---

## 📌 Problem Statement

Traditional recommendation systems often face limitations:

* **Collaborative filtering** struggles with sparse data.
* **Purely neural approaches** may ignore explicit rules like “frequently purchased together” items.
* **Interpretability issues** make it difficult for users to trust recommendations.

Our project addresses these challenges by blending:

* **Contrastive Learning** → to distinguish between positive and negative user feedback.
* **Symbolic Reasoning** → to encode rules such as co-purchase patterns.
* **Neural Representations** → to capture hidden patterns in large datasets.

---

## 🎯 Motivation

Recommendation systems power modern e-commerce platforms, but they often fail to be both **personalized** and **understandable**.
Our work combines the clarity of symbolic reasoning with the flexibility of deep learning, making the recommendations **logical, interpretable, and aligned with user sentiment**.

---

## 📚 Dataset

We used the **Amazon Reviews 2023 dataset** (McAuley Lab, Hugging Face):

* **571.54M reviews** and \~48M products.
* Selected categories: **Baby Products, Appliances, Handmade Products**.
* Filtered to users with ≥20 purchase history items.
* Final dataset: **7,297 users, 43,528 products**.

Frequent co-purchases were identified using the **Apriori algorithm**, yielding **717 frequent item pairs** used for data augmentation.

---

## 🛠 Methods

### Baselines

* **Multi-Label Classification**: Reformulated recommendation as predicting multiple future items simultaneously.
* **Encoder-Decoder**: Predicted up to 5 items from a fixed input sequence.

### Enhancements

1. **Data Augmentation** → Logic-based rules from co-purchase patterns.
2. **Contrastive Learning** → Positive/negative review embeddings guide predictions.
3. **Architectural Change** → Category-first prediction to reduce search space.

---

## 📊 Evaluation

Metrics: **Top-k Recall & Precision** (k ∈ {1,3,5})

| Approach             | Recall\@5 | Precision\@5 |
| -------------------- | --------- | ------------ |
| Baseline             | 0.07%     | 0.01%        |
| Data Augmentation    | 11.85%    | 2.63%        |
| Contrastive Learning | 11.71%    | 2.60%        |
| Architectural Change | 0.07%     | 0.01%        |

Results show that **data augmentation** and **contrastive learning** significantly improve recall and precision.

---

## 🚀 Key Learnings & Challenges

* **Product similarity** (many near-duplicate titles) confused models.
* **Transformers** overfit on frequent items due to sparse data.
* **Hierarchical category predictions** skewed toward popular categories.
* **Imbalanced dataset** (many one-off products) limited diversity in recommendations.

---

## 🔮 Future Work

* Expand dataset with more categories and users.
* Explore **Graph Neural Networks** and **Factorization Machines**.
* Incorporate **timestamps** to capture seasonality and evolving preferences.
* Leverage **user similarity** to improve personalization.

---
