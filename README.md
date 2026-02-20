# 🎯 AI-Enhanced Hiring Decisions (Satya)

An AI-powered hiring analytics platform that leverages NLP and machine learning to analyze resumes and letters of recommendation, providing intelligent candidate ranking and insights.

> Built for the **EightFold AI Hackathon**

## ✨ Features

- **Hybrid Semantic Search** — Combines BM25 keyword matching with sentence-transformer embeddings (cosine similarity) for accurate candidate retrieval
- **Automated LOR Analysis** — Structures and evaluates 3000+ letters of recommendation using Groq LLM API
- **Influence Scoring** — Computes recommendation influence factors and detects circular recommendation patterns via graph algorithms
- **Interactive Dashboard** — 4-tab React interface: Overview, Candidate Comparison, Influential Overview, Advanced Search

## 🏗️ Architecture

```
├── frontend/          # React + TailwindCSS dashboard
│   ├── src/
│   │   ├── Parts/     # Page components (Overview, Comparison, Search, etc.)
│   │   └── components/# Reusable UI components (Card, Tabs, Gauge, etc.)
│   └── public/
├── backend/           # Flask API server
│   ├── embedding.py   # Hybrid search API (BM25 + cosine similarity)
│   └── embeddings.jsonl # Pre-computed sentence embeddings
├── scripts/           # Data processing pipelines
│   ├── extract_resume_data.ipynb
│   ├── extract_recommendation.ipynb
│   ├── CodeForStructuredLORs.ipynb
│   ├── CodeForInfluenceFactor.ipynb
│   ├── CodeForMergingLORs.py
│   └── CodeForCycles.py
└── data/              # Processed JSON datasets
    ├── resumes/       # 1000 structured resume JSONs
    ├── structured_lor/# 3000+ structured LOR JSONs
    ├── merged_lor/    # Merged LORs per candidate
    └── influence/     # Influence factor scores
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16+) and **npm**
- **Python** (3.8+) with pip

### Backend Setup

```bash
cd backend
pip install flask flask-cors sentence-transformers rank-bm25 scikit-learn nltk numpy tqdm
python embedding.py
```

The Flask API will start at `http://localhost:5000`.

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

The React app will open at `http://localhost:3000`.

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TailwindCSS, Chart.js, React Router, Radix UI |
| Backend | Flask, Flask-CORS |
| NLP/ML | Sentence-Transformers (paraphrase-MiniLM-L12-v2), BM25 (rank-bm25), scikit-learn |
| LLM | Groq API (LLaMA) for LOR structuring & influence scoring |
| Data | JSON, JSONL, CSV |

## 📊 How It Works

1. **Resume Parsing** — Resumes are extracted and structured into JSON using LLM
2. **Embedding Generation** — Work descriptions are encoded using `paraphrase-MiniLM-L12-v2` sentence transformer
3. **Hybrid Search** — User queries are matched using weighted BM25 (40%) + cosine similarity (60%)
4. **LOR Analysis** — Letters of recommendation are structured, merged per candidate, and scored for influence
5. **Cycle Detection** — Graph-based DFS detects circular recommendation patterns

## 📄 License

This project was created for the EightFold AI Hackathon.
