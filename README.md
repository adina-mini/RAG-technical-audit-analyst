# RAG-Powered Technical Audit Analyst

A retrieval-augmented Q&A agent that lets you ask natural-language questions against technical audit documents (e.g. smart contract security audits) and get answers grounded in the actual document content — instead of manually searching PDFs for the relevant section.

## Overview

Technical audit reports (like smart contract security audits) are long, dense documents. Finding a specific finding or clause manually means scanning dozens of pages. This agent ingests audit PDFs into a vector database and answers direct questions against them in real time, citing only what's actually in the source document.

## How It Works

1. **Document Ingestion** — audit PDFs (e.g. a CertiK smart contract audit) are pulled from Google Drive and embedded using Google Gemini's embedding model, then stored in a Pinecone vector index for retrieval.

2. **Query Handling** — when a user sends a question through the chat trigger, the agent:
   - Retrieves the top 20 most relevant chunks from the Pinecone index based on the question
   - Aggregates those chunks into a single audit context
   - Passes the context and question to a Gemini LLM chain, which answers strictly from the retrieved content

3. **Grounded Responses** — because answers are generated only from retrieved document chunks rather than the model's general knowledge, responses stay accurate to the specific audit being queried.

## Example Use Case

Ingested with a CertiK smart contract audit (Axie Infinity) as a sample document — a user can ask things like "What were the high-severity findings?" and get an answer pulled directly from the relevant section of the audit, instead of manually reading the full report.

## Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | n8n |
| Vector Store | Pinecone |
| Embeddings | Google Gemini (gemini-embedding-001) |
| LLM | Google Gemini Chat Model |
| Document Source | Google Drive |

## Status

Core retrieval and Q&A pipeline is functional and tested against a real audit document. Ingestion step (Google Drive download) is currently a manual/disabled trigger, run once per new document to populate the index.