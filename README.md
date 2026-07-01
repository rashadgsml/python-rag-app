# AI RAG Backend

A Retrieval-Augmented Generation (RAG) backend built with FastAPI. The application allows users to upload documents, process their contents into vector embeddings, and retrieve relevant context for natural language queries using large language models.

## Features

- Document upload and processing
- Automatic text extraction and chunking
- Vector embeddings for semantic search
- Retrieval-Augmented Generation (RAG)
- Similarity search and reranking
- REST API with Swagger documentation
- Environment-based configuration

## Tech Stack

- Python
- FastAPI
- OpenAI API
- Cohere API
- Turbopuffer
- PyMuPDF
- Uvicorn

## Project Structure

- Document upload API
- Retrieval API
- Embedding generation
- Vector database integration
- Context retrieval
- Reranking pipeline

## Getting Started

### Requirements

- Python 3.10+
- Virtual environment

### Installation

```bash
python -m venv .venv
source .venv/bin/activate      # Linux/macOS
.venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

### Configuration

Create a `.env` file and configure the required API keys.

Example:

```
OPENAI_API_KEY=...
COHERE_API_KEY=...
TURBOPUFFER_API_KEY=...
```

### Run

```bash
uvicorn main:app --reload
```

The API documentation is available at:

```
http://localhost:8000/docs
```

## Workflow

1. Upload a document.
2. Extract and preprocess the text.
3. Split the text into chunks.
4. Generate vector embeddings.
5. Store embeddings in the vector database.
6. Retrieve relevant context based on user queries.
7. Rerank retrieved results before sending them to the language model.

## Future Improvements

- Support for additional document formats
- Hybrid search
- Conversation memory
- Evaluation metrics
- Authentication
- Docker deployment