# Pehchan Guard — Offline PII Redactor for Pakistani Text

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qwen3](https://img.shields.io/badge/Base%20Model-Qwen3--1.7B-blue?style=flat-square)
![LoRA](https://img.shields.io/badge/Fine--tune-LoRA-orange?style=flat-square)
![License](https://img.shields.io/badge/License-Apache--2.0-green?style=flat-square)

Pehchan Guard removes personal details from Pakistani text — **Urdu script, Roman Urdu, and English** — and runs **100% offline** on a normal laptop. Paste text in; get the same text back with every personal detail replaced by a label, plus a list of what was found.

Built for the **Qwen Local Hackathon 2026**.

## What It Redacts

7 types of personal information: **names, CNIC numbers, phone numbers, email addresses, home addresses, bank account numbers / IBANs, and vehicle registration numbers**.

## Why Offline?

People paste text full of names, CNIC numbers and phone numbers into online tools every day — but a cloud redactor sees the private data first, which defeats the purpose. A regex script is not enough either: on the held-out test set it finds **zero** names and **zero** addresses, exactly the riskiest items in Urdu and Roman Urdu text. Pehchan Guard is a LoRA fine-tune of **Qwen3-1.7B** (GGUF Q4_K_M) that runs locally, so private text never leaves the device.

## Results

Held-out test set (n=400, 1,267 personal items), scored with a strict automatic scorer:

| Model | Overall F1 | Exact match | Leaked items |
|---|---|---|---|
| Regex only | 0.615 | 8.7% | 686 |
| Qwen3-1.7B base (zero-shot) | 0.008 | 1.3% | 486 |
| **Pehchan Guard** | **0.970** | **89.2%** | **5** |

On a separate 60-example hand-written hard set (typos, strange spacing, titles, names that are also common words), Pehchan Guard scores **F1 0.883** with **zero leaked items**. Full failure analysis is published in [`results/failures.md`](results/failures.md).

## Tech Stack

- **Base model:** Qwen/Qwen3-1.7B, LoRA fine-tuned, exported to GGUF Q4_K_M for Ollama
- **Language:** Python — dataset generation, training, scoring and demos
- **Data:** synthetic Pakistani PII dataset (Urdu, Roman Urdu, English) in `data/`

## Project Structure

```
pehchan-guard/
├── generate_dataset.py   # Synthetic dataset generator
├── colab_train.py        # LoRA training script
├── pehchan_demo.py       # CLI demo
├── pehchan_web.py        # Web demo
├── score.py              # Strict evaluation scorer
├── Modelfile             # Ollama model definition
├── data/                 # Train / validation / test sets
├── results/              # Scores and failure analysis
└── release/              # Model card
```

## Getting Started

Requires [Ollama](https://ollama.com) running locally with the fine-tuned model created from the included `Modelfile` (GGUF weights are not committed to this repo — see `release/model_card.md`). Python 3.8+, no extra packages.

```bash
ollama create pehchan-guard -f Modelfile   # once the GGUF file is in place
python pehchan_demo.py                     # interactive CLI: paste text, press Enter
python pehchan_demo.py "text here"         # one-shot redaction
python pehchan_web.py                      # local web UI at http://127.0.0.1:8765
```

## Author

**Daim Ali** — Full Stack Developer

[Portfolio](https://daim-portfolio-wine.vercel.app) · [LinkedIn](https://www.linkedin.com/in/daimx1214) · [Fiverr](https://www.fiverr.com/daimx1214) · [Email](mailto:daimx1214@gmail.com)
