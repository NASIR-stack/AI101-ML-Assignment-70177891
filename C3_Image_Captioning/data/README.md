# Task C3 Dataset: Flickr8k Image Captioning

- **Source:** Kaggle (`adityajn105/flickr8k`)
- **Direct Archive URL:** `https://www.kaggle.com/api/v1/datasets/download/adityajn105/flickr8k`
- **Contents:** `Images/` (8,091 JPEG images) and `captions.txt` (40,455 captions; 5 reference captions per image)

## Download Instructions

### Option 1: Using `curl`
```bash
curl -L -o C3_Image_Captioning/data/flickr8k.zip \
  https://www.kaggle.com/api/v1/datasets/download/adityajn105/flickr8k
unzip -o C3_Image_Captioning/data/flickr8k.zip -d C3_Image_Captioning/data/
```

### Option 2: Using Kaggle CLI
```bash
kaggle datasets download -d adityajn105/flickr8k -p C3_Image_Captioning/data --unzip
```
