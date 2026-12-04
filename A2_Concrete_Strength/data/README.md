# Dataset: Concrete Compressive Strength (Task A2)

- **Name:** Concrete Compressive Strength
- **Source:** UCI Machine Learning Repository (Dataset ID: 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **DOI:** `10.24432/C5PK67`
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Original Author:** Prof. I-Cheng Yeh, Department of Information Management, Chung-Hua University, Taiwan (1998)

## How to Download

The notebook fetches the dataset automatically via the `ucimlrepo` Python package and saves a local CSV cache under `data/concrete_compressive_strength.csv` (ignored by git):

```python
from ucimlrepo import fetch_ucirepo

concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```

Alternatively, download the Excel file (`Concrete_Data.xls`) directly from the UCI repository URL above and place it in `A2_Concrete_Strength/data/`.
