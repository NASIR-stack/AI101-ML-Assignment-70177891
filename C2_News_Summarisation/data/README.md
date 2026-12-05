# Task C2 Dataset: BBC News Abstractive Summarisation (XSum)

- **Source:** Hugging Face Datasets (`EdinburghNLP/xsum`)
- **Official Splits:** `train` (204,045), `validation` (11,332), `test` (11,334)
- **Subset Used (`SEED = 42`):** `20,000` train / `1,000` validation / `1,000` test sampled deterministically via `.shuffle(seed=42).select(...)`

## Download Instructions

```python
from datasets import load_dataset
ds = load_dataset("EdinburghNLP/xsum")
train_sub = ds["train"].shuffle(seed=42).select(range(20000))
val_sub = ds["validation"].shuffle(seed=42).select(range(1000))
test_sub = ds["test"].shuffle(seed=42).select(range(1000))
```
