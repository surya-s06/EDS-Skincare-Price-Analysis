


# Beyond the Price Tag: A Data-Driven Analysis of Skincare Pricing and Consumer Satisfaction

## Project Overview

This project investigates whether higher skincare product prices are associated with greater customer satisfaction using statistical analysis, machine learning, and a category-based Value for Money Index (VMI).

The project was developed as part of the Essentials of Data Science (EDS) course at Mahindra University.

Colab link: [https://colab.research.google.com/drive/1QmBJZnnmVPwoCs9KOdngjH3lErUiupB8](url)

Youtube Video link (Demonstration): [https://www.youtube.com/watch?v=_keoVsLGTvU](url)

## Research Objectives

- Investigate the relationship between skincare prices and customer ratings.
- Compare customer satisfaction across different price tiers.
- Examine category-specific price-rating relationships.
- Develop a category-based Value for Money Index.
- Evaluate the predictive contribution of price, category, review count, and popularity.

## Dataset

The project uses the publicly available Sephora Products and Skincare Reviews dataset from Kaggle.

Dataset source:
https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews

- Original dataset: 8,494 products
- Skincare products: 2,420
- Final cleaned dataset: 2,351 products
- Original attributes: 27

Only the product_info.csv file is required for this analysis.

## Methodology

### Data Preprocessing

- Filtering skincare products
- Handling missing values
- Validating prices, ratings, and review counts
- Checking duplicate product identifiers
- Logarithmic feature transformations
- One-hot encoding of categorical features

### Exploratory Data Analysis

- Price and rating distributions
- Price-rating relationships
- Category-specific analysis
- Review-count sensitivity analysis

### Statistical Analysis

- Pearson correlation
- Spearman correlation
- Bootstrap confidence intervals
- Kruskal-Wallis test
- Mann-Whitney U test
- Bonferroni correction
- Statistical effect-size analysis

### Value for Money Index (VMI)

The proposed VMI combines review-count-adjusted customer ratings with category-relative product prices.

The final recommendation criteria include:

- Minimum of 50 customer reviews
- Minimum customer rating of 4.0
- Smoothing parameter of 50

Sensitivity analysis evaluates smoothing parameters of 20, 50, and 100.

### Machine Learning Models

Seven predictive approaches were evaluated:

1. Mean Prediction Baseline
2. Linear Regression (Raw Price)
3. Linear Regression (Log Price)
4. Multiple Linear Regression
5. Ridge Regression
6. Lasso Regression
7. Random Forest Regression

### Model Evaluation

- 80:20 train-test split
- Five-fold cross-validation
- Nested cross-validation for tuned models
- Grid search hyperparameter tuning
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R2)
- Feature ablation
- Residual and prediction error analysis

## Key Results

### Statistical Findings

| Metric | Result |
|---|---:|
| Pearson correlation | -0.0050 |
| Spearman correlation | 0.1305 |
| Bootstrap 95% CI | 0.0934–0.1699 |
| Affordable mean rating | 4.132 |
| Mid-range mean rating | 4.277 |
| Premium mean rating | 4.240 |

The results indicate a weak positive monotonic relationship between skincare prices and customer ratings.

### Model Performance

| Model | CV R2 | Test MAE | Test R2 |
|---|---:|---:|---:|
| Mean Baseline | -0.0008 | 0.3666 | -0.0016 |
| Raw Price | -0.0014 | 0.3670 | -0.0027 |
| Log Price | 0.0039 | 0.3627 | 0.0138 |
| Multiple Linear | 0.0660 | 0.3496 | 0.0402 |
| Ridge | 0.0671 | 0.3509 | 0.0420 |
| Lasso | 0.0663 | 0.3514 | 0.0414 |
| Random Forest | 0.0915 | 0.3491 | 0.0313 |

Random Forest achieved the strongest cross-validation performance, while Ridge Regression achieved the highest held-out R2.

All models explained less than 5% of the held-out variation in customer ratings.

## Visualizations

### Price Distribution

![Price Distribution](figures/01_price_distribution.png)

### Rating Distribution

![Rating Distribution](figures/02_rating_distribution.png)

### Model Performance Comparison

![Model Performance](figures/15_model_r2_comparison.png)

### Feature Ablation

![Feature Ablation](figures/19_feature_ablation.png)

Additional visualizations are available in the figures directory.

## Project Structure

    EDS-Skincare-Price-Analysis/
    ├── data/
    │   └── README.md
    ├── notebooks/
    │   └── skincare_analysis.ipynb
    ├── figures/
    ├── results/
    ├── report/
    │   └── research_paper.pdf
    ├── README.md
    ├── requirements.txt
    └── .gitignore

## How to Run the Project

### Google Colab (Recommended)

1. Download the notebook from the notebooks directory.
2. Open https://colab.research.google.com/
3. Upload skincare_analysis.ipynb.
4. Download product_info.csv from the dataset source.
5. Upload product_info.csv to the Colab session.
6. Select Runtime > Run all.
7. Wait for all experiments to complete.
8. Download the generated results ZIP archive.

The notebook generates statistical results, model performance tables, visualizations, and prediction error analysis.

## Dependencies

- Python
- pandas
- NumPy
- SciPy
- scikit-learn
- matplotlib
- seaborn

The required Python packages are listed in requirements.txt.

## Conclusion

Higher skincare prices are not reliable indicators of greater customer-reported satisfaction. Product category, review count, and popularity provide additional predictive information, although overall predictive performance remains limited.

The proposed Value for Money Index provides a category-aware approach to identifying affordable and favourably rated skincare products.

Customer ratings should not be interpreted as objective measures of clinical effectiveness.

## Research Paper

[Read the full research paper](report/research_paper.pdf)

## Project Demonstration Video

[Click here to watch our project demonstration video](https://youtu.be/_keoVsLGTvU?si=W7KPLaSWE1cjcaWz)

## Acknowledgments

- Sephora Products and Skincare Reviews dataset
- Kaggle
- Open-source Python libraries
- OpenAI ChatGPT for development, debugging, methodological refinement, and documentation assistance


## Team Members

- Tanushka Angati - SE24UCSE148
- Surya Sivakumar - SE24UARI178

Individual contributions are documented in the final research paper.
