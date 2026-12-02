# Intelligent Document Assistant — Chatbot & Document Generation

An intelligent document assistant developed as part of a Final Year Academic Project (PFA). The application combines a conversational chatbot with document generation capabilities, enabling users to interact with their documents, retrieve relevant information, and generate structured reports based on available sources.

The solution combines a React frontend with Python-based document processing and retrieval services.

## Project Objectives

- Simplify document exploration and information retrieval.
- Enable natural-language interaction with document collections.
- Provide context-aware answers grounded in available sources.
- Generate structured reports with source references.
- Offer an intuitive interface for document and conversation management.

## Key Features

### Document Management
- Upload PDF, Word, CSV, and TXT files.
- Extract and process document content.
- Index documents for information retrieval.
- Search relevant information using document metadata.
- Manage an organized document library.

### Intelligent Chatbot
- Conversational interaction with uploaded documents.
- Retrieval of relevant information from available sources.
- Contextual answers grounded in document content.
- Conversation management.

### Document Generation
- Generate reports in PDF, Word, CSV, and TXT formats.
- Organize extracted information into structured outputs.
- Include references to source documents.
- Preview and access generated files.

## Technical Architecture

### Local Demo

The local demonstration provides a lightweight environment to explore the existing application.

It includes:
- React frontend.
- Python demonstration API.
- SQLite database for users, documents, and conversations.
- Lexical search for retrieving relevant document passages.

**Note:** The local demo uses extractive, structured report generation. It does not represent the full LLM-based production architecture.

### Production Architecture

The target production architecture is designed around several components:

- React frontend.
- Chatbot and orchestration APIs.
- Document ingestion and storage services.
- Docling for document processing.
- Vision-Language Models (VLMs) for visual content understanding.
- LightRAG for retrieval-augmented generation.
- PostgreSQL, Qdrant, and Neo4j for data storage and retrieval.

Production components require additional configuration and are not all started by the local demo.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React |
| Backend | Python |
| Demo Database | SQLite |
| Document Processing | Docling |
| Retrieval-Augmented Generation | LightRAG |
| Storage and Retrieval | PostgreSQL, Qdrant, Neo4j |
| Containerization | Docker |

## Getting Started

### Prerequisites

- Python 3.11 or higher.
- Node.js.
- npm.

Docker, cloud credentials, and API keys are not required to run the local demonstration.

### Run the Local Demo

From the project root directory:

```bash
python scripts/start_demo.py
```

On the first run, the script:
- Creates the `.venv-demo` virtual environment.
- Installs the demonstration API dependencies.
- Installs the frontend dependencies.

Open the application at:

```text
http://127.0.0.1:5173
```

Select **Continue to local demo**, then create an account from the login screen.

Demo data is stored in `data/demo/`.

Press `Ctrl + C` in the terminal to stop the services.

## Testing Document Generation

Sample documents are available in:

```text
demo_assets/sample_uploads/
```

They can be used to test PDF, Word, CSV, and TXT document uploads.

Example request:

```text
Generate a PDF summary on ML
```

The system uses available indexed document passages to produce a structured report.

If the requested topic is not covered by the available documents, the application informs the user and does not generate an unsupported report.

## Demo Recording

The repository includes scripts for recording an application demonstration.

Install Playwright:

```bash
python -m pip install playwright
```

Run:

```bash
python scripts/record_demo.py
```

An enhanced version with narration and subtitles can be generated using:

```bash
python -m pip install edge-tts
python scripts/enhance_demo_video.py
```

## Repository Structure

```text
PFA-document-generation/
├── chatbot/
├── data/
├── demo_assets/
├── freellmapi/
├── scripts/
├── services/
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Security

- Store API keys and credentials in environment variables.
- Never commit passwords, API keys, or sensitive information.
- Keep sensitive configuration on the server side.

## Academic Context

Developed as part of a Final Year Academic Project (PFA), focusing on Artificial Intelligence, document processing, information retrieval, and automated document generation.

---

**Keywords:** Intelligent Chatbot · Generative AI · RAG · Document Processing · Information Retrieval · Report Generation · Python · React
