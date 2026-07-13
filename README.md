# Customer Segmentation Using Unsupervised Learning

## Objective

Cluster mall customers based on their annual income and spending score
using K-Means clustering and develop marketing strategies for each
customer segment.

## Dataset

**Mall Customers Dataset**

Features: - CustomerID - Gender / Genre - Age - Annual Income (k\$) -
Spending Score (1-100)

## Libraries Used

-   pandas
-   numpy
-   matplotlib
-   seaborn
-   scikit-learn

## Project Workflow

1.  Import libraries
2.  Load dataset
3.  Explore dataset
4.  Data cleaning
5.  Exploratory Data Analysis (EDA)
6.  Feature selection
7.  Feature scaling
8.  Elbow Method
9.  Train K-Means model
10. Assign cluster labels
11. Evaluate clustering using Silhouette Score
12. Visualize clusters
13. Apply PCA
14. Apply t-SNE (optional)
15. Analyze clusters
16. Suggest marketing strategies
17. Export clustered dataset

## Evaluation

Since K-Means is an unsupervised learning algorithm, Accuracy,
Precision, Recall, and F1-Score are not applicable.

Metrics used: - Silhouette Score - Davies-Bouldin Index (optional) -
Calinski-Harabasz Score (optional)

## Marketing Strategies

-   Cluster 0: High income, high spending -- Premium products, VIP
    memberships, exclusive offers.
-   Cluster 1: High income, low spending -- Personalized promotions and
    loyalty rewards.
-   Cluster 2: Low income, high spending -- Discounts, cashback,
    affordable bundles.
-   Cluster 3: Low income, low spending -- Budget-friendly products and
    coupons.
-   Cluster 4: Average income, average spending -- Cross-selling,
    loyalty programs, personalized recommendations.

## Skills Gained

-   Data preprocessing
-   Exploratory Data Analysis (EDA)
-   Feature scaling
-   K-Means clustering
-   Dimensionality reduction (PCA, t-SNE)
-   Customer segmentation
-   Marketing strategy development
-   Data visualization

## Output

-   Customer clusters
-   PCA and t-SNE visualizations
-   Cluster-wise analysis
-   Marketing recommendations
-   Clustered dataset saved as `Mall_Customers_Clustered.csv`

## Author

Prepared as a Data Science portfolio project using Python and
scikit-learn.
