# Full-Stack PDF RAG Application

**Developed by Rajeshwari R**

A full-stack Retrieval-Augmented Generation (RAG) application that allows users to upload PDF documents, extract text context, index data partitions into localized embeddings, and perform intelligent semantic search queries. This application splits dense information layers into searchable knowledge chunks to provide accurate, context-backed answers directly from an LLM.

## 🚀 Key Features

* **PDF Text Extraction:** Parses complex multi-page PDF documents into clean, raw text data instantly upon upload.
* **Smart Text Chunking:** Dynamically fragments raw document outputs into semantic chunks with optimized overlap windows to preserve contextual dependencies.
* **Vector Embeddings Pipeline:** Computes high-dimensional text vectors and performs fast vector mathematics to extract relative document snippets.
* **Context-Aware Semantic Q&A:** Feeds matched text segments into an OpenAI chat completion engine, ensuring exact reference-backed question answering.

## 🛠️ Tech Stack & Architecture

* **Frontend Framework:** Next.js (App Router) / React, Tailwind CSS
* **LLM & Embedding Engine:** OpenAI API Node.js SDK (Upgraded to the current `v4.x` / `v6.x` client specification standard)
* **Models Used:** `gpt-4o-mini` (Chat Completions) and `text-embedding-3-small` (Vector Embeddings)

## ⚙️ Getting Started

### Prerequisites
Ensure you have Node.js installed on your workspace.

### Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/Rajeshwari1403/RAG_APPLICATION.git](https://github.com/Rajeshwari1403/RAG_APPLICATION.git)
   cd RAG_APPLICATION
