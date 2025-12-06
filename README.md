# TalentMatch AI

TalentMatch AI is a lightweight NLP-powered application that extracts skills from a resume (PDF or text) and matches the candidate to the most relevant jobs using semantic embeddings.

This project is designed to be portfolio-friendly:
- modern NLP (Sentence Transformers)
- real-world use case
- clean Streamlit UI
- simple, complete, and easy to extend

---

## 🚀 Features
- Upload a **resume PDF** or paste text
- Extract key skills using a simple vocabulary
- Encode resume and job descriptions using **Sentence-BERT (MiniLM)**
- Compute similarity scores between resume and jobs
- Return:
  - Top matched jobs  
  - Required skills  
  - Missing skills  
  - Similarity score  

---

## 🧠 Tech Stack
- Python 3.9+
- Streamlit (UI)
- SentenceTransformers (`all-MiniLM-L6-v2`)
- pdfplumber (PDF parsing)
- scikit-learn, pandas, numpy

---

## 📦 Installation
1. Clone repository:
   ```bash
   git clone https://github.com/Talel-Ben-Belgacem/TalentMatch_AI.git
   cd TalentMatch_AI
