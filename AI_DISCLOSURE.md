# AI Use Disclosure

**Student:** Nasir Hussain | **Roll No / SAP ID:** 70177891 | **Section:** B (BS RAI)  
**Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026

## Disclosure Statement (All 9 Tasks)

I used Antigravity (Google) with Gemini 4 Hydrogen for generating notebook code, running experiments, and drafting report text. The following parts were generated or substantially assisted by AI:

- **Task A1 (Breast Cancer Diagnostic):** Exploratory correlation analysis, leakage-free scikit-learn `Pipeline` tuning (`StratifiedKFold`), precision-recall threshold calibration (`0.30` operating point), feature-importance inspection, and IEEE LaTeX drafting (`A1_Breast_Cancer/`).
- **Task A2 (Concrete Compressive Strength):** EDA histogram/correlation/scatter plotting code, scikit-learn `Pipeline`/`GridSearchCV` hyperparameter tuning boilerplate, error-analysis breakdown scripts, and IEEE two-column LaTeX report drafting (`A2_Concrete_Strength/`).
- **Task A3 (Dry Bean Variety Recognition):** Multiclass EDA/PCA projection plotting, `class_weight='balanced'` and `PCA` ($k=2,4,8,16$) comparison loops, $7 \times 7$ confusion matrix diagnostics, and IEEE LaTeX drafting (`A3_Dry_Beans/`).
- **Task B1 (Fraudulent Job Postings Detection):** HTML cleaning preserving EMSCAD placeholders, structured + TF-IDF feature fusion (`ColumnTransformer`/`hstack`), imbalance strategy and validation threshold tuning, mandatory modality ablation, false-positive case extraction, and IEEE LaTeX drafting (`B1_Fake_Job_Postings/`).
- **Task B2 (Wine Critic Score Regression):** Pre-split deduplication checks, $\log(\text{price})$ and top-$N$ OHE + TF-IDF feature engineering, Ridge/LinearSVR/HistGBR hyperparameter sweeps, mandatory ablation, score-band MAE breakdown, counterfactual duplicate-leakage check, and IEEE LaTeX drafting (`B2_Wine_Reviews/`).
- **Task B3 (Women's E-Commerce Clothing Reviews):** Dataset cleaning and `Recommended IND` leakage exclusion, EDA visualisations, `ColumnTransformer` feature pipelines, class-weight tuning and mandatory modality ablation code, 3-class re-framing evaluation, error-analysis scripts, and IEEE two-column LaTeX report drafting (`B3_Clothing_Reviews/`).
- **Task C1 (English-to-Urdu Neural Machine Translation):** OPUS-100 sequential cleaning filter script, SentencePiece BPE training setup, PyTorch BiGRU + Luong attention encoder–decoder implementation, greedy and beam-search ($k=4$) decoding loops, `Helsinki-NLP/opus-mt-en-ur` (MarianMT) evaluation script, attention heat-map visualisations, Colab GPU variant notebook, and LaTeX report drafting (`C1_EN_UR_Translation/`).
- **Task C2 (Abstractive News Summarisation on XSum):** $20\text{k}/1\text{k}/1\text{k}$ subset sampling, novel n-gram and compression-ratio analysis, Lead-1 baseline evaluation, SentencePiece BPE-8k + BiGRU-Attention Seq2Seq implementation, `t5-small` zero-shot and local decoder fine-tuning scripts, input-truncation and hallucination-audit scripts, Colab GPU notebook, and LaTeX report drafting (`C2_News_Summarisation/`).
- **Task C3 (Image Captioning on Flickr8k):** Image-level $6{,}000/1{,}000/1{,}091$ split logic, frozen ResNet-50 and EfficientNet-B0 feature-caching pipeline, Merge-LSTM PyTorch module, greedy vs.\ beam ($k=3,5$) multi-reference BLEU-$1..4$ and distinct-word evaluation, $2\times 3$ qualitative example panel, and LaTeX report drafting (`C3_Image_Captioning/`).

I verified this content by executing every notebook top-to-bottom on the actual datasets, inspecting all generated figures, confusion/error diagnostics, and sampled qualitative/hallucination audits (including reading all 20 sampled Task C2 summaries against full source articles), and checking every number, table, and example in all 9 compiled PDF reports directly against saved notebook outputs. All experiments, results, and analysis in this repository were produced and checked by me, and I take full responsibility for this work.
