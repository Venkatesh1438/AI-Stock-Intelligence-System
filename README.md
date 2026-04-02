# 🚀 AI Stock Intelligence System (n8n)

An AI-powered stock analysis workflow that processes real-time financial news,
identifies sector trends using LLMs, filters relevant stocks from structured data,
and generates automated investment recommendations using live financial metrics.

---

## 🧠 Features

- 📡 Real-time news ingestion (RSS)
- 🤖 AI-based sector & sentiment analysis
- 📊 Stock filtering using Google Sheets
- 🌐 Live financial data (FMP API)
- 📈 Rule-based scoring engine
- 💬 Telegram alerts

---

## 🏗️ Architecture

![Workflow](screenshots/workflow.png)

---

## ⚙️ Tech Stack

- n8n (Workflow Automation)
- Google Gemini (LLM)
- Google Sheets (Database)
- Financial Modeling Prep API
- Telegram Bot API

---

## 🚀 How it works

1. Fetch financial news from RSS
2. Analyze news using AI (sector + sentiment)
3. Match sector with stocks in Google Sheets
4. Fetch live financial metrics via API
5. Score stocks using financial logic
6. Generate recommendation using AI
7. Send alerts via Telegram

---

## 📂 Files

- `workflow.json` → n8n workflow export
- `screenshots/` → workflow images

---

## 🔥 Future Improvements

- Portfolio tracking
- Risk analysis
- Backtesting system

---

## 👨‍💻 Author

Your Name
