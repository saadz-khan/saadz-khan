### Saad Zafar Khan

I take software from the first customer conversation to production, and keep it correct after. Where input is messy or a model can be wrong, my systems refuse rather than guess.

<samp>Software & AI Engineer @ Innobridge, a legal-tech SaaS · MSc Computer Science @ UCalgary (Apr 2027) · Calgary, Canada</samp><br>
<samp>Since 2021: 30+ contract clients · AI engineer at POIETO, a generative-media startup · research intern at York University</samp><br>
<samp><a href="https://saadz-khan.github.io">saadz-khan.github.io</a> · <a href="mailto:szkhan.bee19@gmail.com">email</a> · <a href="https://www.linkedin.com/in/saadkhan-mldev/">linkedin</a></samp>

#### Backend and data

- **Mortgage-form extraction that refuses to guess** · *Innobridge, in production.* A containerized Python service pre-fills BC land-title mortgage forms from the PDFs of 8 Canadian banks and refuses any value no document supports. I chose deterministic parsing over an LLM so client data stays on the host. `50 regression tests`
- **Exact repair of corrupted production data** · *Innobridge, in production.* I traced 230+ sales calls landing on one day to MySQL 5.7's hidden `ON UPDATE CURRENT_TIMESTAMP` plus a time-zone write bug. My migration restored each row from its history record. `213 / 213 rows`
- **Async generation API** · *Excel With Grant, contract.* FastAPI with Celery jobs on Redis, S3 delivery, JWT auth and per-IP rate limits. `8 tests`
- **Object-aware 3D scenes, 2.8× faster on CPU** · *MSc thesis, under review.* It re-scores only the objects each decision affects: a median 2.35 s per scan on 8 CPU cores, with 4.9× less memory than the GPU-assisted state of the art. [public tooling](https://github.com/saadz-khan/gdsam-open3dis-recorder)

#### Applied AI and evaluation

- **Analytics where the LLM never writes SQL** · *Innobridge, in production.* The model sees the schema, never a row, and returns a JSON plan that deterministic code validates and compiles (diagram below). A daily cost cap, a plan cache and a saved-report fallback keep it up when the model isn't. `21 tests, incl. hostile model output`
- **Template induction, and the 91 / 98 score I threw out** · *Innobridge, pilot.* 82.7% exact on 98 held-out legal letters, against 73.5% without a reference template. I traced the configuration that scored 91 / 98 to answer-key leakage.
- **ICSE-SEET 2026, first author.** Four LLMs solve ≥97.5% of well-known interview problems but only 34–70% of 100 problems released after their training cutoffs. [paper](https://doi.org/10.1145/3786580.3786972) · [replication package](https://github.com/saadz-khan/llms-dsa-edu)
- **Federated learning and encrypted inference** · *York University, 2022.* Federated averaging from scratch, and CKKS-encrypted CNN inference at 97.5% accuracy vs 97.8% in plaintext. [notebooks](https://github.com/saadz-khan/federated-learning)
- **Frontiers in Physics 2024, first author.** Quantum vs classical LSTM for solar-power forecasting. [paper](https://doi.org/10.3389/fphy.2024.1439180)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/llm-pipeline-dark.svg">
  <img alt="LLM analytics pipeline. An LLM planner sees only the question and the schema and returns a JSON plan. An allowlist validator refuses anything unknown; a compiler turns the plan into SQL with every value bound; the database runs it and the app draws a chart with a plain-language reading. A daily budget and a plan cache sit in front of the model; refused plans or model outages fall back to saved reports." src="assets/llm-pipeline-light.svg" width="100%">
</picture>

#### Working with customers

- **Law firms, at Innobridge.** I demo new features to the firms, onboard and train their staff, gather requirements and support them. I shipped self-serve intake links that their clients use, and took our sales CRM from prototype to production. `intake: 24 feature tests`
- **30+ clients on Upwork, 2021–23.** I scoped, built and handed off vision, NLP, forecasting and automation projects, and reached Top Rated Plus.
- **POIETO, 2023–24.** I built generative image and video pipelines for a startup's client-facing prototypes.

> [!NOTE]
> Innobridge and client code is private. I'm glad to walk through the designs, the trade-offs and what broke in an interview.

<samp>Production: PHP / Laravel · Python · TypeScript / React / Next.js · MySQL · Docker — Contract: FastAPI · Celery · Redis · S3 — Research: PyTorch · TensorFlow · SAM — LLMs: Anthropic, Gemini and OpenAI APIs</samp><br>
<samp>Public code: <a href="https://github.com/saadz-khan/llms-dsa-edu">llms-dsa-edu</a> · <a href="https://github.com/saadz-khan/gdsam-open3dis-recorder">gdsam-open3dis-recorder</a> · <a href="https://github.com/saadz-khan/federated-learning">federated-learning</a> · <a href="https://github.com/saadz-khan/compea">compea</a></samp>

<sub>Open to Software Engineer (backend, full-stack), Forward Deployed Engineer and AI Engineer roles in Canada from spring 2027. Résumé on request.</sub>
