# Search your photos by describing them

Type "a cosy room" and get matching photos, with no tags or captions. Then see where CLIP fails.

![Object size explains only part of the difficulty](assets/result.png)

## Results

- The first result is correct for 72% of 64 object types
- Mean average precision of 0.61, against 0.08 for a random order
- Half of the top 10 for "a street with **no** cars" contain one
- Left and right: 45% correct, no better than a coin toss

## What is inside

- Search by text, by photo, and by photo plus words
- Scored against COCO labels the search never sees
- Tests for negation and position

## Run it

```bash
git clone https://github.com/tusharkhanna575/Build-Your-Own-Intelligent-Image-Search-Engine.git
cd Build-Your-Own-Intelligent-Image-Search-Engine
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`. The model is about 600 MB.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `photo_index.npz` | Saved photo index |

## Data

COCO128 photos. Model: OpenCLIP ViT-B/32 (LAION-400M).

## Limits

128 photos is a tiny library, and COCO labels miss some objects.

---

Day 17 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
