# Hi, I'm Ibrahim 


Open to  in **Software Engineering, Backend/Full-Stack, AI/ML, Data Engineering, and Linux/Systems**.

- **Email:** `tizx2tr3ip@gmail.com`
- **LinkedIn:** (https://www.linkedin.com/in/%D8%A7%D8%A8%D8%B1%D8%A7%D9%87%D9%8A%D9%85-%D8%A7%D9%84%D8%A8%D9%84%D9%88%D8%B4%D9%8A-2b1043396/)

---

## Featured Open-Source Projects

| Project | Focus | Stack | Measured Highlights |
| :--- | :--- | :--- | :--- |
| **[LLMGate](https://github.com/duneborn/llmgate)** | Cost-Aware ML LLM Router, Semantic Cache & Control Plane | Python, FastAPI, React 19, TypeScript, SQLite WAL, Redis, Docker | 1.41 ms CPU router (`0.9657` ROC-AUC on 8k prompts), ~50% est. cost savings, 47.5% offload on live Ollama while keeping 100% GSM8K accuracy |
| **[HealPipe](https://github.com/duneborn/healpipe)** | Self-Healing Streaming Medallion ETL Lakehouse | Python, Apache Airflow 3.0, PyArrow Parquet, DuckDB, Pydantic v2 | 653,900 real Yelp rows streamed at 2,654 rows/s in flat ~577 MB RAM; 4.89 ms DuckDB pruned OLAP scans; 100% DLQ fault recall |
| **[PrefLab](https://github.com/duneborn/preflab)** | RLHF / DPO Dataset Auditing & MinHash LSH Deduplication | Python, NumPy, SciPy, scikit-learn, PyArrow Parquet | Audited 173,659 preference pairs (HH-RLHF & Orca-DPO); removed 681 near-duplicate clusters in O(N) time with zero cross-split leakage |
| **[RAGCheck](https://github.com/duneborn/ragcheck)** | Hybrid Retrieval & Claim-Level Faithfulness Workbench | Python, React 19, TypeScript, Okapi BM25, Ollama | Benchmarked on 1,204 SQuAD v2 passages & 2,000 queries (`92.9%` Recall@5, `0.8745` NDCG@10 at 12.53 ms p50) |
| **[CDCStream](https://github.com/duneborn/cdcstream)** | Real-Time Change Data Capture & WebSocket Control Plane | PostgreSQL 16 WAL, Debezium, Kafka KRaft, Python, WebSockets, Docker | Idempotent LSN-watermark consumer, Dead-Letter Topic isolation, SHA-256 replica consistency verifier |

---

## Open-Source Contributions

- [**IkarusAILabs/SafeAI #707**](https://github.com/IkarusAILabs/SafeAI/pull/707) — Added ClickHouse sync/async/module-level client attribution (`databases: write`) in `tool_bodies.py` + 5 unit tests *(MERGED)*.
- [**cubrid-lab/pycubrid #1474**](https://github.com/cubrid-lab/pycubrid/pull/1474) — Added all 4 time zone types to the `DATETIME` Type Objects row across EN/KO API docs & `llms-full.txt` *(MERGED)*.
- [**IkarusAILabs/SafeAI #697**](https://github.com/IkarusAILabs/SafeAI/pull/697) — Added zero-dependency JSONC comment & trailing-comma parsing in `MCPAnalyzer._parse_config()` + unit tests *(MERGED)*.
- [**cubrid-lab/pycubrid #1465**](https://github.com/cubrid-lab/pycubrid/pull/1465) — Documented `nextset()` raising `NotSupportedError` across English/Korean API/PRD docs & `llms-full.txt` *(MERGED)*.
- [**cubrid-lab/pycubrid #1464**](https://github.com/cubrid-lab/pycubrid/pull/1464) — Clarified `fetchone()` raises `InterfaceError` after non-SELECT across English/Korean troubleshooting docs & `llms-full.txt` *(MERGED)*.
- [**AOSSIE-Org/Gitcord-GithubDiscordBot #440**](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot/pull/440) — Normalized naive datetime inputs in `format_relative_time` *(MERGED)*.
- [**cubrid-lab/pycubrid #1456**](https://github.com/cubrid-lab/pycubrid/pull/1456) — Fixed failing `DBAPIType` assertion in English/Korean docs & `llms-full.txt` *(MERGED)*.
- [**cubrid-lab/pycubrid #1452**](https://github.com/cubrid-lab/pycubrid/pull/1452) — Surfaced child subprocess stderr on benchmark script failure + offline regression tests *(MERGED)*.
- [**cubrid-lab/pycubrid #1451**](https://github.com/cubrid-lab/pycubrid/pull/1451) — Added positive-integer `--rows` validation + 2 offline pytest suites for measurement scripts *(MERGED)*.
- **[cubrid-lab/pycubrid#1413](https://github.com/cubrid-lab/pycubrid/pull/1413) (Merged):** Added shared pre-broker LOB type validation in `Lob.create()` & `Connection.create_lob()` before network I/O (38 tests, `ruff`, `mypy` & CI pass).
- **[OpenAgentHQ/openagent-eval#694](https://github.com/OpenAgentHQ/openagent-eval/pull/694) (Merged):** Replaced flaky wall-clock concurrency test with deterministic `threading.Barrier` synchronization check in `test_agent_pipeline.py`.
- **[vprusso/toqito#2353](https://github.com/vprusso/toqito/pull/2353) (Merged):** Added parametrized regression coverage for non-Alice/Bob single-symbol indexing in `_word_to_p_cg_index`, passing Codecov & CI.
- **[OpenAgentHQ/openagent-eval#549](https://github.com/OpenAgentHQ/openagent-eval/pull/549) (Merged):** Updated Gemini LLM provider docstring examples to call `generate_with_usage()` matching `LLMResponse`, added changelog fragment, and passed Python 3.11/3.12 CI.
- **[XMCesari/drawpyo#194](https://github.com/XMCesari/drawpyo/pull/194) (Merged):** Fixed a macOS POSIX path-handling test failure (`NotADirectoryError` on trailing slash) in `tests/file_test.py` while preserving file-integrity assertions and passing `black` & CI checks.

---

## Core Tech Stack

- **Languages:** Python, TypeScript, JavaScript, SQL, HTML5, CSS3
- **Web & Backend:** FastAPI, React, REST APIs, Server-Sent Events (SSE), WebSockets, PostgreSQL, SQLite, Redis, Pydantic
- **AI, ML & Data:** scikit-learn, PyTorch, TensorFlow/Keras, HuggingFace Datasets, NumPy, Pandas, SciPy, Ollama, DuckDB, PyArrow/Parquet, Apache Airflow
- **Tools & Infra:** Git, GitHub Actions (CI/CD), Pytest, Docker, Linux

- [**Arabic-RAG-Bench**](https://github.com/duneborn/arabic-rag-bench) — Reproducible Arabic + English RAG retrieval & groundedness benchmark (noisy-Arabic MRR **0.2259 → 1.0000**, Hybrid RRF **0.9861 MRR / 96.3% Recall@3**, green Python 3.11/3.12 CI).
