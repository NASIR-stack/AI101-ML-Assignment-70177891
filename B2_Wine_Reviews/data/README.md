# Task B2 Dataset: Wine Critic Reviews (130k)

- **Source:** Kaggle (`zynicide/wine-reviews`)
- **Direct Archive URL:** `https://www.kaggle.com/api/v1/datasets/download/zynicide/wine-reviews`
- **Primary File:** `winemag-data-130k-v2.csv` (129,971 rows, 14 columns; target: `points` in `[80, 100]`)

## Download Instructions

### Option 1: Using `curl`
```bash
curl -L -o B2_Wine_Reviews/data/b2_wine.zip \
  https://www.kaggle.com/api/v1/datasets/download/zynicide/wine-reviews
unzip -o B2_Wine_Reviews/data/b2_wine.zip -d B2_Wine_Reviews/data/
```

### Option 2: Using Kaggle CLI
```bash
kaggle datasets download -d zynicide/wine-reviews -p B2_Wine_Reviews/data --unzip
```
