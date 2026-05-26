# AI Agent Project

## Goal

Create a personal AI agent ecosystem using:

- n8n
- Docker
- Telegram Bot API
- GigaChat API
- RSS feeds
- HH.ru API
- Tavily Search
- RAG pipeline

The agent should:
- help choose a specialization,
- generate learning recommendations,
- create news digests,
- analyze job market trends,
- act as a personal mentor,
- optionally support RAG-based document retrieval.

---

# Task 1 — Infrastructure Setup

## Requirements

Deploy and configure:

- n8n
- Docker environment
- GigaChat API integration

## Workflow

Create a workflow in n8n that:

1. Receives a message
2. Sends it to GigaChat
3. Returns the response

## Result

Repository must contain:

- screenshot of working n8n workflow,
- screenshot of successful response from GigaChat.

---

# Task 2 — Career Recommendation AI Agent

## Goal

Create a Telegram bot that:

- asks questions about:
  - experience,
  - interests,
  - strengths/weaknesses,
  - goals,
  - preferred work format,
- analyzes answers,
- recommends a specialization.

## Requirements

Use:

- Telegram Trigger
- AI Agent
- GigaChat 2
- SimpleMemory

## Result

Repository must contain:

- exported n8n workflow JSON,
- PDF with bot interaction screenshots,
- `task3.txt` with:
  - prompt structure explanation,
  - key rules,
  - reasoning behind prompt design.

---

# Task 3 — News Digest Agent

## Goal

Create an automated digest system.

## Requirements

The workflow should:

1. Parse RSS feeds from at least 3 Telegram channels
2. Summarize posts using AI
3. Generate daily digest
4. Send digest into private Telegram channel

## Digest Format

- General summary
- Channel name + number of posts
- Short summaries + links

## Technologies

- RSS
- Telegram
- GigaChat 2
- n8n Scheduler

## Result

Repository must contain:

- exported workflow JSON,
- PDF with Telegram digest screenshots.

---

# Task 4 — Vacancy Analysis Agent

## Goal

Analyze job market trends.

## Workflow

1. Parse vacancies from HH.ru API
2. Extract required skills
3. Normalize technologies
4. Find top competencies
5. Send weekly report to Telegram

## Output Example

- Python — 15 mentions
- Docker — 10 mentions
- SQL — 8 mentions

## Technologies

- HH.ru API
- GigaChat 2
- Telegram
- n8n

## Result

Repository must contain:

- exported workflow JSON,
- PDF with generated reports.

---

# Task 5 — Personal Mentor Agent

## Goal

Create AI mentor for learning and interview preparation.

## Workflow

1. Ask what the user wants to learn
2. Determine current level
3. Generate learning roadmap
4. Send educational posts step-by-step
5. Avoid duplicate topics
6. Continue until roadmap is complete

## Requirements

Use:

- GigaChat 2
- Tavily Search API
- Static Data storage
- AI Agent
- HTTP Request
- JavaScript Code nodes

## Result

Repository must contain:

- exported workflow JSON,
- PDF with Telegram interaction screenshots.

---

# Bonus Task — RAG System

## Goal

Build simple Retrieval-Augmented Generation pipeline.

## Requirements

1. Upload multiple PDF documents
2. Store embeddings in vector database
3. Use embedding model
4. Retrieve relevant chunks
5. Generate answers using GigaChat 2

## Technologies

- Simple Vector Store
- Hugging Face Embeddings
- GigaChat 2
- PDF Loader
- n8n

## Result

Repository must contain:

- exported workflow JSON,
- PDF with RAG interaction examples.
