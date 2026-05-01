---
name: langchain-pro
description: >
  LangChain, LangGraph, RAG pipelines, vector retrieval, and chain composition.
  Activate when building LangChain applications, RAG systems, or LangGraph workflows.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# LangChain Pro

## When to Activate
- Building RAG (Retrieval-Augmented Generation) systems
- Creating LangGraph stateful agent workflows
- Composing multi-step LLM chains
- Connecting LLMs to external data sources

## Core Patterns

- **RAG pipeline**: Document loader → Splitter → Embedder → VectorStore → Retriever → LLM with context
- **Chunk size**: 512-1024 tokens per chunk; 10-20% overlap; semantic chunking > fixed-size for coherence
- **LangGraph nodes**: Each node is a function; edges define transitions; state accumulates across nodes
- **LCEL chains**: `prompt | model | parser` — composable, type-safe chain syntax
- **Retrieval tuning**: k=3-5 docs; MMR (max marginal relevance) for diversity; threshold filtering for relevance
- **Streaming**: `.astream()` for token-by-token streaming; `.astream_events()` for intermediate steps
- **Memory types**: ConversationBufferMemory (full history), ConversationSummaryMemory (compressed), VectorStoreRetrieverMemory (semantic)
- **Tool calling**: `@tool` decorator + `create_tool_calling_agent` — cleanest approach in LangChain v0.2+
- **LangSmith tracing**: Set `LANGCHAIN_TRACING_V2=true` — essential for debugging complex chains
- **Callbacks**: `CallbackManager` for logging, metrics, streaming — plug in at any chain level

## Example Usage

```python
from langchain_anthropic import ChatAnthropic
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_text_splitters import RecursiveCharacterTextSplitter

# RAG pipeline
embeddings = HuggingFaceEmbeddings(model_name="BAAI/bge-small-en-v1.5")
vectorstore = Chroma(embedding_function=embeddings, persist_directory="./db")
retriever = vectorstore.as_retriever(search_kwargs={"k": 4})

prompt = ChatPromptTemplate.from_template("""
Answer based on the following context:
{context}

Question: {question}
""")

llm = ChatAnthropic(model="claude-sonnet-4-6")

rag_chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | llm
)

response = rag_chain.invoke("What is the capital of France?")
```

```python
# LangGraph stateful workflow
from langgraph.graph import StateGraph, END
from typing import TypedDict

class AgentState(TypedDict):
    messages: list
    next_step: str

def research(state): ...
def synthesize(state): ...
def review(state): ...

graph = StateGraph(AgentState)
graph.add_node("research", research)
graph.add_node("synthesize", synthesize)
graph.set_entry_point("research")
graph.add_edge("research", "synthesize")
graph.add_edge("synthesize", END)
app = graph.compile()
```

## Key Principles
1. Enable LangSmith from day one — debugging RAG without traces is guesswork
2. Chunk overlap prevents context boundary information loss — always use 10-20%
3. Reranking retrieved docs (Cohere, cross-encoder) dramatically improves RAG accuracy
4. LangGraph for stateful multi-step agents; simple LCEL chains for single-step tasks
5. Evaluate RAG with RAGAS metrics before production — precision, recall, faithfulness
