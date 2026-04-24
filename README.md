# RAG-Based Customer Support Assistant

## Overview

This project implements a Retrieval-Augmented Generation (RAG) system using LangGraph and Human-in-the-Loop (HITL).

## Features

* PDF-based knowledge retrieval
* ChromaDB vector storage
* LangGraph workflow
* Conditional routing
* Human escalation system

## Tech Stack

* LangChain
* LangGraph
* HuggingFace
* ChromaDB

## How it works

1. PDF is processed into chunks
2. Embeddings stored in vector DB
3. Queries retrieve relevant context
4. LLM generates response
5. Low-confidence → escalated to human
