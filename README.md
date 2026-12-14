# Enterprise Systems & AI Architecture Portfolio
**Author:** Sidharth Mazumdar  
**Focus Areas:** Distributed Systems, Event-Driven Architecture, High-Throughput Java/Spring Boot Platforms, Production AI & Governance  

---

## Executive Overview
This portfolio documents production-grade architectural blueprints, Architectural Decision Records (ADRs), and technical governance standards developed across 14+ years of systems engineering. The architectures showcased here span retail tech, Tier-1 capital markets and open banking and executive startup delivery as AI Solution Architect at Quaapton AI Solutions.

Every case study follows the **C4 Architectural Modeling Standard** (Context, Container, Component, Code/Sequence) with runnable Mermaid.js diagrams, concrete operational trade-offs, security compliance boundaries (GDPR, BaFin/PSD2), and FinOps optimization metrics, strictly reflecting the technology state-of-the-art at the time of execution.

---

## Repository Structure & Project Timelines

```text
├── README.md                                    # Executive summary, bio, and architectural principles
├── architecture-blueprints/
│   ├── CS-01-wms-nlp-discrepancy-engine.md     # Case Study 1: Inbound Slotting & NLP Engine (Retail Tech)
│   ├── CS-02-travel-platform-overhaul.md        # Case Study 2: Cloud Overhaul & Distributed Booking Engine (Travel Platform, 2025)
│   └── CS-03-fintech-ai-underwriting-copilot.md # Case Study 3: Forensic AI Underwriting Copilot & MCP Sandbox (Quaapton Finance, 2026)
├── architecture-records/
│   ├── ADR-001-transformer-onnx-vs-apis.md     # ADR 1: Fine-Tuned Transformer Models on ONNX vs. Cloud APIs (2022)
│   ├── ADR-002-event-driven-cqrs-booking.md    # ADR 2: Event-Driven Microservices, Java 21 Virtual Threads & CQRS (2025)
│   └── ADR-003-mcp-sandbox-vs-pure-llm.md      # ADR 3: Model Context Protocol (MCP) & Sandbox vs. Pure LLM Calculations (2026)
└── engineering-playbook/
    ├── 01-architecture-governance-rfcs.md      # Lightweight RFC lifecycle, ADR guidelines, and DDD boundaries
    ├── 02-observability-sla-standards.md       # OpenTelemetry, RED/USE metrics, structured logging, and APM
    └── 03-quality-gates-finops-security.md     # Trunk-based CI/CD, SonarQube gates, GDPR/FinOps compliance
```

---
