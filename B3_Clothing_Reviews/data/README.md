# Dataset: Women's E-Commerce Clothing Reviews (Task B3)

- **Name:** Women's E-Commerce Clothing Reviews
- **Source:** Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **License:** CC0: Public Domain
- **Size:** 23,486 raw records × 10 feature/target columns (22,641 after dropping 845 rows with missing `Review Text`)

## How to Download

Place your Kaggle API token at `~/.kaggle/kaggle.json` (or download from the URL above) and run:

```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p B3_Clothing_Reviews/data/
```

This creates `B3_Clothing_Reviews/data/Womens Clothing E-Commerce Reviews.csv` (ignored by git via `.gitignore`).
