# 🏥 MEDI CONNECT
### A Multilingual & Code-Mixed NLP Framework for Understanding Healthcare Queries

![MEDI CONNECT](https://img.shields.io/badge/MEDI-CONNECT-EE2626?style=for-the-badge&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=node.js)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-06B6D4?style=flat&logo=tailwindcss)
![Python](https://img.shields.io/badge/Python-NLP-3776AB?style=flat&logo=python)

---

## 📌 About

**MEDI CONNECT** is a multilingual AI-powered healthcare assistant that understands **Telugu, Hindi, English**, and **Code-Mixed** queries (Tenglish / Hinglish). It uses state-of-the-art NLP models to extract medical entities, classify intents, and generate grounded clinical responses.

> ⚠️ **Disclaimer:** This is a research and educational project. It does not provide medical advice. Always consult a qualified healthcare professional.

---

## ✨ Features

- 🗣️ **Multilingual Support** — Telugu, Hindi, English, and Code-Mixed
- 🧠 **Medical NER** — Extracts symptoms, diseases, medicines using XLM-RoBERTa & MuRIL
- 🎯 **Intent Classification** — 8 healthcare intent classes
- 🔍 **RAG System** — FAISS vector search over 6,500+ clinical records
- 🎙️ **Voice Input/Output** — Whisper STT + AI4Bharat Indic-TTS
- 📊 **Research Dashboard** — SOTA benchmarks, ablation study, NER evaluation
- 🌐 **Beautiful UI** — React + TailwindCSS with MEDI CONNECT red/blue branding

---

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/) (local or Atlas)
- [Python](https://python.org/) 3.9+ (for NLP engine)

### 1. Clone the Repository
```bash
git clone https://github.com/kaarteek/Medi-Connect.git
cd Medi-Connect
```

### 2. Setup Backend
```bash
cd backend
cp .env.example .env        # Fill in your MongoDB URI and JWT secret
npm install
node src/server.js
```

### 3. Setup Frontend
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

### 4. Open in Browser
```
http://localhost:3000
```

---

## ☁️ Deploy to Render (render.com)

This repository includes a `render.yaml` Blueprint file for automatic, one-click multi-service deployment on **[Render.com](https://render.com/)**.

### Deploy Steps:
1. Log in to your [Render Dashboard](https://dashboard.render.com/).
2. Click **New +** → Select **Blueprint**.
3. Connect your GitHub repository: `https://github.com/kaarteek/Medi-Connect`.
4. Render will automatically detect `render.yaml` and configure all 3 services:
   - 🌐 **`medi-connect-frontend`** (Static Site - React 18 / Vite / Tailwind)
   - ⚙️ **`medi-connect-backend`** (Node.js Express API - Port 10000)
   - 🧠 **`medi-connect-nlp-engine`** (Python FastAPI Service - Port 10000)
5. (Optional) In the backend service environment variables, add your MongoDB Atlas connection string (`MONGODB_URI`).
6. Click **Apply** — Render builds and deploys everything automatically with free SSL! 🚀

---

## 🖥️ Run in VS Code

1. Double-click **`MediConnect.code-workspace`** to open in VS Code
2. Press **`Ctrl + Shift + B`**
3. Select **"✅ Run Full App (Backend + Frontend)"**

Both servers start automatically in separate terminals! 🎉

---

## 📁 Project Structure

```
medi-connect/
├── backend/              → Express.js REST API (port 5000)
│   ├── src/
│   │   └── server.js     → Entry point
│   └── .env.example      → Environment variables template
├── frontend/             → React + Vite UI (port 3000)
│   ├── src/
│   │   ├── pages/        → HomePage, ChatPage, AboutPage, DashboardPage
│   │   ├── components/   → Navbar, Footer, Chat, Layout
│   │   └── styles/       → Global CSS
│   └── .env.example
├── nlp-engine/           → Python NLP pipeline (FastAPI, port 8000)
├── datasets/             → Multilingual medical datasets
├── .vscode/              → VS Code tasks & launch config
│   ├── tasks.json        → Run tasks (Ctrl+Shift+B)
│   └── launch.json       → Debug config
├── MediConnect.code-workspace
└── README.md
```

---

## 🧠 NLP Architecture

```
Patient Query (Text / Voice)
        ↓
Language Detection (FastText + Unicode Profiler)
        ↓
Text Normalization (Indic NLP Library)
        ↓
Medical NER (XLM-RoBERTa + Fine-Tuned MuRIL)
        ↓
Intent Classification (MuRIL — 8 Classes)
        ↓
Semantic Search + RAG (multilingual-e5-base + FAISS)
        ↓
LLM Response (Qwen2.5-Instruct / Grounded Templates)
        ↓
Multilingual Output (Telugu / Hindi / English)
```

---

## 🎨 Brand Colors

| Color | Hex |
|-------|-----|
| **MEDI Red** | `#EE2626` |
| **CONNECT Blue** | `#1982BB` |

---

## 📊 Model Benchmarks

| Model | Telugu F1 | Hindi F1 | Code-Mixed F1 | Macro F1 |
|-------|-----------|----------|---------------|----------|
| **MuRIL (Ours)** | **93.8%** | **94.2%** | **92.5%** | **93.5%** |
| XLM-RoBERTa (Ours) | 91.4% | 92.6% | 89.2% | 91.1% |
| IndicBERT v2 | 89.5% | 90.8% | 86.4% | 88.9% |
| mBERT | 84.1% | 86.3% | 79.2% | 83.2% |

---

## 👨‍💻 Author

**Karteek** — Built for research and educational purposes.

---

## 📄 License

MIT License — Free to use for research and education.
