# RAGShield Gateway

### A Local-First Security Gateway for Retrieval-Augmented Generation (RAG) and Large Language Models (LLMs)

RAGShield Gateway is a collaborative cybersecurity project designed to identify and mitigate security threats targeting LLM applications and Retrieval-Augmented Generation pipelines.

It acts as a security layer between retrieval systems and LLM inference runtimes, helping protect applications against malicious prompts and unsafe retrieved content.

## Key Features

- **Prompt Injection Detection:** Identifies potentially malicious instructions in user inputs and retrieved content.
- **Jailbreak Detection:** Detects attempts to bypass model safety restrictions.
- **Sensitive Information Protection:** Identifies potential attempts to extract confidential information.
- **Risk-Based Decision Engine:** Uses ALLOW, SANITIZE and BLOCK decisions.
- **Local Retrieval:** Integrates a local retrieval pipeline for RAG applications.
- **API Integration:** Connects security components through an API layer.
- **Output Security:** Supports security checks on model-generated responses.

## Architecture Overview

The gateway is organized around the following security stages:

1. Input Firewall
2. Local Retriever
3. RAG Security Firewall
4. LLM Inference Runtime
5. Output Firewall

The security pipeline evaluates potentially unsafe content and applies appropriate security decisions.

## Technology Stack

- Python
- FastAPI
- LangChain
- Sentence-BERT (SBERT)
- ChromaDB
- Ollama

## Security Decisions

| Decision | Purpose |
|---|---|
| ALLOW | Permit content that passes security checks |
| SANITIZE | Process content to reduce identified risks |
| BLOCK | Reject content identified as unsafe |

## My Individual Contributions

This is a collaborative team project. My major technical contributions include:

- Threat detection mechanisms for prompt injection, jailbreak and sensitive-information extraction attempts.
- Risk-based security decision engine and ALLOW / SANITIZE / BLOCK workflow.
- Local retrieval pipeline integration.
- API integration across gateway components.
- Overall system architecture and component integration.

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for further details.

## Testing and Evaluation

The development process included automated testing and security evaluation.

Reported development results include:
- 59 passing automated tests.
- Detection and false-positive evaluation on a test dataset.

These results are development-stage measurements and should not be interpreted as proof of protection against all attacks.

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for deployment-related information.

## Team and Attribution

This project was developed collaboratively.

Original team repository:
https://github.com/anokhgnair/llm-security-gateway

This repository is a fork of the original project. Original authorship and team contributions are acknowledged.

## Future Improvements

- Expand adversarial prompt evaluation.
- Improve detection robustness.
- Evaluate false positives across diverse datasets.
- Strengthen retrieval security.
- Improve scalability and monitoring.

## Disclaimer

This project is intended for educational, research and defensive cybersecurity purposes. No security system can guarantee complete protection against all LLM threats.
