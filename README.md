# Project-Group-the-TV-Shows-for-a-Streaming-Catalogue

# Netflix TV Shows Clustering & Segmentation Project

This repository analyzes and segments the TV shows in the Netflix dataset using unsupervised learning techniques (K-Means and Hierarchical Agglomerative Clustering). By profiling distinct clusters, we help the content catalogue team design targeted recommendations.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset & Features](#dataset--features)
- [Project Structure & Tasks](#project-structure--tasks)
  - [Task 1: Data Preparation & Scaling](#task-1-data-preparation--scaling)
  - [Task 2: K-Means Clustering ($K=5$)](#task-2-k-means-clustering-k5)
  - [Task 3: Hierarchical Ward Clustering](#task-3-hierarchical-ward-clustering)
  - [Task 4: Feature Ablation & Catalogue Recommendations](#task-4-feature-ablation--catalogue-recommendations)
- [Key Insights & Recommendations](#key-insights--recommendations)
- [How to Run](#how-to-run)

---

## Project Overview
The main goal of this analysis is to group **2,408 TV Shows** into meaningful segments based on five engineered metadata features. We use these segments to extract actionable recommendations for curation, and we evaluate the stability of our groups across different clustering algorithms.

---

## Dataset & Features
The dataset is filtered down to TV Shows from `netflix_titles.csv` with valid age ratings. Five features are extracted:
- **seasons**: Total number of seasons (integer).
- **release_year**: The release year of the show.
- **maturity**: Ordinal scale of maturity rating from 0 (Kids) to 3 (Adults).
- **n_genres**: Count of genres listed for the show.
- **n_countries**: Count of production countries involved.

---

## Project Structure & Tasks

### Task 1: Data Preparation & Scaling
- **Objective:** Filter TV shows, parse release/duration metadata, handle missing ratings, and scale features.
- **Key Finding:** Running K-Means *without* scaling allows a single high-variance column (`release_year`) to completely dominate distance calculations. Standardizing the features ensures balanced and reliable group boundaries.
- **Outputs:** Stored in `results_1`.

### Task 2: K-Means Clustering ($K=5$)
- **Objective:** Determine the optimal number of clusters using the Elbow Method and fit K-Means.
- **Optimal $K$:** Selected $K=5$ based on the elbow plot.
- **Mapping:** Labels are ordered by group size (descending) for consistency.
- **Identified Clusters:**
  - **Group 0:** Standard/Mainstream Teen-Adult TV Shows
  - **Group 1:** International Multi-Country Releases
  - **Group 2:** Long-Running Multi-Season Franchises
  - **Group 3:** Dedicated Kids' TV Programs
  - **Group 4:** Nostalgic Classic TV Series
- **Outputs:** Stored in `results_2`.

### Task 3: Hierarchical Ward Clustering
- **Objective:** Construct a dendrogram on a 40-show subset and apply Hierarchical Agglomerative Clustering with Ward Linkage on the full dataset.
- **Validation:** Cross-tabulation is performed to compare K-Means and Ward alignments. While they strongly agree on the largest cluster (1,042 overlapping elements), boundary misalignments (such as 78 elements from K-Means Cluster 1 moving to Ward Cluster 0) highlight fuzzy, overlapping show boundaries.
- **Outputs:** Stored in `results_3`.

### Task 4: Feature Ablation & Catalogue Recommendations
- **Objective:** Evaluate how removing geographical diversity (`n_countries`) impacts the clustering results.
- **Findings:** Removing `n_countries` results in slight cluster boundary realignments, which demonstrates that geographical distribution shapes a small but noticeable portion of show profiles.
- **Outputs:** Stored in `results_4`.

---

## Key Insights & Recommendations
1. **Target Families:** Group 3 contains a **66.4%** concentration of Kids' TV programming. Curation teams should leverage this dedicated group to design kids/family recommendations.
2. **Handle Fuzzy Boundaries:** High-overlap clusters indicate that some titles situated near the boundaries have dual appeal (e.g., teen drama and international appeal). We recommend using a multi-tag system rather than strict exclusive buckets.
3. **Incorporate Engagement Data:** The structural attributes (genres, countries, seasons) provide excellent categorization, but cannot predict show quality or popularity. Adding viewing hours or audience feedback is essential to build highly relevant recommendation carousels.

---

## How to Run
1. Upload the 'netflix_titles.csv' dataset to your Colab directory.
2. Execute the notebook cells sequentially to clean, scale, visualize, and cluster the dataset.
3. View the final compiled insights by printing the generated `results_1`, `results_2`, `results_3`, and `results_4` dictionaries.
```
