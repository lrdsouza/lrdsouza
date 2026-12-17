<div align="center">

# Leonardo Rodrigues de Souza

**Senior AI Engineer** · guardrails, small specialized models and evaluation for LLM systems in production

Manaus, Brazil · remote

[LinkedIn](https://www.linkedin.com/in/leonardo-ia) · [Email](mailto:rdsouza.leonardo@gmail.com)

</div>

---

## What I do

I build the safety and governance layer around LLM products in a regulated fintech: the service that decides, on every message, whether it is on-topic, safe, free of personal data and not an attack.

My bias is toward **small models that I train and serve myself** over calling a large LLM for every decision. They are faster, cheaper, auditable, and they keep sensitive text out of third-party APIs.

- **Guardrails in the request path**: relevancy, safety, prompt injection and PII, running in parallel with explicit time budgets, fallbacks and fail-open that is always visible to the caller.
- **Fine-tuned detectors on synthetic data**: when real labeled data is scarce or too sensitive to touch (LGPD), I generate the corpus, have a panel of LLM judges label it, and measure on slices the model never saw.
- **Evaluation as engineering**: hold-outs by scope and by generator, out-of-distribution slices, calibration, and "what this number does not measure" written next to every metric.
- **AI governance data**: audit tables over LLM gateway traffic that answer who is sending what to which model, without ever persisting prompt content.

---

## Selected work

### LLM guardrails platform · Cora

Security middleware between the bank's AI products and the models they call. Four independent modules behind one async API (FastAPI), each with its own provider, timeout, retry policy and circuit breaker. A module that cannot answer never fails silently: the response says which check was skipped.

- **PII detection and masking**: GLiNER-based span detector for 55 classes of Brazilian personal data (documents, contact, address, banking, LGPD-sensitive). Retrained to handle text that is not prose, such as JSON payloads, logs and tool output, where the previous version lost recall.
- **Prompt injection and jailbreak**: DeBERTa-v3-large fine-tuned for Brazilian Portuguese. F1 0.96 on test and 0.98 on hold-out.
- **Relevancy without an LLM call**: replaced an LLM-as-judge with a 2B decision model (LoRA plus a calibrated head) that takes the assistant's scope as input, so one model serves any product without retraining. F1 0.92 on out-of-distribution scopes, with median latency around half a second in production.
- **Serving**: GPU inference endpoints that autoscale on pending requests, custom handlers, and a chain of fallbacks across providers for the modules that have one.

`Python` `FastAPI` `PyTorch` `Transformers` `GLiNER` `PEFT/LoRA` `Hugging Face Inference Endpoints` `Kubernetes` `PostgreSQL`

### AI audit and governance lakehouse · Cora

Hourly pipeline that scans LLM gateway logs for personal data and publishes governance tables: PII findings per key and per scope, model lifecycle, and the people directory behind each API key.

- **Content is never persisted.** Only counts per class, scores and a hash of the text leave the process; a contract test fails the build if that regresses.
- **Typed contracts and append-only manifests**: every partition is written from a declared schema, and previous snapshots are archived, not overwritten.
- **Built to survive**: checkpointing against node eviction, global deduplication of text fragments (87% less inference), and a client paced to the endpoint's autoscaling.

`Python` `Airflow` `Athena` `Parquet` `S3` `Glue`

### Observability for guardrails

A guardrail that fails open returns 200, so HTTP error rate says nothing. I built the signals that do: per-module "passed without analysis" counters, dependency monitors per provider, and alert messages written for whoever is on call at 3 a.m. (what happened, impact, when it fires, what to do).

`Datadog` `Grafana` `Prometheus`

### RTGen · registered software (INPI)

RAG-based technical report generation, **39x faster** than the human baseline, with 15% OpEx savings.

`LlamaIndex` `Docker` `GCP`

### Toxic language detection · 1st place, Brazilian ML Olympiad 2024

An optimized BERT that outperformed commercial LLM-based solutions on toxic language detection in Brazilian Portuguese.

`PyTorch` `BERT` `LoRA`

### NLP FinOps · Instituto de Pesquisas Eldorado

Re-engineered NLP inference pipelines, replacing managed services with distilled in-house models: **85% lower cost** while keeping accuracy above 92%.

`Kubernetes` `MLflow` `AWS`

---

## Stack

| Area | Tools |
|---|---|
| **Models and training** | PyTorch, Transformers, PEFT (LoRA/QLoRA), GLiNER, DeBERTa, BERT, small LLMs as decision models |
| **LLM systems** | Gemini, GPT, Claude, LiteLLM gateway, LangGraph, LlamaIndex, RAG, structured outputs |
| **Evaluation and data** | LLM-as-a-judge panels, synthetic data generation, hold-out and OOD design, calibration, red teaming |
| **Backend** | Python, FastAPI, asyncio, Pydantic, PostgreSQL, Redis |
| **Data** | Airflow, Athena, Parquet, S3, Glue |
| **Infra and MLOps** | Docker, Kubernetes, ArgoCD, GitHub Actions, Hugging Face Inference Endpoints, GCP, AWS |
| **Observability** | Datadog, Grafana, Prometheus, MLflow |

---

## Experience

**Cora · AI Engineer and Solutions Architect** · 2025 to present

Security and governance for Generative AI in a regulated financial environment.

- Designed the async guardrails core, with provider decoupling, per-request time budgets and fallback chains
- Trained and shipped the in-house PII, prompt injection and relevancy models, from synthetic corpus to GPU serving
- Built the LLM evaluation framework: judge panels with custom metrics for prompts, models and guardrails
- Built the audit pipeline and governance tables over LLM gateway traffic, with LGPD constraints enforced in code
- Set the observability and alerting standards for the guardrails service

**Instituto de Pesquisas Eldorado · Senior Software Analyst** · 2021 to 2025

AI solutions for global tech companies, focused on return on investment.

- Re-engineered NLP pipelines: 85% cost reduction with distilled models (92%+ accuracy)
- Created RTGen (INPI-registered): GenAI report system 39x faster than human, 15% OpEx savings
- Optimized recommendation algorithms (hybrid filtering): 3% CTR uplift
- Structured ETL/ELT pipelines and CI/CD for ML with scientific reproducibility

---

## Recognition

| Year | |
|:---:|:---|
| 2025 | **EldFlash Award**: end-to-end LLM architecture for a strategic risk metric |
| 2024 | **1st place, Brazilian Machine Learning Olympiad**: toxic language detection |
| 2024 | **Eldorado Excellence Award**: LLM automation architecture with high ROI |
| 2024 | **Registered software (INPI)**: author of RTGen |
| 2022 | **EldFlash Award**: tracking and resolution of a critical pipeline failure |
| 2021 | **M.Sc. Computer Science**, Federal University of Amazonas |
| 2019 | **B.Sc. Statistics**, Federal University of Amazonas |

---

<div align="center">

<img src="https://ghchart.rshah.org/58A6FF/lrdsouza" alt="Contribution calendar" width="80%"/>

<br/><br/>

Open to conversations about guardrails, small models in production and LLM evaluation.
FPV builder in my spare time.

</div>
