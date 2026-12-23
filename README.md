# 🧠 LLM Hallucination Checker

![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-yellow?logo=huggingface&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-lightgrey)
![Streamlit](https://img.shields.io/badge/Streamlit-red?logo=streamlit&logoColor=white)
[![Live](https://img.shields.io/badge/Live-Streamlit-red?logo=streamlit&logoColor=white)](https://llm-hallucination-checker-bynishi.streamlit.app/)

An end-to-end pipeline to detect hallucinations in LLM-generated answers by decomposing responses into atomic factual claims, retrieving Wikipedia evidence via semantic search, and verifying each claim using a transformer-based NLI model.

👉 **[Try the Live App](https://llm-hallucination-checker-bynishi.streamlit.app/)**

---

## 📌 Overview

Large Language Models frequently generate confident-sounding but factually incorrect statements — a phenomenon known as **hallucination**. This is a critical failure mode in production AI systems, especially in healthcare, legal, and educational contexts.

This project implements a **post-processing safety layer** that evaluates any LLM output for factual grounding before it reaches end users.

---

## ✨ Features

- **Claim-level decomposition** — verifies each sentence independently, not the response as a whole
- **Semantic retrieval** — FAISS vector search finds the most relevant Wikipedia evidence per claim
- **NLI-based verification** — `facebook/bart-large-mnli` classifies each claim as Entailment, Neutral, or Contradiction
- **Interpretable scoring** — weighted hallucination score (0–1) with confidence per claim
- **Pronoun normalization** — resolves "He/She/They" references before verification for accuracy
- **Multi-fallback Wikipedia fetch** — handles disambiguation, fuzzy matching, and partial titles
- **Model-agnostic** — works on output from any LLM (GPT, Gemini, Claude, Llama, etc.)
- **Deployed Streamlit app** — real-time claim-by-claim breakdown with colour-coded verdicts

---

## 🧠 How It Works

```
LLM Output + Topic
        │
        ▼
┌─────────────────────┐
│   Claim Splitter    │  NLTK sentence tokenization + pronoun normalization
└────────┬────────────┘
         │  atomic claims
         ▼
┌─────────────────────┐
│  Wikipedia Fetcher  │  Multi-fallback retrieval (exact → fuzzy → summary)
└────────┬────────────┘
         │  evidence text
         ▼
┌─────────────────────┐
│   FAISS Retriever   │  all-MiniLM-L6-v2 embeddings → top-k chunk retrieval
└────────┬────────────┘
         │  relevant chunks
         ▼
┌─────────────────────┐
│    NLI Verifier     │  facebook/bart-large-mnli → ENTAILMENT/NEUTRAL/CONTRADICTION
└────────┬────────────┘
         │  (label, confidence) per claim
         ▼
┌─────────────────────┐
│   Hallucination     │  weighted scoring → 0.0 (grounded) to 1.0 (hallucinated)
│      Scorer         │
└────────┬────────────┘
         │
         ▼
   Verdict + Score + Claim-level breakdown
   ✅ Grounded  ⚠️ Partially Grounded  🚨 Hallucinated
```

---

## 💡 Example

**Input:**
```
Topic: Alan Turing
Answer: Alan Turing was a British mathematician. He invented the iPhone in 1950.
        He worked at Bletchley Park during World War II.
```

**Output:**
| Claim | Verdict | Confidence |
|-------|---------|------------|
| Alan Turing was a British mathematician | ✅ Entailment | 94% |
| He invented the iPhone in 1950 | 🚨 Contradiction | 89% |
| He worked at Bletchley Park during World War II | ✅ Entailment | 91% |

**Hallucination Score: 0.31 → ⚠️ Partially Grounded**

---

## 📁 Project Structure

```
llm-hallucination-checker/
├── hallucination_checker/   
│   ├── __init__.py          
│   ├── claim_splitter.py    
│   ├── nli_verifier.py      
│   ├── retriever.py         
│   └── scorer.py            
├── .gitignore               
├── app.py                   
├── LLM_Hallucination.ipynb  
├── README.md                
└── requirements.txt         
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/nishi-0212/llm-hallucination-checker.git
cd llm-hallucination-checker
pip install -r requirements.txt
streamlit run app.py
```

> First run downloads `facebook/bart-large-mnli` (~1.6GB) and `all-MiniLM-L6-v2` (~90MB) automatically.

---

## 🔧 Tech Stack

### 🧩 Languages
![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)

### 🧠 AI & LLMs
![HuggingFace](https://img.shields.io/badge/HuggingFace-yellow?logo=huggingface&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-red?logo=pytorch&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-lightgrey)
![NLTK](https://img.shields.io/badge/NLTK-green)

### 📊 Data & Storage
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Wikipedia API](https://img.shields.io/badge/Wikipedia%20API-black?logo=wikipedia&logoColor=white)

### 🧰 Tools & Deployment
![Streamlit](https://img.shields.io/badge/Streamlit-red?logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-orange?logo=jupyter&logoColor=white)

| Component | Tool |
|-----------|------|
| Claim splitting | NLTK sentence tokenizer |
| Embeddings | `all-MiniLM-L6-v2` (Sentence Transformers) |
| Vector search | FAISS (Facebook AI Similarity Search) |
| NLI model | `facebook/bart-large-mnli` |
| Evidence source | Wikipedia API |
| App framework | Streamlit |
