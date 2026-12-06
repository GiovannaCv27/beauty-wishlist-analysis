# beauty-wishlist-analysis
What makes a skincare product a favorite? Python analysis of 2,420 Sephora products comparing Linear Regression, Decision Tree, and Random Forest (best test R² 0.62).
# The Beauty Wishlist: What Drives Skincare Favorites at Sephora

**Question:** Which skincare products deserve more attention for campaigns and merchandising tests?
Using product "favorites" (loves) as a signal of consumer interest, this project asks which product characteristics help explain it.

> Collaborative project with Ana Campos. Independent portfolio project using public data, not commissioned by Sephora.

## Data
- Sephora Products and Skincare Reviews (Kaggle), `product_info.csv`
- Filtered from 8,494 products to **2,420 skincare products** across 143 brands
- **Target:** `loves_count` (number of times a product was favorited)
- Cleaning: 69 missing ratings and review counts filled with training-set medians; no duplicates or invalid values; outliers inspected and kept

## Approach
1. Exploratory analysis of favorites by category, price, rating, and reviews
2. 80/20 train/test split; brands and categories one-hot encoded on training data only (8 predictors → 155 columns), with multicollinearity checked (VIF < 5)
3. Compared three models on the same test set: Linear Regression, Decision Tree, Random Forest

## Results
| Model | Test R² | Test RMSE | Test MAE |
|---|---|---|---|
| **Random Forest** | **0.62** | **24,300** | **12,464** |
| Linear Regression | 0.56 | 25,928 | 16,111 |
| Decision Tree | 0.53 | 26,722 | 14,474 |

- **Review count is the strongest signal of favorites** (r = 0.72), and the top feature in the Random Forest, followed by brand and price
- **Price and rating alone say little:** correlations of about −0.11 and 0.01
- **Attention is very uneven:** mean of 27,111 favorites vs. a median of 10,074
- **Lip care stands out:** Lip Balms & Treatments have a median of 26,121 favorites, vs. 8,788 for Moisturizers

## Takeaways
- Choose products to promote using category, brand, and customer activity, not price or rating alone
- Test lip care products in a small visibility or campaign trial, then measure conversion and revenue

## Limitations and next steps
- Favorites are not purchases; product age and exposure may drive both reviews and favorites
- Average error (MAE about 12,464) is large relative to the median, so estimates should be used with caution
- Feature importance shows what predicts, not what causes
- **Next steps:** add launch dates, exposure, and sales data before drawing stronger business conclusions

## Tools
Python · pandas · NumPy · scikit-learn · Matplotlib · seaborn · Databricks SQL

🔗 Full write-up: [giovannacalabresev.com/beauty-wishlist](https://giovannacalabresev.com/beauty-wishlist/)
