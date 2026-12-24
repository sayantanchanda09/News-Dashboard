# Architecture

Status: planned. None of this is built yet.

## Pipeline
RSS feeds -> collect -> clean -> deduplicate -> SQLite
-> embeddings -> clustering -> classification -> summaries
-> Streamlit dashboard (search, chat, trends)

## Technology
Python, Streamlit, SQLite, Sentence Transformers, scikit-learn, Ollama