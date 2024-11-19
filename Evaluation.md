## Overview
The RAG pipeline has many different levers to tweak, so it's hard to know what's going wrong, what to change, where to start.
We need an evaluation framework, and that's what this is about. 

We are dealing with two distinct systems:
- the search system (**Bitcoin Search API**)
- the question answering (QA) system (**chat-btc**)

The search system acts as the backbone, fetching relevant information upon which the QA system builds its answers. A comprehensive evaluation strategy should include both systems, assessing them individually and how well they integrate and complement each other in providing accurate, relevant answers to the user's queries.

## RAG
Retrieval-Augmented Generation (RAG) is the practice of incorporating custom user-provided data sets in generative AI workflows. This is done to augment the capabilities of Large Language Models (LLMs) with data that was not included in its original training dataset.

[chat-btc](https://github.com/bitcoinsearch/chat-btc) is a simple, suboptimal RAG application with the following approach:
- 📥 **Data Ingestion**:
  - Scrape and add documents to Elasticsearch
- 🔍 **Query Processing**:
  - Prompt gpt-3.5-turbo to extract keywords from user's last 10 questions
- 🎯 **Information Retrieval**:
  - Use keywords (or query as fallback) to get relevant documents from **Bitcoin Search API**
  - Filter out StackExchange Questions
- ✍️ **Response Generation**
  - Include the last 4 to 6 messages of chat history
  - remove documents until under 7000 tokens context window

The biggest difference with our approach and most of the **Simple / Naive RAG** approaches in the wild is the lack of
- a [[chunking]] strategy for better semantic segmentation of long documents
- usage of [[embeddings]] and vector databases instead of full-text search and Elasticsearch

Additionally, there are numerous RAG improvement techniques, but we can't really assess and improve our current setup with an evaluation framework.

## Evaluation 

**Without an evaluation-based guided flow it is difficult to accurately measure progress and iteratively refine it**. 

RAG quality is inherently use-case-dependent. It depends on the database and its contents.

### Metrics
- Context Relevance: tells us whether the necessary information to answer the question is in the retrieved documents
- Chunk Relevance: tells us how much of the information retrieved is actually usefull for answering the question versus just noise
- ROUGE-L
- BERTScore
- BERT Sentence Similarity
