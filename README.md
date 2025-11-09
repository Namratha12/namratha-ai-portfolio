# 💬 Namratha Chandrashekar – AI Chat Agent

This repository hosts an intelligent web-based chatbot that represents **Namratha Chandrashekar**, a Lead AI Engineer specializing in Agentic AI, LLMs, RAG, and Prompt Engineering.  
The app uses **OpenAI GPT-4o**, **Gradio**, and function calling to simulate natural, professional conversations — as if users were chatting directly with Namratha.

---

## 🚀 Features

- ✅ Powered by **OpenAI GPT-4o** for realistic and context-aware conversation  
- ✅ Reads Namratha’s background from local files (`summary.txt` and `linkedin.pdf`)  
- ✅ Uses **function calling** to:
  - Record user details (via Pushover)
  - Log unknown or unanswered questions  
- ✅ Web interface built with **Gradio**  
- ✅ Modular, extensible design — easy to adapt for any personal AI agent

---

## 🧱 Project Structure

├── app.py # Main application script
├── requirements.txt # Python dependencies
├── .env.example # Environment variable template
├── me/
│ ├── linkedin.pdf # Text or OCR-processed LinkedIn profile
│ └── summary.txt # Short biography and professional summary
└── README.md # Project documentation