### Saad Zafar Khan

I build LLM features for work where a wrong answer is expensive: legal filings, client data, numbers a sales team acts on. I design them to refuse rather than guess, and I test them on data they haven't seen.

<samp>Software & AI Engineer @ Innobridge · MSc Computer Science @ UCalgary (Apr 2027) · Calgary, Canada</samp><br>
<samp><a href="https://saadz-khan.github.io">saadz-khan.github.io</a> · <a href="mailto:szkhan.bee19@gmail.com">email</a> · <a href="https://www.linkedin.com/in/saadkhan-mldev/">linkedin</a></samp>

#### In production at Innobridge, a conveyancing SaaS for law firms

- **Mortgage-form extraction that refuses to guess.** A containerized Python service pre-fills BC land-title mortgage forms from lender PDF packages for 8 Canadian banks, and refuses any value no document supports. Parsing is deterministic, not an LLM, so client data stays on the host. `50 regression tests`
- **Analytics where the LLM never writes SQL.** Staff ask a question and get a chart. The model sees the schema, never a row, and returns a JSON plan that deterministic code validates and compiles (diagram below). A daily cost cap, a plan cache and a saved-report fallback keep it up when the model isn't. `21 tests, incl. hostile model output`
- **An exact repair of corrupted production data.** I traced sales calls collapsing onto one day to MySQL 5.7's implicit `ON UPDATE` timestamps plus a timezone write bug, then shipped a migration that restored the data exactly. `213 / 213 rows`
- **Client intake links that real clients use.** Hashed, expiring, rotatable tokens and encrypted autosave. `24 feature tests`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/llm-pipeline-dark.svg">
  <img alt="LLM analytics pipeline. An LLM planner sees only the question and the schema and returns a JSON plan. An allowlist validator refuses anything unknown; a compiler turns the plan into SQL with every value bound; the database runs it and the app draws a chart with a plain-language reading. A daily budget and a plan cache sit in front of the model; refused plans or model outages fall back to saved reports." src="assets/llm-pipeline-light.svg" width="100%">
</picture>

> [!NOTE]
> That code is private and belongs to my employer. I'm glad to walk through the designs, the trade-offs and what broke in an interview.

#### Research

- **ICSE-SEET 2026, first author.** *Beyond Answer Engines: LLMs as Reasoning Partners in Data Structures and Algorithms Education.* GPT-4o, Claude 3.7 Sonnet, Llama 3.2 and DeepSeek R1 solve ≥97.5% of well-known interview problems but only 34–70% of 100 novel contest problems. [paper](https://doi.org/10.1145/3786580.3786972) · [replication package](https://github.com/saadz-khan/llms-dsa-edu)
- **MSc thesis, under double-blind review.** Turns RGB-D video into independently movable 3D objects in a median 2.35 s per scan on 8 CPU cores: 2.8× faster than the GPU-assisted state of the art, with 4.9× less memory, and more accurate in 4 of 5 settings. Public tooling: [gdsam-open3dis-recorder](https://github.com/saadz-khan/gdsam-open3dis-recorder)
- **Frontiers in Physics 2024, first author.** Quantum vs classical LSTM for solar-power forecasting. [paper](https://doi.org/10.3389/fphy.2024.1439180)

#### Pilot, not merged

- **Template induction for legal letters.** An LLM learns letter templates from a few anonymized examples: 82.7% exact on 98 held-out letters, against 73.5% without a reference template. I threw out the configuration that scored 91 / 98 after tracing its gain to answer-key leakage.

<samp>Python · TypeScript · PHP · SQL — FastAPI · Laravel · Next.js / React — MySQL · Redis · Celery — Docker · GitHub Actions — PyTorch</samp>

<sub>Open to Software Engineer, Applied AI and Forward Deployed Engineer roles in Canada from spring 2027. Résumé on request.</sub>
