Conversational PDF RAG Chatbot (LangChain)

## 🚀 Project Overview
This project implements a *Conversational Retrieval-Augmented Generation (RAG) Chatbot* that can:
- Load and process PDF documents
- Retrieve relevant information using embeddings
- Maintain conversation history
- Answer follow-up questions contextually

---

## 🧱 Tech Stack
- *LangChain* – Orchestration framework  
- *OpenAI / HuggingFace / Ollama* – Embeddings & LLM  
- *FAISS / ChromaDB* – Vector database  
- *Streamlit (Optional)* – UI interface  

---

# 📌 PART 1 – Document Processing

## ✅ Task 1: Load PDF Documents
- Used PyPDFLoader to load PDF files  
- Extracted:
  - Total number of pages  
  - Sample page content  

## ✅ Task 2: Text Splitting
- Used RecursiveCharacterTextSplitter
- Configured:
  - chunk_size = 500
  - chunk_overlap = 50
- Split documents into manageable chunks for embedding  

---

# 📌 PART 2 – Embeddings & Vector Store

## ✅ Task 3: Create Embeddings
- Generated embeddings using:
  - OpenAI / HuggingFace / Ollama models  
- Converted text chunks into numerical vectors  

## ✅ Task 4: Vector Store Setup
- Stored embeddings in:
  - FAISS (or ChromaDB)  
- Created a *retriever* to fetch relevant chunks based on queries  

---

# 📌 PART 3 – Prompt Engineering

## ✅ Task 5: RAG Prompt Template
- Built ChatPromptTemplate with:
  - System message (strict instructions)
  - MessagesPlaceholder for chat history  
  - Human message for user query  

*Key Instructions:*
- Answer only from PDF context  
- Do NOT hallucinate  
- Respond with *"I don't know"* if answer is missing  

---

# 📌 PART 4 – Conversational RAG Chain

## ✅ Task 6: Build RAG Pipeline
Pipeline flow:
