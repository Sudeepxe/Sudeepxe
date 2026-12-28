<div align="center">

# Hi, I'm Sudeep Chakravarty 👋

**MSc Computer Science (Data Science) Student · Transitioning into AI/ML Engineering**

[Projects](#projects) · [Currently learning](#currently-learning) · [Tech and tools](#tech-and-tools) · [Goals](#goals) · [Connect](#lets-connect)

<img src="assets/hero.png" alt="Sudeep Chakravarty, MSc student moving into AI/ML engineering. Four projects and the question behind each. TriageBench: when is a fine-tuned LLM worth it? Sentinel-RAG: why did the RAG system fail? NeuralRoute: which model should answer? Aether AI Workspace: where did this answer come from?" width="1000">

</div>

I'm an MSc student in Advanced Computer Science with Data Science (UK, Jan 2026 intake), building toward a career as an AI/ML Engineer. I bring a background in project management and Agile delivery, and I'm now deliberately building the technical foundation - math, statistics, Python, and machine learning - to move into applied ML work.

I'm early in this transition and I'm being upfront about it: this profile tracks what I'm actually learning, not a finished skill set.

## Projects

Each project starts from one question. Its README gives the measured results, and also says what was simulated, what was never tested and what didn't work. Each live demo is a light version that runs in your browser, with no account needed.

### <img src="assets/triagebench.svg" alt="" width="28" align="top"> [TriageBench](https://github.com/Sudeepxe/TriageBench)

**When is a fine-tuned LLM worth it for issue routing?**

A benchmark of five approaches, from TF-IDF to a QLoRA fine-tune, on 122,496 real Eclipse Platform issues. It also tests each one on issues filed after the training period.

- **Finding:** averaged over components, TF-IDF, DistilBERT and QLoRA are too close to separate (macro-F1 0.61 to 0.63, overlapping intervals), while median latency runs from 0.21 ms to 218 ms. All three lose 0.15 to 0.20 on the later issues.
- **Limits:** one laptop, one issue tracker, and no comparison with a frontier API.
- **Built with:** Python, scikit-learn, PyTorch, Hugging Face Transformers, MLX

[Results](https://github.com/Sudeepxe/TriageBench#results-and-benchmarks) · [Architecture](https://github.com/Sudeepxe/TriageBench#system-architecture) · [Limitations](https://github.com/Sudeepxe/TriageBench#limitations) · [**Live demo**](https://sudeepxe12-triagebench.static.hf.space)

### <img src="assets/sentinel-rag.svg" alt="" width="28" align="top"> [Sentinel-RAG](https://github.com/Sudeepxe/sentinel-rag)

**Why does a RAG system fail, and did the fix work?**

A toolkit that measures retrieval, citations and refusals separately, diagnoses each failure, attacks the pipeline with poisoned documents, and accepts a repair only after a controlled experiment.

- **Finding:** perfect retrieval did not mean good behaviour. The baseline reaches a recall@5 of 1.00, yet answers 4 of the 6 questions it should refuse. Only 1 of 7 proposed repairs passed the acceptance test.
- **Limits:** 53 synthetic questions and an offline generator that copies sentences. No real LLM has been evaluated.
- **Built with:** Python, BM25, NumPy, Pydantic, FastAPI, Typer

[Results](https://github.com/Sudeepxe/sentinel-rag#results-and-benchmarks) · [Architecture](https://github.com/Sudeepxe/sentinel-rag#system-architecture) · [Limitations](https://github.com/Sudeepxe/sentinel-rag#limitations) · [**Live demo**](https://sudeepxe12-sentinel-rag.static.hf.space)

### <img src="assets/neuralroute.svg" alt="" width="28" align="top"> [NeuralRoute](https://github.com/Sudeepxe/neuralroute)

**Which model should answer this request?**

A router that predicts how well each candidate model would handle a request, weighs that against cost, latency and failure risk, and explains its choice.

- **Finding:** in simulation, mean quality is 0.776 against 0.661 for fixed rules, at 1.9 times the cost. Always using the strongest model scores 0.805, and NeuralRoute costs 25% less than that.
- **Limits:** the models, prices and quality scores are all simulated. No real language model has been routed.
- **Built with:** Python, scikit-learn, FastAPI, Prometheus client, Docker

[Results](https://github.com/Sudeepxe/neuralroute#results-and-benchmarks) · [Architecture](https://github.com/Sudeepxe/neuralroute#system-architecture) · [Limitations](https://github.com/Sudeepxe/neuralroute#limitations) · [**Live demo**](https://sudeepxe12-neuralroute.static.hf.space)

### <img src="assets/aether-ai-workspace.svg" alt="" width="28" align="top"> [Aether AI Workspace](https://github.com/Sudeepxe/aether-ai-workspace)

**Where did this answer come from?**

A multi-tenant workspace for asking questions of private documents. It cites the passages it retrieved, refuses when it finds nothing relevant, and keeps tenants apart inside the database.

- **Finding:** all 20 basic test cases were cited or refused correctly. On a harder 53-question set, search found 59.5% of the relevant passages, and the first refusal check stopped none of 10 near-topic trick questions.
- **Limits:** tested with a local embedder that matches words, not meaning. Faithfulness has not been measured.
- **Built with:** Python, FastAPI, PostgreSQL with pgvector, Redis, React, TypeScript, Docker

[Results](https://github.com/Sudeepxe/aether-ai-workspace#results-and-benchmarks) · [Architecture](https://github.com/Sudeepxe/aether-ai-workspace#system-architecture) · [Limitations](https://github.com/Sudeepxe/aether-ai-workspace#limitations) · [**Live demo**](https://sudeepxe12-aether-ai-workspace.static.hf.space)

## Currently Learning

- Python for data analysis and machine learning (NumPy, Pandas, scikit-learn fundamentals)
- Statistics and linear algebra foundations for ML
- SQL for data querying and analysis
- Core ML concepts: supervised learning, model evaluation, feature engineering

## Tech and Tools

- Languages: Python, SQL
- Data and Analysis: Pandas, NumPy, Excel, Power BI
- ML Fundamentals: scikit-learn (learning), statistics
- Project and Delivery background: Jira, Trello, Confluence, Agile/Scrum

The tools behind each project are listed with it above.

## Goals

- Short-term: Build a solid ML foundation through my MSc and hands-on projects; land an entry-level AI/ML Engineer or Applied ML role.
- Long-term: Combine my technical and project-delivery background to lead applied AI initiatives, and eventually build something of my own.

## Let's Connect

- LinkedIn: https://www.linkedin.com/in/sudeep-chakravarty-51142422b
- Email: sudeepc380@gmail.com

*"Success doesn't come from what you do occasionally, it comes from what you do consistently."*
