# AI Wellnest: a RAG-based health advisor

A health, nutrition and mental-wellbeing chatbot that answers from a curated knowledge base instead of from the language model's memory alone. Built in 2024 as my master's thesis, *Konzeption und Entwicklung eines RAG-basierten KI Gesundheitsberaters* (Industrial Sales and Innovation Management, HTW Berlin).

> **Disclaimer:** research prototype. It is not a medical device and does not replace a doctor.

## Problem

In Germany an hour of health counselling costs roughly 120 to 180 euros, advice is often sporadic, and general-purpose chatbots can state wrong or outdated things with confidence. The thesis asks whether retrieval-augmented generation can make this kind of advice cheaper and better grounded.

## Architecture

```mermaid
flowchart LR
    U[User] --> F[Flutter web app]
    F <--> FB[(Firebase Auth and Firestore)]
    F -->|question and history| B[FastAPI backend on Colab]
    B --> V[(FAISS index)]
    V -->|top 5 chunks| B
    B -->|prompt and context| L[OpenAI gpt-4o-mini]
    L --> B --> F
```

| Layer | Choice |
|---|---|
| Embeddings | `thenlper/gte-large` |
| Chunking | 400 tokens, 20 overlap, duplicates removed |
| Vector store | FAISS, cosine distance |
| LLM | OpenAI `gpt-4o-mini` |
| Extra source | PubMed, used only when retrieval returns nothing |
| Backend | FastAPI, exposed through ngrok |
| Frontend | Flutter, Firebase sign-in, voice input and text-to-speech |

**Knowledge base** (Hugging Face datasets): `Amod/mental_health_counseling_conversations`, `Roger21/NutritionFineTune_1`, `lavita/ChatDoctor-HealthCareMagic-100k`, `Eitanli/diet_type`.

## Repository

| Path | Content |
|---|---|
| `notebooks/vector_database_and_rag.ipynb` | Builds the index, runs the RAG pipeline and the Giskard evaluation (Colab) |
| `notebooks/backend_api.ipynb` | FastAPI service |
| `docs/design.md` | Requirements, personas, design decisions and user test |
| `frontend/` | Flutter application |

## API

| Endpoint | Input | Output |
|---|---|---|
| `POST /ask-question/` | `{"question": "...", "history": [{"question": "...", "answer": "..."}]}` | `{"answer": "..."}` |
| `POST /upload-pdf/` | multipart field `file` (PDF) | confirmation; the text is chunked, embedded and added to the index |

## Evaluation

**Giskard RAGET**, 60 generated questions, LLM as judge, as reported in the thesis:

| Component | Score |
|---|---|
| Overall correctness | 93.33 % (4 of 60 wrong) |
| Knowledge base | 93.25 |
| Router | 85 |
| Generator | 78 |
| Retriever | 75 |
| Rewriter | 60 |

The test questions were generated from the same knowledge base, so the score says how well the system uses its own sources, not how medically correct it is.

**User test:** 6 participants used the app for one week. Voice messages and the interface scored well; data security and the number of follow-up questions were the main criticisms.

## Limitations and what I would change today

- The thesis describes an *agentic* pipeline. The notebook defines retriever and PubMed tools, but the answer function does a single retrieval followed by one LLM call. A real tool-calling loop is the next step.
- PubMed is queried only when retrieval returns nothing, which with FAISS practically never happens.
- No reranker, no hybrid search, no per-answer citations.
- Query rewriting was the weakest component.
- No medical safety guardrails such as emergency detection.
- The API has no authentication. Anyone with the URL can upload a PDF into the knowledge base.
- Uploaded PDFs are split by characters, the original index by tokens.

## Run it

1. Open the notebook in Google Colab and copy `.env.example` to `.env`, fill in `OPENAI_API_KEY` and upload it next to the notebooks. Run the index notebook first, then `backend_api.ipynb` (it also needs `NGROK_AUTHTOKEN`). The code uses 2024 library versions and may need pinning.
2. Frontend: create your own Firebase project, copy `frontend/.env.example` to `frontend/.env` and fill in your web app values, store your backend URL in Firestore at `env/api` (field `api_url`), then `flutter run -d chrome --dart-define-from-file=.env`.

## Author

Muhammad Farhan Fadhilah
