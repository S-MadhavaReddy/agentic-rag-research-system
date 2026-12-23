# Agentic RAG Research System

An LLM-powered research assistant that combines Retrieval-Augmented Generation (RAG), task planning, tool calling, conversational memory, and reflection-based self-correction to handle complex research queries.

## Overview

This project explores how an AI agent can go beyond simple question answering by planning tasks, retrieving relevant information, using specialized tools, maintaining conversational context, and reviewing its own responses.

The system uses a collection of technical PDF documents as its knowledge base and supports both document-based question answering and user-specific memory retrieval.

## Architecture

```mermaid
flowchart TD
    A[User Query] --> B[Planning LLM]
    B --> C[Task Parsing]
    C --> D[Sequential Task Execution]
    D --> E[LangChain RAG Agent]
    E --> F[RAG Tool]
    E --> G[Memory Tool]
    F --> H[Qdrant Document Collection]
    G --> I[Qdrant Memory Collection]
    D --> J[Result Synthesis]
    J --> K[Reflection and Evaluation]
    K -->|PASS| L[Final Response]
    K -->|FAIL| M[Self-Correction]
    M --> L
    L --> N[Memory Extraction and Storage]
```

## Key Features

**1. Agentic RAG**
- Loads technical PDF documents using PyPDFLoader.
- Splits documents into smaller overlapping chunks.
- Generates embeddings using Hugging Face.
- Stores document vectors in Qdrant.
- Retrieves relevant document chunks using semantic similarity search.
- Includes source document and page information in retrieved context.

**2. Planning and Task Decomposition**
- Uses an LLM-based planner to break complex queries into smaller tasks.
- Parses the generated plan into executable tasks.
- Executes tasks sequentially using the RAG agent.
- Combines individual results into a structured response.

**3. Tool Calling**
- PDF Retrieval Tool: Retrieves relevant information from uploaded documents.
- Memory Retrieval Tool: Searches previously stored user information.
- Selects tools based on the user's query.

**4. Short-Term and Long-Term Memory**
- Short-term memory maintains previous conversation messages.
- Qdrant stores extracted user information as semantic memories.
- Retrieves relevant memories using similarity search.
- Includes duplicate-memory checking.

**5. Reflection and Self-Correction**
- Reviews generated answers for relevance, grounding, factual consistency, and completeness.
- Generates a PASS or FAIL verdict.
- Regenerates the response using reviewer feedback when issues are identified.

## Technology Stack

| Component | Technology |
|---|---|
| Programming | Python |
| LLM | Llama 3.3 70B Versatile |
| LLM API | Groq |
| AI Framework | LangChain |
| Agent Creation | LangChain create_agent |
| Embeddings | Hugging Face |
| Embedding Model | all-MiniLM-L6-v2 |
| Vector Database | Qdrant |
| Document Loading | PyPDFLoader |
| Text Splitting | RecursiveCharacterTextSplitter |
| Environment | Google Colab |

## Workflow

1. Load technical PDF documents.
2. Split documents into chunks with overlap.
3. Generate embeddings and store them in Qdrant.
4. Receive a user query.
5. Generate an execution plan using the planning LLM.
6. Execute individual tasks using the tool-enabled RAG agent.
7. Retrieve relevant document information or user memories.
8. Combine task results into a final response.
9. Evaluate the response through reflection.
10. Apply self-correction when necessary.
11. Extract and store relevant user information in memory.

## Run the Project

1. Open the notebook in Google Colab.
2. Install the required dependencies using the first notebook cell.
3. Add your Groq API key to Google Colab Secrets using the name `groq_api`.
4. Upload the following PDF documents into the Colab `/content/` directory:
   - `AgenticAI.pdf`
   - `HuugingFace.pdf`
   - `LangChain.pdf`
   - `MCP.pdf`
5. Execute the notebook cells sequentially.
6. Start interacting with the research assistant.

## Important Notes

- The notebook currently uses local Qdrant storage at `/content/rag_agent_db`.
- Qdrant collections are recreated during initialization. Existing indexed documents and memories are therefore cleared when that initialization runs again.
- Google Colab runtime storage is temporary. Memories are not preserved across runtime resets.
- The Groq API key should be configured through Colab Secrets and never committed to GitHub.
- This is an experimental learning project demonstrating agentic workflows, retrieval, memory, and self-correction.

## Author

**Madhava Reddy Siddamurthy**

AI Engineer | Generative AI | LLMs | RAG | Agentic AI

[GitHub](https://github.com/S-MadhavaReddy)

