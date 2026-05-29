# 🧴 Sephora Brand Repositioning: Gen Z Consumer Insights Engine
### Corporate Market Research · Unsupervised Machine Learning · Strategic Translation
## Overview

Traditional market research operates in silos — e-commerce transaction data lives separately from public social sentiment, and neither ever reaches a boardroom in actionable form.

This project breaks down those structural boundaries.

By integrating large structured transactional databases with unstructured text streams from public forums (Twitter & Reddit), this end-to-end pipeline segments Sephora's consumer base into statistically validated psychographic clusters — then translates every machine learning output into a C-suite ready strategic playbook for brand repositioning toward the Gen Z demographic.

---

## Repository Structure

```
sephora-consumer-insights/
│
├── data/
│   ├── Sephora Products and Skincare Reviews/    ← Transactional databases & user profiles (5 CSVs)
│   └── Twitter & Reddit Sentiment Dataset/       ← Unstructured social text streams (2 CSVs)
│
├── notebooks/
│   ├── 01_Data_Integration_and_Scoping.ipynb           ← Memory-optimized data ingestion & merging
│   ├── 02_Perceptual_Mapping_Social_Listening.ipynb    ← NLP text vector mining & competitor mapping
│   ├── 03_Consumer_Psychographic_Clustering.ipynb      ← K-Means scaling & hyperparameter optimization
│   └── 04_The_Strategic_Translation.ipynb              ← Category mapping & executive playbooks
│
└── requirements.txt
```

---

## Execution Pipeline

### Step 1 — Data Integration & Scoping

**Objective:** Eliminate database fragmentation and create a unified analytical layer.

Vertically aggregates multiple customer review streams using memory-optimized operations, then performs a relational `LEFT JOIN` against product metadata on the `product_id` foreign key. External macro data streams are safely decoupled to protect the core schema.

**Business output:** A single enriched dataframe that marries microscopic user attributes (skin tone, skin type, age) directly to macroeconomic parameters (price tiers, brand positioning, item cost).

---

### Step 2 — Perceptual Mapping (Social Listening & Competitive Intel)

**Objective:** Extract unbiased competitor positioning directly from the consumer ecosystem.

Uses Regex to isolate target competitor mentions across broad text corpora. Deploys a sentence-level NLP pipeline using the VADER sentiment engine to independently score each phrase along two core consumer criteria: **Price Accessibility** and **Sustainability / Inclusivity**.

**Business output:** A 2D Cartesian Strategy Map that surfaces competitive voids, market threats, and open repositioning opportunities for Sephora relative to competitors.

---

### Step 3 — Consumer Behavioral & Psychographic Segmentation

**Objective:** Map a chaotic consumer base into distinct, statistically validated target groups.

Normalizes mixed numeric traits using `StandardScaler` to remove distance bias, and one-hot encodes categorical demographic variables. Runs a dual hyperparameter optimization routine — **Elbow Method (Inertia)** alongside **Silhouette Coefficient Analysis** — to select the optimal cluster topology.

**Business output:** Moves away from static demographic assumptions toward dynamic, behavior-driven customer clustering that holds up under quantitative validation.

---

### Step 4 — The Strategic Translation (The "Consultant" Layer)

**Objective:** Convert unsupervised ML metrics into high-ROI corporate strategy.

Aggregates categorical modes and behavioral attributes across cluster partitions to extract actionable corporate profiles. Calculates each segment's market share contribution to prioritize resource allocation.

**Business output:** The Consumer Archetype Matrix below — a boardroom-ready decision framework.

---

## Strategic Consumer Archetype Matrix

| Archetype | Dominant Behavioral Signal | Value Profile | Corporate Playbook |
|---|---|---|---|
| **The Conscious Skincare Minimalist** | Clean formulas · Combination skin | High ticket price, Premium value | Ingredient-led marketing, clinical safety validation, brand ethics storytelling |
| **The Price-Sensitive Deal Hunter** | High engagement with dupes · Oily skin | Low ticket price, High volume | Budget mini-sizes at checkout; automated app alerts for flash sales |
| **The Premium Beauty Trend-Setter** | Early luxury adopter · Dry skin | Maximum spend, Max loyalty | Invite-only masterclasses, VIP early-access drops, premium influencer seeding |
| **The Core Routine Pragmatist** | Staple replenishment focus · Varied profile | Predictable LTV, Low churn | Multi-pack subscription bundles, automated replenishment alerts, staple discounts |

---

## Enterprise Value & KPI Impact

**Ad Spend Efficiency** — Replaces generalized marketing blasts with four precision-targeted customer journeys, directly increasing Return on Ad Spend (ROAS).

**Margin Protection** — Restricts promotional discounting strictly to the Price-Sensitive cluster, ensuring premium segments continue purchasing at full luxury retail prices.

**Agile Supply Chains** — Connects social media trend signals in real time to specific product categories, enabling inventory teams to restock high-demand ingredients the moment sentiment rises.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data Engineering | `pandas`, `numpy` |
| NLP & Sentiment | `nltk`, `vaderSentiment`, `re` |
| Machine Learning | `scikit-learn` (K-Means, StandardScaler, Silhouette) |
| Visualization | `matplotlib`, `seaborn` |
| Environment | Python 3.10+, Jupyter Notebook |

---

## Local Setup

```bash
# Clone the repository
git clone https://github.com/Sabarni20/sephora-consumer-insights.git
cd sephora-consumer-insights

# Install dependencies
pip install -r requirements.txt

# Launch notebooks
jupyter notebook
```

Run notebooks in order (`01` → `02` → `03` → `04`) for full pipeline execution.

---

## Dataset

The analysis uses two publicly available datasets:

- **Sephora Products and Skincare Reviews** — product metadata and user review transactions
- **Twitter & Reddit Beauty Sentiment Dataset** — unstructured social text streams for competitive NLP analysis

---

## Author

**Sabarni** · [GitHub](https://github.com/Sabarni20)

*This project was built as a portfolio demonstration of end-to-end data science applied to real-world brand strategy — from raw data ingestion through to boardroom-ready insights.*
