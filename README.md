# 🎓 AI Study Companion

An interactive, browser-based AI Study Companion built with Python, Streamlit, and the official Google GenAI SDK. This web application functions like a personalized ChatGPT, equipped with conversational memory and a custom academic persona designed to break down complex concepts and quiz the user.

## 🚀 Features
* **ChatGPT-like Web UI:** A clean, intuitive chat interface built entirely in Python via Streamlit.
* **Persistent Conversational Memory:** Uses Streamlit session state to retain chat context smoothly across model turns.
* **Academic Coach Persona:** System instructions force the AI to explain topics simply, use scannability, and ask checking questions.

## 🛠️ Tech Stack
* **Language:** Python 3.11+
* **Frontend/UI:** Streamlit
* **LLM Engine:** Google Gemini 2.5 Flash (`gemini-2.5-flash`)
* **Environment Management:** `python-dotenv`

## 📦 Installation & Setup

Follow these steps to run this project locally on your machine:

### 1. Clone the Repository
```bash
git clone [https://github.com/YOUR_GITHUB_USERNAME/ai-study-companion.git](https://github.com/YOUR_GITHUB_USERNAME/ai-study-companion.git)
cd ai-study-companion
