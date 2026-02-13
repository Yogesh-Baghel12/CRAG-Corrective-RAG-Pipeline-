# CRAG - Corrective Retrieval Augmented Generation

A RAG system with self-correction capabilities using LangGraph, FAISS, and Groq LLM.

## Architecture

```mermaid
graph TD
    A[User Question] --> B[Retrieve Documents]
    B --> C[Evaluate Each Document]
    C --> D{Verdict?}
    
    D -->|CORRECT<br/>score > 0.7| E[Use Internal Docs]
    D -->|INCORRECT<br/>score < 0.3| F[Web Search]
    D -->|AMBIGUOUS<br/>0.3-0.7| G[Use Both Sources]
    
    F --> H[Get Web Documents]
    H --> I[Knowledge Refinement]
    
    E --> I
    G --> H
    
    I --> J[Decompose to Sentences]
    J --> K[Filter Relevant Sentences]
    K --> L[Generate Answer]
    L --> M[Final Response]
```

## Features

- **Document Retrieval**: FAISS vector store with HuggingFace embeddings
- **Relevance Scoring**: LLM-based evaluation with configurable thresholds
- **Self-Correction**: Automatic web search fallback for low-quality retrievals
- **Knowledge Refinement**: Sentence-level filtering for precise context

## Setup

```bash
pip install langchain langchain-community langchain-groq langgraph faiss-cpu sentence-transformers python-dotenv
```

Create `.env`:
```
GROQ_API_KEY=your_key
TAVILY_API_KEY=your_key
```

## Thresholds

- **UPPER_TH**: 0.7 (CORRECT verdict)
- **LOWER_TH**: 0.3 (INCORRECT verdict)
