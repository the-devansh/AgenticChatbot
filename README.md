# 🔁 Stateful Agentic AI Chatbot using LangGraph & LangChain

This project is a **Proof of Concept (POC)** showcasing how to build a **stateful, agent-based AI chatbot** using modern Generative AI frameworks like **LangGraph, LangChain, and Groq LLMs**, with an interactive UI powered by **Streamlit**.

## 🚀 Key Features
- ✅ Stateful conversation flow using **LangGraph**
- ✅ Multi-LLM support with dynamic model selection
- ✅ Agent-based orchestration & routing
- ✅ Real-time response generation with **Groq**
- ✅ Secure API key handling
- ✅ Modular & extensible chatbot architecture
- ✅ Clean and responsive UI using **Streamlit**

## 🛠 Tech Stack
- LangChain  
- LangGraph  
- langchain-community  
- langchain-core  
- langchain-groq  
- Streamlit  

## 📦 Installation

```bash
uv pip install -r requirements.txt
streamlit run app.py


## 🧠 Architecture Overview
User → Streamlit UI → LangGraph (State Manager)  
→ LangChain Agent → Groq LLM → Response → UI

The system maintains conversation state using LangGraph and dynamically routes prompts through a LangChain-powered agent connected to Groq-hosted LLMs.
