# Bhupesh Enterprise AI Assistant

This folder contains the FastAPI-based enterprise AI assistant app created for the CAPSTONE project.

## Features
- Chat endpoint powered by Azure OpenAI
- Basic RAG search using Azure AI Search
- Simple governance checks
- Frontend demo page

## Setup
1. Create and activate a Python virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Add your Azure credentials to a local `.env` file (this file is ignored by Git).
4. Start the backend:
   ```bash
   uvicorn backend:app --host 0.0.0.0 --port 8000
   ```
5. Open `index.html` in a browser or use the API at `/chat`.
