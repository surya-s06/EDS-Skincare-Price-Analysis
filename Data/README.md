
# Dataset Documentation

## Dataset Name

Sephora Products and Skincare Reviews

## Source

Kaggle:
https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews

## Dataset Description

The dataset contains product information from Sephora, including product names, brands, prices, customer ratings, review counts, popularity indicators, and product categories.

The original dataset was obtained from Kaggle. No additional primary data collection or web scraping was conducted by the project team.

## Required File

product_info.csv

The separate customer review CSV files are not required for this project.

## Dataset Statistics

| Processing Stage | Records |
|---|---:|
| Original dataset | 8,494 |
| Skincare products | 2,420 |
| Cleaned skincare products | 2,351 |

## Important Attributes

- product_id
- product_name
- brand_name
- price_usd
- rating
- reviews
- loves_count
- primary_category
- secondary_category

## Preprocessing

The preprocessing pipeline includes:

- Filtering skincare products
- Removing records with missing essential values
- Validating prices and ratings
- Checking duplicate product identifiers
- Logarithmic feature transformations
- Categorical encoding

## Download Instructions

1. Visit the Kaggle dataset source.
2. Download the dataset archive.
3. Extract product_info.csv.
4. Upload product_info.csv to the Google Colab session.
5. Execute the project notebook.

## Dataset Attribution

The original dataset is attributed to its respective creator and publisher on Kaggle.

Refer to the original dataset page for licensing information and usage conditions.
