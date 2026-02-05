Ongoing GenAI decision support system for construction operations
## Project Status
**Ongoing** — Actively designing and iterating on a production-style GenAI system based on real-world construction workflows and evaluation results.
## Problem Statement
Construction teams rely on fragmented, unstructured data such as contracts, BOQs, site logs, and cost reports to make high-stakes decisions related to risk, cost, and scheduling. These decisions are often manual, time-consuming, and difficult to audit, increasing the likelihood of delays and cost overruns.

This project explores how production-grade LLM-powered systems can be designed to support construction decision-making while meeting enterprise requirements for reliability, interpretability, and governance.
## What This System Does
The Construction Intelligence Copilot acts as an AI-assisted decision support system that:

- Answers complex operational questions related to contract risk, cost variance, and schedule impact  
- Retrieves evidence from unstructured construction documents using retrieval-augmented generation (RAG)  
- Produces traceable, citation-backed outputs to improve trust and auditability  
- Supports human-in-the-loop review for high-risk insights  

This is not a chatbot; it is designed as an operational AI system.
## What This System Does
The Construction Intelligence Copilot acts as an AI-assisted decision support system that:

- Answers complex operational questions related to contract risk, cost variance, and schedule impact  
- Retrieves evidence from unstructured construction documents using retrieval-augmented generation (RAG)  
- Produces traceable, citation-backed outputs to improve trust and auditability  
- Supports human-in-the-loop review for high-risk insights  

This is not a chatbot; it is designed as an operational AI system.
## Current Focus Areas
- Designing and refining RAG pipelines over construction documents  
- Experimenting with prompt orchestration for decision-ready outputs  
- Defining evaluation criteria before trusting AI-assisted insights  
- Incorporating human-in-the-loop validation for high-risk outputs  
- Logging and analyzing system behavior for continuous improvement  
## Tech Stack
- **Language:** Python  
- **LLMs:** OpenAI API (abstracted)  
- **Frameworks:** LangChain / LlamaIndex  
- **Vector Store:** FAISS (local)  
- **API:** FastAPI  
- **Deployment:** Docker  
## Limitations
- Prototype system using synthetic or anonymized data  
- Evaluation metrics are evolving  
- Not yet deployed in a live production environment  
Add initial README for ongoing Construction Intelligence Copilot project
