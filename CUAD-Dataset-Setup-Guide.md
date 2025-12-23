# CUAD Dataset Setup Guide

This document explains how to download, structure, and prepare the CUAD dataset
required to run the RAG Document Analyzer.

---

## About CUAD

CUAD (Contract Understanding Atticus Dataset) is an open-source legal NLP dataset
containing annotated commercial contracts.

Official source:
https://github.com/TheAtticusProject/cuad

---

## Step 1: Download the Dataset

### Option A (Recommended)
1. Open the CUAD repository:
   https://github.com/TheAtticusProject/cuad

2. Click **Code → Download ZIP**

3. Extract the ZIP file

Locate the file:
CUADv1.json

This is the main dataset used by the project.

---

### Option B (Command Line)

```bash
git clone https://github.com/TheAtticusProject/cuad.git
cd cuad/data
```

## Step 2: Place Dataset in Project Directory
Create the following structure in this project:

```bash
rag-document-analyzer/
└── data/
    └── raw_docs/
        └── CUADv1.json
```

Important Notes

- File name must be exactly CUADv1.json

- The data/ folder is ignored by Git intentionally

- Dataset should NOT be committed to version control

## Step 3: Run Ingestion Pipeline
After placing the dataset, run:

```bash
python main.py
```

This performs:

- CUAD JSON parsing

- Contract chunking

- Embedding generation (SentenceTransformers)

- Vector indexing (FAISS)

- Embedding persistence

## Step 4: Run the API
```bash
uvicorn src.api.app:app --reload

Open:

```bash
http://127.0.0.1:8000/docs
```

You can now ask contract-related questions using the API.
