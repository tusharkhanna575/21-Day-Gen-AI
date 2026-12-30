# A small GPT, every part written by hand

A byte-pair tokenizer, attention, training loop and KV cache built from scratch, then trained on classic novels on a CPU.

![Training and held-out loss, against a trigram model](assets/result.png)

## Results

- Perplexity of 43 on unseen text, against 77 for a trigram model
- 2.2 million parameters, trained in 25 minutes on a CPU
- No sign of copying: the longest runs shared with the training books match those of real unseen text
- The cache speeds up generation from 12 to 234 tokens per second

## What is inside

- BPE tokenizer with a lossless round trip
- Rotary positions and a causality test
- KV cache checked against the full model. That check caught a real bug
- Memorisation test

## Run it

```bash
git clone https://github.com/tusharkhanna575/Build-Your-Own-GPT-Creating-a-Custom-Text-Generation-Engine.git
cd Build-Your-Own-GPT-Creating-a-Custom-Text-Generation-Engine
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

Public-domain novels by Austen, Carroll and Chesterton, via NLTK.

## Limits

It learned form, not meaning. The text is grammatical for a few words, then wanders.

---

Day 14 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
