# insure-llm-minimal-RAG

A minimal, end-to-end Retrieval Augmented Generation (RAG) example: ingest documents, embed them, retrieve relevant chunks, and generate an answer with citations.

## What is RAG?

RAG combines information retrieval with a language model. Instead of relying solely on the model’s parametric memory, we:
- Index external knowledge (your docs).
- Retrieve the most relevant chunks at query time.
- Feed those chunks into the LLM as context to produce grounded answers.

This improves freshness, reduces hallucinations, and provides traceable citations.
