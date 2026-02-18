# RAG based Chrome Extension

A simple Retrieval-Augmented Generation (RAG) based Chrome extension
that allows users to ask questions about any webpage using LLMs.

## Features

-   Extracts webpage content from the browser
-   Splits text into chunks for processing
-   Generates embeddings and stores them in FAISS
-   Retrieves relevant context for user queries
-   Produces answers using LLMs (Gemini)

## Tech Stack

-   Python
-   LangChain
-   FAISS
-   Google Generative AI (Gemini)
-   Chrome Extension APIs

## How it Works

1.  Webpage content is captured
2.  Text is chunked and embedded
3.  Stored in vector database
4.  User asks a question
5.  Relevant context retrieved
6.  LLM generates grounded response

## Use Cases

-   Ask questions about any webpage
-   Summarize articles
-   Context-aware browsing assistant

## Author

AI/ML Engineer Project
