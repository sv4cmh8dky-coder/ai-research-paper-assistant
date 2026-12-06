# AI Research Paper Assistant

A lightweight Python application that allows users to upload research papers and other documents, ask natural-language questions, and receive concise, context-aware answers based on the document content.

The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant document excerpts and generate grounded answers.

## Features

- PDF, DOCX and TXT document support
- Automatic text extraction and document chunking
- Text extraction from Word tables
- AI-powered embeddings and semantic search
- Cosine similarity-based retrieval
- Concise, document-based answers
- Numerical comparisons and basic reasoning
- Explicit handling of missing information
- Response-time measurement
- Simple, browser-based Streamlit interface
- Local application execution with cloud-based AI inference

## Technology Stack

- Python 3.12
- Streamlit
- NumPy
- PyMuPDF
- python-docx
- Google Gemini API
- OpenAI API (separate implementation)
- Retrieval-Augmented Generation (RAG)

## How It Works

1. The user uploads a PDF, DOCX or TXT document.
2. The application extracts and divides the text into overlapping chunks.
3. Document chunks are converted into vector embeddings.
4. The user's question is embedded and compared with the document vectors using cosine similarity.
5. The most relevant excerpts are retrieved.
6. The AI model generates a concise answer using the retrieved content.
7. If the requested information is unavailable, the application explicitly reports that it is not present in the document.

## Live Testing Results

The Gemini implementation was tested locally on an Intel-based Mac running macOS Big Sur, using Python 3.12 and Firefox.

Testing was performed using Gemini 3.5 Flash-Lite and three sample research documents containing fictional data.

### Functional Testing

| Feature | Result |
|---|---|
| TXT document processing | Passed |
| PDF document processing | Passed |
| DOCX document processing | Passed |
| Word table extraction | Passed |
| Semantic retrieval | Passed |
| Factual question answering | Passed |
| Numerical reasoning | Passed |
| Missing-information handling | Passed |

### Performance Testing

| Format | Requests | Average | Fastest | Slowest |
|---|---:|---:|---:|---:|
| TXT | 8 | 2.23 s | 0.88 s | 5.09 s |
| PDF | 3 | 1.08 s | 0.92 s | 1.21 s |
| DOCX | 3 | 1.73 s | 0.96 s | 3.24 s |
| **Overall** | **14** | **1.88 s** | **0.88 s** | **5.09 s** |

### Performance Highlights

- 11 out of 11 unique test questions answered correctly
- 14 timed requests, including repeated questions
- Average response time: 1.88 seconds
- Fastest response: 0.88 seconds
- 13 out of 14 requests completed in under five seconds (92.9%)
- Successful missing-information detection across all three document formats

All live tests were conducted using free Gemini API access without incurring API charges.

## Example Questions and Actual Responses

### TXT Document

**Question:** How many students participated in the study?

**Answer:** A total of 120 university students participated in the study.

**Response time:** 0.88 seconds

### PDF Document

**Question:** What was the difference in mean final assessment scores between the two groups?

**Answer:** The difference in mean final assessment scores between the two groups was nine percentage points.

**Response time:** 1.21 seconds

### DOCX Document

**Question:** What was the difference in final mean scores between the two groups?

**Answer:** Based on the excerpts, the difference in final mean scores between the digital flashcards group (86%) and the handwritten notes group (73%) was 13 percentage points.

**Response time:** 3.24 seconds

### Missing Information

**Question:** Which university conducted the study?

**Answer:** The information is not present in the document.

**Response time:** 1.00 seconds

## AI Provider Support

Two separate implementations have been developed:

- **Google Gemini:** Successfully validated through live API testing across PDF, DOCX and TXT documents.
- **OpenAI:** Implemented separately, with live API validation pending funded API access.

## Automated Testing

The Gemini implementation also passed all 8 automated tests on December 6, 2026.

| Metric | Result |
|---|---|
| Tests passed | 8/8 |
| Failures | 0 |
| Execution time | 0.103 seconds |

Tests cover document extraction, chunking, embeddings, similarity retrieval, answer generation and API quota error handling.

Automated tests use mocked API responses, while the live testing results above demonstrate actual Gemini API responses.

## Current Limitations

- Response times depend on network conditions, API availability and model processing time.
- Responses under five seconds are not guaranteed.
- Scanned PDFs requiring optical character recognition (OCR) are not currently supported.
- Testing has focused on small sample documents.
- Larger documents and production-scale workloads require further validation.
- Document excerpts are transmitted to the configured AI provider for processing.

## Project Status

Functional prototype with successful live testing using Google Gemini.

This public repository showcases the application's functionality, architecture, screenshots and measured testing results. The application source code is maintained separately in a private repository.

Source code and further technical demonstrations are available upon request.

## Application Screenshots

### TXT Document Question Answering
![TXT Demo](demo-txt.png)

### PDF Document Question Answering
![PDF Demo](demo-pdf.png)

### DOCX Document Question Answering
![DOCX Demo](demo-docx.png)

### Missing Information Handling
![Missing Information Demo](demo-missing-information.png)
