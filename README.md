<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.png">
  <img src="assets/hero.png" alt="Sudeep Chakravarty. AI/ML and Software Engineering: machine learning, RAG systems and AI infrastructure. MSc Advanced Computer Science with Data Science, University of Strathclyde. Projects: TriageBench, Aether AI Workspace, Sentinel-RAG and NeuralRoute." width="1000">
</picture>

# Sudeep Chakravarty

**MSc Advanced Computer Science with Data Science · Machine learning, RAG systems and AI infrastructure**

Open to entry-level AI/ML, software engineering and data science roles

[Projects](#featured-projects) · [Skills](#technical-skills) · [Education](#education) · [Contact](#contact) · [LinkedIn](https://www.linkedin.com/in/sudeep-chakravarty/)

</div>

## About

I'm an MSc student at the University of Strathclyde. I build machine learning and retrieval-augmented generation (RAG) systems, then test where they break.

The problems that interest me most are practical ones: when a fine-tuned model is worth its cost, why a RAG system gives a wrong answer, how to choose between models on quality, price and latency, and how to keep one customer's data separate from another's.

I'm looking for an entry-level role in AI/ML engineering, machine learning, AI application development, software engineering, data science or RAG infrastructure. I also bring a background in project management and Agile delivery.

## Featured projects

These are personal projects, not commercial deployments. Each README reports measured results along with what was simulated or never tested. The live demos run in your browser and need no account.

### <img src="assets/triagebench.svg" alt="" width="28" align="top"> [TriageBench](https://github.com/Sudeepxe/TriageBench)

<a href="https://github.com/Sudeepxe/TriageBench"><img src="assets/preview-triagebench.png" alt="TriageBench results: macro-F1 and median latency for five approaches to routing issues" width="400" align="right"></a>

**Machine learning benchmark**

Compares TF-IDF, DistilBERT, two prompting styles and a QLoRA fine-tune at routing 122,496 real Eclipse issues to the right component. It also tests them on issues filed years after the training data.

**Result:** averaged over components, the three trained models are too close to separate (macro-F1 0.61 to 0.63), while median latency runs from 0.21 ms to 218 ms.

**Stack:** Python, scikit-learn, PyTorch, Hugging Face Transformers, MLX

**[Live demo](https://sudeepxe12-triagebench.static.hf.space)** · **[Code](https://github.com/Sudeepxe/TriageBench)** · [Results](https://github.com/Sudeepxe/TriageBench#results-and-benchmarks)

<sub>The demo runs the TF-IDF model live. Results for the larger models are stored.</sub>

<br clear="both">

### <img src="assets/aether-ai-workspace.svg" alt="" width="28" align="top"> [Aether AI Workspace](https://github.com/Sudeepxe/aether-ai-workspace)

<a href="https://github.com/Sudeepxe/aether-ai-workspace"><img src="assets/preview-aether-ai-workspace.png" alt="Aether refusing a question before a policy is uploaded, then answering it with the source named" width="400" align="right"></a>

**Full-stack RAG application**

A multi-tenant workspace for asking questions of private documents. It cites the passages it retrieved, refuses when it finds nothing relevant, and separates tenants with PostgreSQL row-level security.

**Result:** all 20 basic test cases were cited or refused correctly. On a harder set, search found 59.5% of the relevant passages, using a local embedder that matches words rather than meaning.

**Stack:** Python, FastAPI, PostgreSQL with pgvector, Redis, React, TypeScript, Docker

**[Live demo](https://sudeepxe12-aether-ai-workspace.static.hf.space)** · **[Code](https://github.com/Sudeepxe/aether-ai-workspace)** · [Results](https://github.com/Sudeepxe/aether-ai-workspace#results-and-benchmarks)

<sub>The demo is a light version of the document search, with no language model. The full application runs locally and is not hosted.</sub>

<br clear="both">

### <img src="assets/sentinel-rag.svg" alt="" width="28" align="top"> [Sentinel-RAG](https://github.com/Sudeepxe/sentinel-rag)

<a href="https://github.com/Sudeepxe/sentinel-rag"><img src="assets/preview-sentinel-rag.png" alt="Sentinel-RAG baseline: perfect recall, but 7 of 53 answer-or-refuse decisions are wrong" width="400" align="right"></a>

**RAG evaluation and security testing**

Scores retrieval, citations and refusals separately, diagnoses each failure, attacks the pipeline with poisoned documents, and accepts a fix only after a controlled experiment.

**Result:** the baseline has perfect recall@5, yet answers 4 of the 6 questions it should refuse. Only 1 of 7 proposed repairs passed the acceptance test.

**Stack:** Python, BM25, NumPy, Pydantic, FastAPI, Typer

**[Live demo](https://sudeepxe12-sentinel-rag.static.hf.space)** · **[Code](https://github.com/Sudeepxe/sentinel-rag)** · [Results](https://github.com/Sudeepxe/sentinel-rag#results-and-benchmarks)

<sub>The demo runs the pipeline live on invented documents. Answers are copied from the text, and no LLM has been evaluated.</sub>

<br clear="both">

### <img src="assets/neuralroute.svg" alt="" width="28" align="top"> [NeuralRoute](https://github.com/Sudeepxe/neuralroute)

<a href="https://github.com/Sudeepxe/neuralroute"><img src="assets/preview-neuralroute.png" alt="NeuralRoute sending three requests to three different simulated models" width="400" align="right"></a>

**ML-based model routing**

Predicts how well each candidate model would handle a request, weighs that against cost, latency and failure risk, and explains its choice. Timeouts, retries and circuit breakers handle failing models.

**Result:** in simulation, mean quality is 0.776 against 0.661 for fixed rules, at 1.9 times the cost. Always using the strongest model scores 0.805, and NeuralRoute costs 25% less than that.

**Stack:** Python, scikit-learn, pandas, FastAPI, Prometheus client, Docker

**[Live demo](https://sudeepxe12-neuralroute.static.hf.space)** · **[Code](https://github.com/Sudeepxe/neuralroute)** · [Results](https://github.com/Sudeepxe/neuralroute#results-and-benchmarks)

<sub>The demo runs the trained router live. The models it chooses between are simulated, with no real provider connected.</sub>

<br clear="both">

## Technical skills

Everything in this table is used in a public repository on this profile.

| Area | Technologies |
|---|---|
| **Programming languages** | Python, TypeScript, JavaScript, SQL, R |
| **Machine learning and AI** | scikit-learn, PyTorch, Hugging Face Transformers, MLX, QLoRA fine-tuning, pandas, NumPy, RAG, BM25 and hybrid search, model evaluation |
| **Backend development** | FastAPI, Pydantic, asyncpg, Alembic, Redis Streams, server-sent events, Typer |
| **Frontend development** | React, Vite, Tailwind CSS, TanStack Query, Zustand |
| **Databases and storage** | PostgreSQL, pgvector, Redis, MinIO, MySQL |
| **DevOps and infrastructure** | Docker, Docker Compose, GitHub Actions, OpenTelemetry, Prometheus, Grafana |
| **Development tools** | Git, uv, pytest, Hypothesis, Ruff, mypy, Vitest, Playwright, CodeQL, Trivy |

I have also used Excel, Power BI, Jira, Confluence and Trello outside these repositories.

## Education

**MSc Advanced Computer Science with Data Science**<br>
University of Strathclyde, United Kingdom<br>
Expected completion: January 2027

Selected coursework:

- [Portfolio optimisation with genetic algorithms](https://github.com/Sudeepxe/portfolio-optimization-ga): balancing risk and return, in R
- [Spotify popularity and genre prediction](https://github.com/Sudeepxe/spotify-ml-project): regression and classification with scikit-learn (group project)
- [Biscuit factory data modelling](https://github.com/Sudeepxe/distributed-information-systems-biscuit-factory): one business modelled in SQL, XML and an OWL ontology (group project)

## GitHub activity

Automated checks on the main branch, live from GitHub Actions:

| Project | Checks |
|---|---|
| TriageBench | [![TriageBench CI status](https://github.com/Sudeepxe/TriageBench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sudeepxe/TriageBench/actions/workflows/ci.yml) |
| Aether AI Workspace | [![Aether CI status](https://github.com/Sudeepxe/aether-ai-workspace/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sudeepxe/aether-ai-workspace/actions/workflows/ci.yml) |
| Sentinel-RAG | [![Sentinel-RAG PR checks status](https://github.com/Sudeepxe/sentinel-rag/actions/workflows/pr.yml/badge.svg?branch=main)](https://github.com/Sudeepxe/sentinel-rag/actions/workflows/pr.yml) |
| NeuralRoute | [![NeuralRoute CI status](https://github.com/Sudeepxe/neuralroute/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sudeepxe/neuralroute/actions/workflows/ci.yml) |

GitHub's own contribution graph is further down this profile, and every project is under [Repositories](https://github.com/Sudeepxe?tab=repositories).

## Contact

- **LinkedIn:** [linkedin.com/in/sudeep-chakravarty](https://www.linkedin.com/in/sudeep-chakravarty/)
- **Email:** [sudeepc380@gmail.com](mailto:sudeepc380@gmail.com)
- **GitHub:** [github.com/Sudeepxe](https://github.com/Sudeepxe)
