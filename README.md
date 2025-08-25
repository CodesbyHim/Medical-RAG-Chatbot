# 🩺 MediBot – Medical RAG Chatbot

MediBot is an AI-powered **Medical Chatbot** built using **Retrieval-Augmented Generation (RAG)**.  
It can answer medical-related queries by retrieving information from trusted medical documents and combining it with powerful Large Language Models (LLMs).  

⚠️ **Disclaimer**: This project is for **educational and research purposes only**. It is **not a substitute for professional medical advice, diagnosis, or treatment**.

---

## 🚀 Features
- 📚 **Retrieval-Augmented Generation (RAG):** Uses FAISS vector database for storing and retrieving embeddings from medical PDFs.  
- 🤖 **LLM-Powered Responses:** Supports HuggingFace LLMs and **Groq-hosted LLaMA models** for fast inference.  
- 💬 **Interactive UI:** Streamlit-based chat interface for seamless conversations.  
- 📂 **Custom Knowledge Base:** Easily extend with additional medical PDFs/documents.  
- ⚡ **Modular Design:** Separate scripts for memory creation, LLM connection, and chatbot UI.  

---

## 🛠️ Tech Stack
- **Python 3.9+**
- **LangChain** – AI framework for chaining LLM + retrieval
- **HuggingFace** – embeddings & LLMs
- **Groq API** – fast free LLM inference
- **FAISS** – vector database for similarity search
- **Streamlit** – chatbot UI
- **dotenv** – secure environment variable management

---

## 📂 Project Structure
```
medical-rag-chatbot/
│── data/ # Medical PDFs (knowledge base)
│ └── The_GALE_ENCYCLOPEDIA_of_MEDICINE_SECOND.pdf
│── vectorstore/db_faiss/ # FAISS vector DB (embeddings)
│── medibot.py # Streamlit chatbot app
│── create_memory_for_llm.py # Create embeddings & FAISS DB
│── connect_memory_with_llm.py # Connect FAISS + LLM (CLI)
│── requirements.txt # Python dependencies
│── Pipfile / Pipfile.lock # Pipenv environment files
│── .gitignore # Ignore sensitive files/venv
│── .env.example # Example env file
│── README.md # Project documentation
```


---

## ⚙️ Installation

### 1️⃣ Clone Repository
```bash
git clone https://github.com/CodesbyHim/Medical-RAG-Chatbot.git
cd Medical-RAG-Chatbot
```
### 2️⃣ Setup Environment
Using **pip**:
```bash
pip install -r requirements.txt
```
Or with Pipenv:
```bash
pipenv install
```
### 3️⃣ Configure Environment Variables
Create a .env file in the project root:
```
GROQ_API_KEY=your_groq_api_key_here
HF_TOKEN=your_huggingface_api_key_here

```
## ▶️ Usage
To start the chatbot, simply run:
```bash
streamlit run medibot.py

```
## ❤️ Acknowledgments

[LangChain]🔗(https://www.langchain.com/)

[HuggingFace]🔗(https://huggingface.co/)

[Groq]🔗(https://groq.com/)

[FAISS]🔗(https://github.com/facebookresearch/faiss)

[Streamlit]🔗(https://streamlit.io/)
