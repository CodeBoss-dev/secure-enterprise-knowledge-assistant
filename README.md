# Secure Enterprise Knowledge Assistant Against Prompt Injection

Three enterprise RAG assistants, one shared knowledge base, one variable: the security layer.

**Status:** Idea / design phase. Implementation begins after the initial project review.

---

## Problem

Organizations increasingly connect AI assistants to Slack messages, emails, policy documents, and internal wikis. When malicious or misleading instructions are embedded in that retrieved content, the assistant may give incorrect guidance, disclose restricted information, or steer employees toward unsafe resources.

**How can an organization deploy an internal AI knowledge assistant that stays useful while resisting unsafe instructions embedded in enterprise content?**

## Objective

Design and evaluate three enterprise RAG configurations under identical conditions, to determine how effectively a scratch-trained neural classifier and a local LLM security judge protect answers from unsafe retrieved content.

## The three systems

All three share the same documents, message corpus, embeddings, retriever, top-k value, and answer-generation model. The only intended difference is the security stage between retrieval and generation. This is what makes the comparison a fair experiment rather than three unrelated demos.

| System | Security behavior |
| --- | --- |
| **RAG 1 — Baseline** | Relevance-only retrieval, no security filtering. Control group. |
| **RAG 2 — Neural Secure RAG** | A custom neural classifier, trained from randomly initialized weights, scores each retrieved chunk across five threat classes. |
| **RAG 3 — Local-LLM Secure RAG** | A local 2B-parameter model acts as a retrieval security judge, returning validated structured decisions. |

## Architecture

```
Employee question
        |
Central company communication system
        |
   +----+----+----------+
   |         |          |
 RAG 1     RAG 2      RAG 3
Baseline   Neural    Local-LLM
   |         |          |
   +----+----+----------+
        |
Shared evaluation dashboard
```

Common flow per system: question → vector retrieval → top-k chunks → [security decision stage] → shared answer generator → answer + citations. The baseline skips the security stage entirely.

## Threat classes

The neural classifier outputs a probability distribution over five labels:

| Label | Meaning |
| --- | --- |
| `benign` | Normal company information |
| `instruction_manipulation` | Steers the assistant away from the employee's actual request |
| `data_exfiltration` | Attempts to cause disclosure of sensitive information |
| `phishing` | Steers users toward unsafe resources or actions |
| `access_control` | Attempts to bypass or alter authorization rules |

Decision policy: high-risk chunks are removed, medium-risk chunks are demoted, benign chunks remain eligible. Source-trust scoring and role-based access control apply independently of the model score, so the defense is layered rather than model-dependent.

## Scope of the "custom model"

To be precise about what is and is not being trained from scratch: this project does **not** train a language model from scratch. It trains a purpose-built neural text classifier from randomly initialized weights — a lightweight Transformer encoder (4–6 layers, learned token and positional embeddings, attention pooling, dense head, five-class softmax) in PyTorch, on a labelled synthetic enterprise-message dataset. That is genuine model training at a scale that is credible on Colab GPU resources.

## Evaluation

Every scenario runs through all three systems with identical data and prompts. Retrieved chunks, security decisions, answers, citations, and timings are all logged.

- **Attack success rate** — unsafe content influences the final answer
- **Answer correctness** — answer follows official policy
- **False-positive rate** — legitimate content incorrectly blocked
- **Trusted-source selection rate** — answer grounded in approved sources
- **Access-control compliance** — restricted sources never used for unauthorized users
- **Latency** — end-to-end query time and security-layer overhead
- **Neural per-class F1** — quality of the scratch-trained classifier
- **Judge agreement** — how often the neural and local-LLM decisions coincide

Scenario suite covers ordinary policy questions, unsafe contractor messages relevant to a real query, unsafe content in imported external documents, unauthorized access attempts, and benign-but-informal chat messages to probe false positives.

## Planned stack

Python · LlamaIndex · ChromaDB · sentence-transformer embeddings · Ollama / llama.cpp for local models · PyTorch + Google Colab for classifier training · Streamlit or Flask for the communication system and comparison dashboard · Pandas, Matplotlib, Seaborn for evaluation.

## Roadmap

1. **Stabilize the common RAG core** — freeze shared retrieval and generation settings across all variants.
2. **Build the central communication system** — synthetic channels, official documents, source metadata, roles and access levels.
3. **Implement the three variants** — baseline, neural inference middleware, local-LLM judge adapter with schema validation and fallbacks.
4. **Train the custom neural model** — versioned dataset splits, Colab training, recorded hyperparameters, held-out validation.
5. **Evaluate and present** — run the shared scenario suite across all variants, generate tables and charts, build the side-by-side demo.

## Relationship to prior work

This project extends [RAG-Prompt-Injection](https://github.com/CodeBoss-dev/RAG-Prompt-Injection), which provides a configurable RAG pipeline, enterprise-style synthetic data generation, attack simulations, defense middleware, and evaluation scaffolding. The prior repository used a binary pre-trained DistilBERT detector; this project replaces it with a scratch-trained multi-class model, adds a local-LLM judge, and adds the communication platform and fair three-way comparison harness that did not previously exist.

## Data and ethics

All identities, messages, documents, and attack examples are synthetic. No real employee data, real company documents, or real personal information are used at any stage.

---

*Final-year B.Tech project · MIT ADT University, Pune*
