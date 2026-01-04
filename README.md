PDF RAG Search using FAISS, LangChain & Groq:

This project implements a Retrieval-Augmented Generation (RAG) system that allows users to search and ask questions from a PDF document.
It uses FAISS for vector storage, Sentence Transformers for embeddings, LangChain for orchestration, and Groq LLMs for fast inference.
The application is executed via app.py.

Tech Stack:

LangChain
FAISS (Vector Store)
Sentence Transformers
Groq (LLM Inference)
PyPDF
Python

RAG Workflow
Load PDF and extract text
Split text into semantic chunks
Generate embeddings using Sentence Transformers
Store embeddings in FAISS
Retrieve top-k relevant chunks for a query
Generate answer using Groq LLM (RAG)

Commands:
uv init
uv venv
source .venv/bin/activate
uv add -r requrements.txt
python app.py
