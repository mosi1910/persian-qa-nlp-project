# Persian question answering with ParsBERT, LLaMA, and RAG

A Fundamentals of Speech and Language Processing project that evaluated approaches to Persian question answering using PQuAD and PersianQA.

[Read the project report](report.pdf). This repository contains the report and a summary of the experiments. The original Google Colab notebooks are unavailable, so the repository does not include a runnable implementation.

## Approaches evaluated

- **ParsBERT.** Fine-tuned an extractive question-answering model on PQuAD.
- **LLaMA 3 8B.** Compared zero-shot and few-shot prompting with a 4-bit quantized model and explored parameter-efficient fine-tuning.
- **Retrieval-augmented generation.** Chunked Persian documents, indexed multilingual embeddings in Qdrant, and passed retrieved text to LLaMA for answer generation. The project also considered BM25 retrieval.

## Selected results

| LLaMA prompting setup | F1 | Exact match |
| --- | ---: | ---: |
| Zero-shot | 0.079 | 0.000 |
| Few-shot | 0.802 | 0.000 |

Few-shot prompting increased the reported F1 in this comparison. Exact match was zero for both setups.

| RAG query | Cosine similarity | F1 | Exact match |
| --- | ---: | ---: | ---: |
| 1 | 0.4798 | 0.1067 | 0 |
| 2 | 0.4640 | 0.1235 | 0 |
| 3 | 0.4610 | 0.0930 | 0 |
| 4 | 0.4508 | 0.1263 | 0 |
| 5 | 0.4427 | 0.1667 | 0 |

The RAG table describes five sample queries. These examples do not establish an accuracy improvement over a baseline.
