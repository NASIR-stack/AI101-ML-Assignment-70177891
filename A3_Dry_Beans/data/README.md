# Dataset: Dry Bean Dataset (Task A3)

- **Name:** Dry Bean Dataset
- **Source:** UCI Machine Learning Repository (ID 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **License:** CC BY 4.0
- **Size & Shape:** 13,611 samples × 16 numeric shape/morphological features across 7 dry-bean varieties (`DERMASON`, `SIRA`, `SEKER`, `HOROZ`, `CALI`, `BARBUNYA`, `BOMBAY`)

## How to Download

Fetched automatically via `ucimlrepo.fetch_ucirepo(id=602)` and cached locally in `A3_Dry_Beans/data/dry_bean.csv` (ignored by `.gitignore`):

```python
from ucimlrepo import fetch_ucirepo
bean = fetch_ucirepo(id=602)
```
