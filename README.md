# SLM-Guided Chain-of-Thought: Enhancing Reasoning in Small LMs

This repository contains my **project work** on **SLM-Guided Chain-of-Thought (CoT)** — using small language models (e.g., **Qwen**) to generate rationales and improving reasoning by **fine-tuning FLAN-T5-small** with rationale-augmented data.

## 📄 Project PDF
- 👉 [Download Project Report](./COT_new_project.pdf)

## 🔍 Overview
- **Goal**: Enhance reasoning in Small Language Models (SLMs) using Chain-of-Thought rationales.
- **Approach**: Generate rationales with **Qwen**, filter them for **faithfulness** and **answer accuracy**, and fine-tune **FLAN-T5-small** on the curated data.
- **Why SLMs?** Efficient, cost-effective, and deployable on resource-constrained devices.

## 🧭 Methodology (High-Level)
1. **Rationale Generation (Qwen)** — produce step-by-step reasoning for (question, context) pairs.  
2. **Rationale Filtering** — keep only faithful and answer-correct rationales.  
3. **Fine-Tuning (FLAN-T5-small)** — train on (question, context, rationale) triplets.  
4. **Evaluation** — metrics like **Exact Match (EM)**, **F1**, and **Answer Inclusion**.

## 🛠️ Tech Stack
- Python · Hugging Face Transformers · PyTorch · Google Colab  
- Datasets: BoolQ (and related QA datasets)

## 📂 Repository Contents
```
SLM-Guided-Chain-of-Thought/
├─ COT_new_project.pdf   # Full project report
└─ README.md             # Project summary
```

## 📫 Contact
- Email: sardarsubhadip101@gmail.com  


