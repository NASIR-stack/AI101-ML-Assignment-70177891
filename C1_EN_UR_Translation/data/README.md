# Dataset: OPUS-100 English–Urdu (Task C1)

- **Name:** OPUS-100 (`en-ur` configuration)
- **Source:** Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Baseline Model:** `Helsinki-NLP/opus-mt-en-ur` (https://huggingface.co/Helsinki-NLP/opus-mt-en-ur)
- **Raw Split Sizes:** ~753,913 training pairs, 2,000 validation pairs, 2,000 test pairs (exact counts recorded by the notebook)
- **Subset Used:** Cleaned 50,000-pair training subset (sampled deterministically with `seed = 42` after applying all cleaning filters) + cleaned/full 2,000 validation and 2,000 test pairs (evaluated on the official 2,000 test pairs as required)

## How to Download

The notebook downloads the dataset automatically using Hugging Face `datasets`:

```python
from datasets import load_dataset

en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```

Do not commit cached Parquet/Arrow files or model weights (`*.pt`) to GitHub; `.gitignore` excludes them automatically.
