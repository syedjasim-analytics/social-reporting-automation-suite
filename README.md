# Multi-Model Customer Support Website Chatbot

A production-oriented customer support chatbot architecture featuring **multi-model LLM routing**, **multimodal screenshot inspection**, **SLA priority scoring (P1–P3)**, and **structured JSON CRM ticket escalation**.

- **Live Interactive Demo:** [Launch Support Studio & Widget](https://syedjasim-analytics.github.io/portfolio/?demo=chatbot)
- **Author:** Muhammad Jasim Ali ([Portfolio](https://syedjasim-analytics.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/syed-jasim-ali/))

---

## Key Capabilities

- **3-Mode Multi-Model Routing**
  - **Fast FAQ & Triage:** Low-latency resolution for product, billing, shipping, and general inquiries.
  - **Deep Technical & Policy Reasoning:** Multi-step diagnostics and policy-grounded answers.
  - **Strict Escalation Router:** Structured JSON intent classification with human handoff triggers.
- **Multimodal Support Input:** Supports customer screenshot uploads alongside text queries for faster troubleshooting.
- **SLA Triage & CRM Ticket Handoff:** Classifies priority (`P1` Urgent / `P2` Standard / `P3` Low) and generates a structured escalation ticket summary for human agents.
- **Resilient Fallback Engine:** Automatically falls back to deterministic policy-grounded knowledge base responses if upstream LLM endpoints hit rate limits (`429`) or timeouts.

## Architecture Overview

```text
User Query (+ Optional Screenshot)
        │
        ▼
Intent & SLA Classifier (P1–P3)
        │
        ├──► Fast FAQ Route ──────────► Direct Grounded Reply
        ├──► Deep Policy Route ───────► Multi-Factor Reasoning Reply
        └──► Escalation Trigger ──────► Structured JSON Ticket + CRM Queue
