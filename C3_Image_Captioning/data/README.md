# Data: Flickr8k

The dataset is not stored in this repository (about 1 GB).

- Source: Kaggle, https://www.kaggle.com/datasets/adityajn105/flickr8k (licence CC0-1.0)
- Contents: `Images/` (8,091 photos) and `captions.txt` (40,455 captions, five per image)
- Download (done inside the notebook, cell 5, with your own `kaggle.json`):

```
kaggle datasets download -d adityajn105/flickr8k --unzip -p /content/flickr8k
```

Split used in the notebook: 6,000 train / 1,000 validation / 1,091 test images, split by image with seed 42.
