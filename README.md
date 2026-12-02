# Intelligent Document Generation — RAG Platform Extension

**An intelligent document generation module integrated into an existing enterprise RAG platform.**

Transform natural language requests into downloadable PDF, DOCX, CSV, and TXT documents using information retrieved from indexed knowledge sources.

---

## Project Overview

In enterprise environments, valuable information is often distributed across multiple documents and knowledge repositories. Although Retrieval-Augmented Generation (RAG) systems allow users to query this information through conversational interfaces, transforming retrieved knowledge into structured, downloadable documents remains an additional challenge.

This project extends an existing enterprise RAG platform with an intelligent document generation module.

The extension enables users to request documents through natural language, specify their requirements conversationally, and receive generated files based on information retrieved from the platform's indexed knowledge sources.

## My Contribution

The underlying RAG platform was provided by **NTT DATA** as part of the project environment.

My PFA contribution focuses on designing and integrating the document generation module into the existing chatbot workflow.

### Key Contributions

- **Intent Classification:** Distinguishing document generation requests from standard conversational queries.
- **Parameter Extraction:** Identifying the requested document format, title, language, and generation requirements.
- **Multi-turn Interaction:** Collecting missing information through successive conversational exchanges.
- **Retrieval Integration:** Reusing the existing retrieval pipeline to obtain relevant information from indexed documents.
- **Document Generation:** Generating downloadable PDF, DOCX, CSV, and TXT files.
- **Frontend Integration:** Displaying document previews and download links directly within the chatbot interface.
- **Download Security:** Implementing filename validation and protected file retrieval.

## How It Works

The document generation workflow is integrated into the existing LangGraph chatbot architecture.

1. **User Request:** The user submits a natural language request, such as asking for a report or a structured summary.
2. **Intent Detection:** The system determines whether the request requires a standard chatbot response or document generation.
3. **Parameter Collection:** The system extracts the required parameters and asks follow-up questions when information is missing.
4. **Information Retrieval:** Relevant content is retrieved from the existing knowledge base through the retrieval pipeline.
5. **Document Generation:** The appropriate generator creates the requested file.
6. **Delivery:** The generated document is made available through a preview and a download link in the React interface.

### Supported Output Formats

| Format | Generation Technology | Purpose |
|---|---|---|
| PDF | ReportLab | Structured reports and readable documents |
| DOCX | python-docx | Editable Word documents |
| CSV | Python CSV module and LLM | Structured tabular data |
| TXT | Native Python file handling | Plain-text documents |

## Architecture

The project relies on an existing microservices-based RAG infrastructure.

The document generation module extends the chatbot backend and reuses the existing retrieval capabilities rather than implementing a separate RAG engine.

```mermaid
flowchart TD
    U["User"] --> FE["React / Vite Frontend"]
    FE --> API["FastAPI Chatbot Backend"]
    API --> LG["LangGraph Workflow"]

    LG --> IA["Intent and Parameter Analysis"]
    IA -->|Standard question| CHAT["Existing RAG Chat Workflow"]
    IA -->|Document request| GEN["Document Generation Workflow"]

    CHAT --> RET["Existing LightRAG Retrieval"]
    GEN --> RET

    RET --> DB["Indexed Knowledge Sources"]

    GEN --> FORMAT{"Requested Format"}
    FORMAT --> PDF["PDF Generator"]
    FORMAT --> DOCX["DOCX Generator"]
    FORMAT --> CSV["CSV Generator"]
    FORMAT --> TXT["TXT Generator"]

    PDF --> FILES["Generated Files"]
    DOCX --> FILES
    CSV --> FILES
    TXT --> FILES

    FILES --> DL["Download API"]
    DL --> FE
```

### Existing Platform Infrastructure

The underlying platform includes the following components:

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React, Vite | Chat interface and document interaction |
| Backend | Python, FastAPI | API and application logic |
| Workflow orchestration | LangGraph | Conversational workflow management |
| Document processing | Docling | Document extraction and processing |
| Retrieval | LightRAG | Knowledge retrieval |
| Vector database | Qdrant | Vector storage |
| Graph database | Neo4j | Knowledge graph |
| Relational database | PostgreSQL | Application persistence |
| Language models | OpenAI-compatible LLM APIs | Language understanding and generation |

*These technologies belong to the existing platform infrastructure; the table does not imply that every component was independently developed as part of my contribution.*

## Technology Stack

**My contribution:**

- Python
- FastAPI
- LangGraph
- ReportLab
- python-docx
- Python CSV module
- React
- JavaScript

**Existing platform infrastructure:**

- LightRAG
- Docling
- Qdrant
- Neo4j
- PostgreSQL
- LLM APIs
- Docker

## Implementation Status

The following table distinguishes implemented functionality from features that still require further validation.

| Feature | Status |
|---|---|
| Intent classification | Implemented |
| Document format detection | Implemented |
| Multi-turn parameter collection | Implemented |
| Retrieval integration | Implemented |
| PDF generation | Implemented; previously demonstrated |
| DOCX generation | Implemented; further validation needed |
| CSV generation | Implemented; further validation needed |
| TXT generation | Implemented; further validation needed |
| Download API | Implemented |
| React download interface | Implemented |
| End-to-end generation from indexed documents | Not yet fully validated |
| Automated test suite and CI/CD | Not implemented |

## Environment Requirements

This project was developed within an existing enterprise environment.

The complete chatbot application depends on backend services and infrastructure provided by the company. Consequently, cloning this repository alone is not sufficient to reproduce the complete application independently.

Access to the original backend environment, configured services, credentials, and external integrations is required.

The repository should therefore be considered a project source repository rather than a standalone, independently deployable application.

## Current Limitations

- The complete application cannot operate independently of the enterprise backend infrastructure.
- End-to-end document generation using successfully indexed user documents still requires validation.
- Some PDF configuration parameters are collected but are not yet reflected in the final rendering.
- Automated testing and continuous integration are not yet available.
- Some infrastructure integrations depend on external services and credentials.

## Future Improvements

- Validate the complete ingestion-to-document-generation workflow.
- Expand automated unit and integration testing.
- Apply all collected document formatting parameters.
- Add generation history and document management.
- Improve structured output generation and validation.
- Introduce a more comprehensive deployment and monitoring strategy.

## Acknowledgements

The underlying RAG platform and its enterprise infrastructure were provided by **NTT DATA**.

This project was developed as part of an academic PFA, with a personal contribution focused on extending the existing chatbot workflow through intelligent document generation.

---

**Focus:** Generative AI · Retrieval-Augmented Generation · Natural Language Processing · Document Automation · Microservices Architecture
