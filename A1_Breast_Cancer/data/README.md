# Dataset: Breast Cancer Wisconsin (Diagnostic) (Task A1)

- **Name:** Breast Cancer Wisconsin (Diagnostic)
- **Source:** UCI Machine Learning Repository (ID 17) / `sklearn.datasets.load_breast_cancer()`
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **License:** CC BY 4.0
- **Size & Shape:** 569 samples × 30 real-valued cell-nucleus features; target: Malignant (`212`) vs. Benign (`357`)

## How to Load

Loaded directly via scikit-learn in `A1_notebook.ipynb` (with malignant mapped to positive class `1` and benign to `0`):

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
