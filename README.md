# Real Estate Multimodal Chatbot 🏠

A production-ready multimodal AI chatbot for real estate agencies.
Handles both text and image inputs — clients can upload property
photos and get instant AI-powered analysis and answers.

## 📋 Project Overview
Built for a real estate agency client.
Clients can ask about properties, pricing, and upload
property images for instant AI analysis using Gemini Vision.

## ✨ Features
- Multimodal input (text + property images)
- Gemini Vision API for image understanding
- Property & pricing Q&A
- Conversation history & memory
- Clean Streamlit UI
- Deployed on Streamlit Cloud

## 🛠️ Tech Stack
- Python + Streamlit
- Google Gemini Vision API
- LangChain (conversation management)
- PIL (image processing)
- Python-dotenv

## 📦 Installation
pip install -r requirements.txt

## ⚙️ Setup
1. Add your API key to .env:
   GOOGLE_API_KEY=your_key_here
2. Run: streamlit run app.py

## 📁 Project Structure
├── app.py              # Main Streamlit app
├── chatbot.py          # Gemini Vision logic
├── memory.py           # Conversation history
├── requirements.txt
└── README.md

## 💬 Usage
1. Type your question about any property
2. Upload a property photo for visual analysis
3. Get instant AI-powered response

## 📊 Results
- Handles text + image inputs simultaneously
- Real-time property analysis
- Deployed & live for client ✅

## Author

developed by

* elsayed elmandoh - nlp/llm engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
