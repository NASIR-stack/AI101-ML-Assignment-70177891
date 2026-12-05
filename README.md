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
| **Primary Graded Tasks** | `A2` (Pool A), `B3` (Pool B), `C1` (Pool C) |
| **Bonus Tasks Attempted** | `A1`, `A3` (Pool A), `B1`, `B2` (Pool B), `C2`, `C3` (Pool C) — **All 9 Tasks Completed** |
| **Fixed Random Seed** | `42` |

## Tasks, Notebooks, Reports & Headline Test Results

### Primary Graded Tasks (3)

| Pool | Task ID & Title | Modality | Notebook | Report PDF | Headline Test Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** | **A2:** Concrete Compressive Strength | Numerical | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177891_A2_Report.pdf](A2_Concrete_Strength/report/70177891_A2_Report.pdf) | Gradient Boosting (Eng.): RMSE `4.181` MPa, MAE `2.737`, $R^2 = 0.9322$ |
| **Pool B** | **B3:** Women's Clothing Review Ratings | Mixed (Num + Cat + Text) | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177891_B3_Report.pdf](B3_Clothing_Reviews/report/70177891_B3_Report.pdf) | Logistic Regression (`balanced`): Macro-F1 `0.4912` (3-class: `0.6539`) |
| **Pool C** | **C1:** English -> Urdu Neural Machine Translation | Sequence-to-Sequence | [C1_notebook.ipynb](C1_EN_UR_Translation/C1_notebook.ipynb) ([Colab](C1_EN_UR_Translation/C1_notebook_colab.ipynb)) | [70177891_C1_Report.pdf](C1_EN_UR_Translation/report/70177891_C1_Report.pdf) | BiGRU+Luong Beam ($k=4$): BLEU `3.84` / chrF `17.39`; MarianMT: `25.60` / `45.66` |

### Bonus Tasks (+5 Extra Marks — Remaining 6 Tasks)

| Pool | Task ID & Title | Modality | Notebook | Report PDF | Headline Test Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** | **A1:** Breast Cancer Diagnostic | Numerical | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177891_A1_Report.pdf](A1_Breast_Cancer/report/70177891_A1_Report.pdf) | Logistic Regression (`C=0.1, balanced`): F1 `0.9880`, Recall `0.9762`, AUC `0.9977` |
| **Pool A** | **A3:** Dry Bean Variety Recognition | Numerical | [A3_notebook.ipynb](A3_Dry_Beans/A3_notebook.ipynb) | [70177891_A3_Report.pdf](A3_Dry_Beans/report/70177891_A3_Report.pdf) | SVM (RBF, `C=10, gamma=0.05`): Macro-F1 `0.9344` (`0.9353` balanced); PCA $k=8$: `100%` |
| **Pool B** | **B1:** Fraudulent Job Postings Detection | Mixed (Tabular + Text) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177891_B1_Report.pdf](B1_Fake_Job_Postings/report/70177891_B1_Report.pdf) | Linear SVM (`C=1.0, tau*=0.209`): PR-AUC `0.9514`, Fraud F1 `0.8770`, Acc `0.9888` |
| **Pool B** | **B2:** Wine Critic Score Regression (130k) | Mixed (Tabular + Text) | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177891_B2_Report.pdf](B2_Wine_Reviews/report/70177891_B2_Report.pdf) | Ridge Combined (`alpha=2.0`, dedup $119{,}955$): MAE `1.1738`, RMSE `1.4889`, $R^2=0.7687$ |
| **Pool C** | **C2:** Abstractive News Summarisation (XSum) | Seq2Seq Text | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) ([Colab](C2_News_Summarisation/C2_notebook_colab.ipynb)) | [70177891_C2_Report.pdf](C2_News_Summarisation/report/70177891_C2_Report.pdf) | T5-small Decoder-FT: ROUGE-1/2/L `24.91/5.77/18.98` (vs. Lead-1 `16.77/1.62/12.35`) |
| **Pool C** | **C3:** Image Captioning (Flickr8k) | Vision + Sequence | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177891_C3_Report.pdf](C3_Image_Captioning/report/70177891_C3_Report.pdf) | ResNet-50 Merge-LSTM Beam ($k=3$): BLEU-1 `0.6314`, BLEU-4 `0.2072` (EffNet: `0.1942`) |

## Repository Structure

Each task folder (`A1_Breast_Cancer/`, `A2_Concrete_Strength/`, `A3_Dry_Beans/`, `B1_Fake_Job_Postings/`, `B2_Wine_Reviews/`, `B3_Clothing_Reviews/`, `C1_EN_UR_Translation/`, `C2_News_Summarisation/`, `C3_Image_Captioning/`) follows the identical layout:

```text
AI101-ML-Assignment-70177891/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
└── <Task_Folder>/
    ├── <TaskID>_notebook.ipynb
    ├── report/70177891_<TaskID>_Report.pdf
    ├── report/source/main.tex
    ├── figures/
    └── data/README.md          # Download instructions (datasets/weights gitignored)
```

## How to Set Up and Run

1. **Create and activate a Python 3.11 virtual environment:**
   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Download datasets (not committed to GitHub):**  
   Follow the per-task instructions in each `data/README.md`:
   - **A1 / A2 / A3:** Automatically fetched via `ucimlrepo` (`id=17`, `165`, `602`) or scikit-learn.
   - **B1 / B2 / B3 / C3:** Download from Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`, `zynicide/wine-reviews`, `nicapotato/womens-ecommerce-clothing-reviews`, `adityajn105/flickr8k`) into each task's `data/` folder.
   - **C1 / C2:** Automatically downloaded via Hugging Face `datasets` (`Helsinki-NLP/opus-100`, `EdinburghNLP/xsum`).

3. **Execute any notebook top-to-bottom:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace <Task_Folder>/<TaskID>_notebook.ipynb
   ```
   > For **C1** and **C2** on a GPU, open `C1_notebook_colab.ipynb` or `C2_notebook_colab.ipynb` in Google Colab with `Runtime -> Change runtime type -> T4 GPU`.

4. **Compile LaTeX reports (optional):**
   ```bash
   tectonic <Task_Folder>/report/source/main.tex --outdir <Task_Folder>/report
   ```
