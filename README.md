> **Applied AI portfolio project by Brent Oatis, MBA**
> Building retrieval-augmented generation with FAISS for grounded, searchable knowledge workflows.

# CST 618 – Week 7 RAG Assignment (Brent Oatis)

## Overview
This project implements a simple Retrieval-Augmented Generation (RAG) system using:
- **AG News** dataset (Hugging Face) as the knowledge base
- **TF-IDF** embeddings for vectorization
- **FAISS** for similarity search (top-k retrieval)
- **GPT-2** for response generation (no fine-tuning)
- Basic evaluation using:
  - Relevance (cosine similarity)
  - Completeness (keyword proportion)
  - Coherence (perplexity; lower is better)

## Files
- `Week7_RAG_Assignment.ipynb` – main notebook with full pipeline and outputs

## Dataset
AG News (Hugging Face): https://huggingface.co/datasets/ag_news

## Model
GPT-2 (Hugging Face): https://huggingface.co/gpt2
