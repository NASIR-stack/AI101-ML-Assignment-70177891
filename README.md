# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026  
**Instructor:** Dr. Muhammad Awais, AI Architect, Department of Intelligent Systems, The University of Lahore

## Student Details

| Field | Value |
| :--- | :--- |
| **Student Name** | Nasir Hussain |
| **SAP ID / Roll No.** | `70177891` |
| **Section** | B (BS RAI, Department of Intelligent Systems) |
| **GitHub Repository** | https://github.com/NASIR-stack/AI101-ML-Assignment-70177891 |
| **Graded Tasks Attempted** | `A2` (Pool A), `B3` (Pool B), `C1` (Pool C) |
| **Bonus (All 9 Tasks)** | No (3 graded tasks completed) |
| **Fixed Random Seed** | `42` |

## Tasks, Notebooks, Reports & Key Results

| Pool | Task ID & Title | Modality | Notebook | Report PDF | Headline Test Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** | **A2:** Concrete Compressive Strength | Numerical | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177891_A2_Report.pdf](A2_Concrete_Strength/report/70177891_A2_Report.pdf) | Gradient Boosting (Eng.): RMSE `4.181` MPa, MAE `2.737`, $R^2 = 0.9322$ |
| **Pool B** | **B3:** Women's Clothing Review Ratings | Mixed (Num + Cat + Text) | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177891_B3_Report.pdf](B3_Clothing_Reviews/report/70177891_B3_Report.pdf) | Logistic Regression (`balanced`): Macro-F1 `0.4912` (3-class: `0.6539`) |
| **Pool C** | **C1:** English → Urdu Neural Machine Translation | Sequence-to-Sequence | [C1_notebook.ipynb](C1_EN_UR_Translation/C1_notebook.ipynb) ([Colab](C1_EN_UR_Translation/C1_notebook_colab.ipynb)) | [70177891_C1_Report.pdf](C1_EN_UR_Translation/report/70177891_C1_Report.pdf) | BiGRU+Luong Beam ($k=4$): BLEU `3.84` / chrF `17.39`; MarianMT: `25.60` / `45.66` |

## Repository Structure

```text
AI101-ML-Assignment-70177891/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A2_Concrete_Strength/
│   ├── A2_notebook.ipynb
│   ├── report/70177891_A2_Report.pdf
│   ├── report/source/main.tex
│   ├── figures/
│   └── data/README.md
├── B3_Clothing_Reviews/
│   ├── B3_notebook.ipynb
│   ├── report/70177891_B3_Report.pdf
│   ├── report/source/main.tex
│   ├── figures/
│   └── data/README.md
└── C1_EN_UR_Translation/
    ├── C1_notebook.ipynb
    ├── C1_notebook_colab.ipynb
    ├── report/70177891_C1_Report.pdf
    ├── report/source/main.tex
    ├── figures/
    └── data/README.md
```

## How to Set Up and Run

1. **Create and activate a Python 3.11 virtual environment:**
   ```bash
   python3.11 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Download datasets (not committed to GitHub):**  
   Follow the per-task instructions in each `data/README.md`:
   - **A2:** Automatically fetched via `ucimlrepo` (`id=165`).
   - **B3:** Download from Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`) into `B3_Clothing_Reviews/data/`.
   - **C1:** Automatically downloaded via Hugging Face `datasets` (`Helsinki-NLP/opus-100`, `en-ur`).

3. **Execute any notebook top-to-bottom:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace A2_Concrete_Strength/A2_notebook.ipynb
   jupyter nbconvert --to notebook --execute --inplace B3_Clothing_Reviews/B3_notebook.ipynb
   jupyter nbconvert --to notebook --execute --inplace C1_EN_UR_Translation/C1_notebook.ipynb
   ```
   > For **Task C1** on a GPU, open `C1_EN_UR_Translation/C1_notebook_colab.ipynb` in Google Colab with `Runtime -> Change runtime type -> T4 GPU`.

4. **Compile LaTeX reports (optional):**
   ```bash
   tectonic A2_Concrete_Strength/report/source/main.tex --outdir A2_Concrete_Strength/report
   tectonic B3_Clothing_Reviews/report/source/main.tex --outdir B3_Clothing_Reviews/report
   tectonic C1_EN_UR_Translation/report/source/main.tex --outdir C1_EN_UR_Translation/report
   ```
