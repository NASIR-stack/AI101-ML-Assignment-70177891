# Task B1 Dataset: Real / Fake Job Posting Prediction

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **Direct Archive URL:** `https://www.kaggle.com/api/v1/datasets/download/shivamb/real-or-fake-fake-jobposting-prediction`
- **File:** `fake_job_postings.csv` (17,880 rows, 18 columns; target: `fraudulent`)

## Download Instructions

### Option 1: Using `curl`
```bash
curl -L -o B1_Fake_Job_Postings/data/b1_jobs.zip \
  https://www.kaggle.com/api/v1/datasets/download/shivamb/real-or-fake-fake-jobposting-prediction
unzip -o B1_Fake_Job_Postings/data/b1_jobs.zip -d B1_Fake_Job_Postings/data/
```

### Option 2: Using Kaggle CLI
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction -p B1_Fake_Job_Postings/data --unzip
```
