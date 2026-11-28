# RAGShield Gateway – System Architecture

## 1. Overview

RAGShield Gateway is a local-first security gateway designed to protect Retrieval-Augmented Generation (RAG) and Large Language Model (LLM) applications from malicious inputs and unsafe retrieved content.

It introduces security checks between the application, retrieval pipeline and LLM inference runtime.

## 2. High-Level Architecture

```mermaid
flowchart TD
    A[User Query] --> B[Input Firewall]
    B --> C[Threat Detection]
    C --> D[Risk Scoring]
    D --> E{Security Decision}
    E -->|ALLOW| F[Local Retriever]
    E -->|SANITIZE| G[Content Sanitization]
    E -->|BLOCK| H[Reject Request]
    G --> F
    F --> I[RAG Security Firewall]
    I --> J[LLM Inference Runtime]
    J --> K[Output Firewall]
    K --> L[Response to User]
```

## 3. Main Components

### Input Firewall
Evaluates incoming user queries for potentially malicious instructions and security threats.

### Threat Detection
Analyzes content for:
- Prompt injection
- Jailbreak attempts
- Sensitive-information extraction attempts

### Risk Scoring and Decision Engine
Evaluates detected risks and determines an appropriate security action:

| Decision | Description |
|---|---|
| ALLOW | Permit the request |
| SANITIZE | Process potentially unsafe content |
| BLOCK | Reject unsafe requests |

### Local Retriever
Connects the security pipeline to locally stored knowledge and retrieved documents.

### RAG Security Firewall
Evaluates retrieved content for potentially malicious instructions before it reaches the LLM.

### LLM Inference Runtime
Connects to the local LLM inference environment.

### Output Firewall
Provides a security inspection stage for generated responses before returning them to the user.

## 4. Technology Stack

- Python
- FastAPI
- LangChain
- Sentence-BERT
- ChromaDB
- Ollama

## 5. Security Workflow

1. Receive a user query.
2. Inspect the input for security threats.
3. Calculate a risk score.
4. Apply an appropriate security decision.
5. Retrieve relevant local knowledge.
6. Inspect retrieved content.
7. Pass approved context to the LLM runtime.
8. Inspect the generated response.
9. Return the response to the application.

## 6. Design Goals

- Local-first processing.
- Modular security components.
- Retrieval-aware threat detection.
- Risk-based security decisions.
- Integration with local LLM runtimes.
- Extensible architecture for future security detectors.

## 7. Future Research Directions

- Robustness against indirect prompt injection.
- Detection accuracy across different attack datasets.
- False-positive reduction.
- Performance and latency evaluation.
- Security testing across different LLM models.

## 8. Project Attribution

This is a collaborative project.

Original team repository:
https://github.com/anokhgnair/llm-security-gateway

Individual contribution details are available in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).
