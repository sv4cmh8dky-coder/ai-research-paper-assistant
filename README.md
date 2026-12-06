# AI Research Paper Assistant

A lightweight Python application designed to answer natural-language questions about research papers and other documents using Retrieval-Augmented Generation (RAG).

The application combines document processing, semantic search and large language models to generate concise, context-aware answers through a simple browser-based interface.

## Features

- PDF, DOCX and TXT document support
- Automatic text extraction and document chunking
- Semantic search using OpenAI embeddings
- Cosine similarity-based retrieval
- Context-grounded question answering
- Concise, direct responses
- Missing-information handling
- Simple Streamlit interface
- Local execution without a separate vector database
- API key input through the application interface

## Application Preview

<img width="2032" height="1091" alt="Screenshot 2026-12-06 at 15 12 26" src="https://github.com/user-attachments/assets/929a86e6-7060-45dd-b94c-e3886cfc936d" />


## System Architecture

```text
Document Upload
      |
      v
Text Extraction
      |
      v
Document Chunking
      |
      v
OpenAI Embeddings
      |
      v
In-Memory Vector Storage
      |
      v
User Question
      |
      v
Semantic Similarity Search
      |
      v
Relevant Document Chunks
      |
      v
OpenAI Language Model
      |
      v
Concise Answer
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Browser-based user interface |
| OpenAI API | Embeddings and answer generation |
| NumPy | Vector similarity calculations |
| PyMuPDF | PDF text extraction |
| python-docx | Word document processing |
| unittest | Automated testing |

## Example Use Case

A researcher uploads an academic paper and asks questions about its methodology, experimental results or conclusions.

The application retrieves relevant document sections and uses them as context for generating an answer.

### Illustrative Questions and Expected Answers

| Question | Expected Answer |
|---|---|
| How many students participated in the study? | 120 university students. |
| How long was the intervention? | Six weeks. |
| Which group achieved the highest score? | The spaced repetition group, with 84%. |
| Who was the principal investigator? | The information is not present in the document. |

These examples are based on a synthetic research document and represent expected responses rather than verified live API outputs.

## Design Principles

- Lightweight and modular architecture
- Minimal external infrastructure
- Separation of user interface and retrieval logic
- Document-grounded answer generation
- Secure handling of API credentials
- Maintainable and extensible Python implementation

## Development and Testing Status

- Python application implemented
- Local environment configured successfully
- Browser interface verified on macOS
- Document processing and retrieval logic implemented
- OpenAI API integration implemented
- Live API response validation pending funded API access
- End-to-end accuracy and latency benchmarking pending

## Future Improvements

- Alternative AI provider integration
- Local language model support
- Source citations and page references
- Multiple-document question answering
- Response-time optimisation
- OCR support for scanned documents

## Source Code Availability

This repository serves as a public portfolio demonstration of the application's design, architecture and capabilities.

The complete implementation is maintained in a separate private repository. Source code may be made available for relevant professional engagements.

## Project Status

Functional prototype under development and evaluation.
