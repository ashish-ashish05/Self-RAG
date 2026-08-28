# Self-RAG: Self-Reflective Retrieval-Augmented Generation

An implementation of **Self-RAG (Self-Reflective Retrieval-Augmented Generation)** using **LangGraph**, designed to improve the reliability of LLM-generated responses through adaptive retrieval, document relevance grading, answer verification, and iterative refinement.

The project is inspired by the **Self-RAG research paper** and implements a self-reflective RAG workflow that can decide when retrieval is required, evaluate retrieved information, verify generated answers, and rewrite queries when the initial retrieval is insufficient.

## Architecture

```text
                         User Query
                              │
                              ▼
                  ┌──────────────────────┐
                  │   Retrieval Decision │
                  │   Is retrieval       │
                  │      required?       │
                  └──────────┬───────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
                   No                Yes
                    │                 │
                    ▼                 ▼
              Direct Answer     Vector Retrieval
                                      │
                                      ▼
                            Document Relevance
                                Grading
                                      │
                              ┌───────┴───────┐
                              │               │
                           Relevant       Insufficient
                              │               │
                              ▼               ▼
                       Answer Generation  Query Rewriting
                              │               │
                              ▼               │
                       Answer Verification ◄──┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                 Supported          Unsupported
                    │                   │
                    ▼                   ▼
               Usefulness          Answer Revision
                 Check                  │
                    │                   │
                    └─────────┬─────────┘
                              ▼
                        Final Response
```

## Key Features

* **Adaptive Retrieval** — Dynamically determines whether external knowledge retrieval is required for a given query.
* **Semantic Retrieval** — Uses vector similarity search to retrieve relevant information from PDF documents.
* **Document Relevance Grading** — Evaluates retrieved documents and filters irrelevant context before answer generation.
* **Answer Grounding Verification** — Checks whether the generated response is supported by the retrieved context.
* **Answer Refinement** — Revises unsupported answers instead of immediately returning potentially unreliable responses.
* **Query Rewriting** — Reformulates queries when the initial retrieval does not provide sufficient information.
* **Iterative RAG Workflow** — Supports retrieval, generation, evaluation, and refinement through a conditional LangGraph workflow.
* **Structured LLM Decisions** — Uses structured outputs to make retrieval, grading, verification, and rewriting decisions.

## Workflow

### 1. Retrieval Decision

The system first evaluates the user query and determines whether external information is required.

If retrieval is unnecessary, the query can proceed directly to answer generation.

If retrieval is required, the system moves to the document retrieval stage.

### 2. Document Retrieval

PDF documents are loaded and processed into smaller chunks using:

* `PyPDFLoader`
* `RecursiveCharacterTextSplitter`

The chunks are converted into vector embeddings and stored in a **FAISS** vector database.

### 3. Document Relevance Grading

Retrieved documents are evaluated for their relevance to the original query.

Irrelevant documents are filtered out so that the generation step receives more useful context.

### 4. Answer Generation

The LLM generates an answer using the retrieved context.

The response then enters the self-reflection stage rather than being returned immediately.

### 5. Answer Verification

The generated response is evaluated to determine whether it is adequately supported by the retrieved documents.

The workflow checks whether the answer is grounded in the available evidence.

### 6. Answer Revision

If the generated answer is not sufficiently supported by the retrieved context, the workflow can revise the response using the available evidence.

### 7. Query Rewriting

When the retrieved documents are insufficient, the system rewrites the original query to improve the next retrieval attempt.

This creates an iterative retrieval-refinement loop rather than relying entirely on the first search.

## Tech Stack

| Technology                     | Purpose                                        |
| ------------------------------ | ---------------------------------------------- |
| Python                         | Core implementation                            |
| LangGraph                      | Workflow orchestration and conditional routing |
| LangChain                      | LLM and retrieval components                   |
| Google Gemini                  | LLM and embedding generation                   |
| FAISS                          | Vector similarity search                       |
| PyPDFLoader                    | PDF document ingestion                         |
| RecursiveCharacterTextSplitter | Document chunking                              |
| Pydantic                       | Structured LLM outputs                         |

## Project Structure

```text
Self-RAG/
│
├── documents/
│   └── PDF knowledge sources
│
├── self_rag.ipynb
│   └── Complete Self-RAG implementation
│
├── requirements.txt
│
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/ashish-ashish05/Self-RAG.git
cd Self-RAG
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and add your Google API key:

```env
GOOGLE_API_KEY=your_api_key_here
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
self_rag.ipynb
```

and execute the notebook cells.

## Why Self-RAG?

Traditional RAG systems generally follow a fixed pipeline:

```text
Query → Retrieve → Generate
```

This approach can retrieve unnecessary information or generate answers from irrelevant or insufficient context.

This implementation introduces a more adaptive workflow:

```text
Query
  ↓
Should I retrieve?
  ↓
Retrieve
  ↓
Is the document relevant?
  ↓
Generate
  ↓
Is the answer supported?
  ↓
Is the answer useful?
  ↓
Final Response
```

When retrieval is insufficient, the system can rewrite the query and attempt retrieval again.

This feedback-driven architecture helps make the RAG pipeline more **adaptive, grounded, and self-correcting**.

## Key Takeaways

This project demonstrates how a RAG system can move beyond a fixed **retrieve → generate** pipeline by introducing feedback and evaluation at multiple stages.

The implementation focuses on:

- **Adaptive retrieval** — deciding when document retrieval is necessary.
- **Retrieval evaluation** — grading retrieved documents for relevance before generation.
- **Grounded generation** — using retrieved context as evidence for responses.
- **Self-verification** — checking whether generated answers are supported by the retrieved context.
- **Iterative refinement** — revising answers when they are not adequately supported.
- **Query optimization** — rewriting queries when the initial retrieval does not provide useful context.

The workflow is orchestrated using **LangGraph**, allowing retrieval, generation, evaluation, and refinement steps to be connected through conditional paths and feedback loops.

## References

This project is inspired by the Self-RAG research:

**Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection**

The original research introduces a framework that enables language models to adaptively retrieve information and self-critique generated responses.

## Author

**Ashish**
