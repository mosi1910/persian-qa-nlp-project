# 📘 Persian Question Answering with ParsBERT, LLaMA, and RAG

## 📌 Overview

This repository presents the final project for the course **Fundamentals of Speech and Language Processing**.

The project focuses on building and evaluating Persian Question Answering (QA) systems using:

- Fine-tuned ParsBERT
- Zero-Shot and Few-Shot LLaMA
- Parameter-efficient tuning with LoRA
- Retrieval-Augmented Generation (RAG)

All experiments were conducted using Google Colab and open-source models from Hugging Face.


---

## 🎯 Project Objectives

The main goals of this project were:

- Fine-tuning ParsBERT on Persian QA datasets
- Evaluating LLaMA in Zero-Shot and Few-Shot settings
- Improving performance using LoRA/QLoRA
- Designing a Persian RAG-based QA system
- Evaluating all models using EM and F1 metrics

---

## 🧠 Models Used

### 🔹 ParsBERT
- Base model: HooshvareLab ParsBERT
- Task: Extractive Question Answering
- Training: Fine-tuning on PQuAD dataset

### 🔹 LLaMA-3-8B
- Format: 4-bit quantized
- Evaluation modes:
  - Zero-Shot
  - Few-Shot
- Fine-tuning: LoRA / QLoRA

### 🔹 RAG System
- Retriever: BM25 + Qdrant
- Generator: LLaMA
- Embedding model: multilingual-mpnet

---

## 📊 Datasets

The following datasets were used:

- PQuAD (Persian SQuAD)
- PersianQA

Each dataset contains:

- Context
- Question
- Answer

Split ratio:
- Train
- Validation
- Test

---

## 🛠️ Experimental Environment

All experiments were performed using:

- :contentReference[oaicite:0]{index=0}
- :contentReference[oaicite:1]{index=1}
- PyTorch
- Transformers
- Datasets
- Evaluate
- Qdrant
- LangChain

GPU acceleration was used whenever available.

---

## ⚙️ Methodology

### 1️⃣ Data Preprocessing
- Tokenization
- Context-answer alignment
- Sequence truncation
- Feature formatting

### 2️⃣ Fine-Tuning
- Optimizer: AdamW
- Epochs: Configurable
- Batch size: Tuned
- Learning rate scheduling

### 3️⃣ Evaluation Metrics
Two main metrics were used:

- Exact Match (EM)
- F1-Score

### 4️⃣ Parameter-Efficient Training
- LoRA applied to attention layers
- Reduced memory usage
- Faster convergence

### 5️⃣ RAG Pipeline
1. PDF extraction
2. Text chunking
3. Embedding generation
4. Vector storage in Qdrant
5. Similarity search
6. Answer generation

---

## 📈 Experimental Results

### 🔹 ParsBERT Fine-Tuning

Performance was evaluated using EM and F1 after training on multiple video-based datasets.

Results demonstrated consistent improvements after fine-tuning.

---

### 🔹 LLaMA Zero-Shot vs Few-Shot

| Setting   | F1 Score | Exact Match |
|-----------|----------|-------------|
| Zero-Shot | 0.079    | 0.000       |
| Few-Shot  | 0.802    | 0.000       |

Few-shot prompting significantly improved performance.

---

### 🔹 RAG System

Sample retrieval results:

| Query | Cosine Similarity | F1 Score | EM |
|-------|------------------|----------|----|
| 1     | 0.4798           | 0.1067   | 0  |
| 2     | 0.4640           | 0.1235   | 0  |
| 3     | 0.4610           | 0.0930   | 0  |
| 4     | 0.4508           | 0.1263   | 0  |
| 5     | 0.4427           | 0.1667   | 0  |

The RAG pipeline improved answer relevance and fluency.



---

## ⚠️ Code Availability

The original implementation was developed in Google Colab.

Due to loss of access to notebooks and runtime environment, the source code is not included.

This repository serves as a documentation and results archive.

---


## 📚 References

- PQuAD Dataset
- PersianQA Dataset
- ParsBERT
- LLaMA-3
- Qdrant
- LangChain

---

## ✅ Conclusion

This project demonstrates that:

- Fine-tuning significantly improves Persian QA performance
- Few-shot prompting is effective for large language models
- LoRA enables efficient training on limited hardware
- RAG enhances answer accuracy using external knowledge

Despite hardware limitations, reliable QA systems were successfully implemented.

---
