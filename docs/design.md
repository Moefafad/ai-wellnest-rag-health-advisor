# Design notes

Summary of the master's thesis (HTW Berlin, 2024).

## Objectives

1. Integrate retrieval-augmented generation into health counselling and study the technical challenges.
2. Select suitable data sources and process them so that bias and inaccuracy are reduced.
3. Evaluate system quality and user satisfaction.

## Personas

| Persona | Need |
|---|---|
| Stress and mental balance | Burnout prevention, mindfulness, personal tips |
| Performance-oriented professional | Nutrition, training plan, fitness progress |
| Chronic condition (diabetes, weight) | Stable blood sugar, weight management, warnings |

## Main requirements

| Area | Requirement | Priority |
|---|---|---|
| Knowledge | Maintained vector database | High |
| Knowledge | New data can be added easily | Medium |
| History | Chat history stored and kept up to date | High / Medium |
| Accounts | Secure sign-up and sign-in | High |
| Access | Web application | High |
| Access | Voice input and text-to-speech | Medium |
| Access | Several languages | Medium |

## Decisions

- **Embeddings:** `thenlper/gte-large`, chosen for its MTEB retrieval results.
- **Chunking:** recursive splitter, 400 tokens with 20 overlap, exact duplicates removed.
- **LLM:** `gpt-4o-mini`, chosen for budget.
- **Prompt:** built from task, context, examples, role, format and tone. Written in English because the data is English.
- **Hosting:** web app on Firebase; backend behind ngrok because free tiers had too little memory for the model and index.

## User test

Six participants, two per persona, one week of use (29 July to 4 August 2024). Mean score out of 5:

| Criterion | Score |
|---|---|
| Voice messages | 4.8 |
| Navigation | 4.3 |
| User interface | 4.2 |
| Chatbot answers | 3.7 |
| Data security | 3.0 |

Requested: fewer follow-up questions, a simpler mode, reminders, more varied diet suggestions.

## Future work

Continuous updates of the knowledge base with new research, a simpler interface, wearable data, and stronger data protection.
