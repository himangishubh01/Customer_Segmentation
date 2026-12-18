# Customer Segmentation

Groups 2,240 customers by income, spending and buying habits, then trains a classifier to assign customers to those groups.

## Results

**Clustering:** K-Means with three clusters scored best among the methods compared.

| Method (3 clusters) | Silhouette score |
| --- | --- |
| **K-Means** | **0.51** |
| Gaussian Mixture | 0.48 |
| Agglomerative | 0.45 |

**Classification:** CatBoost predicted a customer's segment with 97.3% accuracy on a 20% test split, the best of eight models.

## How it works

1. **Prepare:** fill missing incomes with the median and create features such as age, family size and total spending.
2. **Explore:** check distributions, correlations and multicollinearity.
3. **Cluster:** scale the data, reduce it to two dimensions with PCA, and compare clustering methods.
4. **Classify:** use the K-Means segments as labels and compare eight classifiers.

## Limitations

- The silhouette score is measured on two PCA components. On the full scaled feature set it is 0.215, so the segments overlap.
- The classifier learns labels created by K-Means. Its accuracy shows how well it reproduces the segments, not whether they are right.

## Run it

1. Install the packages:

   ```bash
   pip install pandas numpy scikit-learn statsmodels xgboost catboost matplotlib seaborn plotly notebook
   ```

2. Place `marketing_campaign.csv` next to the notebook. The dataset is not included in this repository.
3. Open `CUSTOMER_CATEGORIZER.ipynb` and run the cells in order.
