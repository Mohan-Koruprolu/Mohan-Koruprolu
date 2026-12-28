# Applied AI systems — engineering roadmap and validation

This document records implemented capabilities, reproducible checks and outstanding engineering work across RetailIQ, SentinelAI and DDPM Lab. The implementations were developed with AI assistance.

| Capability | Evidence | Remaining work |
|---|---|---|
| Python, SQL, data engineering | RetailIQ PostgreSQL warehouse and Olist public-data CI | Broader ETL scale, data quality and lineage |
| RAG/vector databases | pgvector HNSW index, persisted chunks/model IDs, hybrid ranking in both projects | Neural embedding model verification and independent labeled retrieval evaluation |
| LangGraph/LangChain | Actual typed tools, graph transitions, bounded retries and isolated memory checkpoints | Durable resume, autonomous open-ended planning and production orchestration |
| Agent memory | PostgreSQL knowledge and confirmed incident history | Retention, access control, persistent graph state |
| Full-stack API | FastAPI, bearer token, API tests and Streamlit client | TLS, multi-tenant identity, rate limits and complete browser/load test |
| Containers and monitoring | Compose config, Prometheus metrics, Grafana provisioning and OTLP instrumentation | End-to-end container/collector run and load benchmarks |
| AWS | Bedrock Converse adapter, S3 importer, private ECS CloudFormation guide | Authorized cloud account, live deployment, IAM/TLS and cost verification |
| ML training/model serving | DDPM Lab training, held-out MSE and checkpoint API CI | Larger dataset, image model, serving SLOs |
| Real-world data | Olist aggregate verification; Loghub no-metrics abstention smoke | Ground-truth RCA and retrieval labels; real paired telemetry |
| Governance | Bounded tools, read-only transactions, confirmation and abstention | Threat model, external auth, tenant isolation, security audit |

## Reproduction and design review

1. Re-run local Compose and inspect the API execution trace, SQL and returned source IDs.
2. Compare embedding similarity and lexical rank fusion on labeled queries to measure retrieval recall.
3. Inject a transient tool failure and show bounded retry; explain why the graph does not resume across process restarts.
4. Reproduce a database bottleneck, competing hypotheses and a no-metrics case; verify abstention behavior.
5. Train the DDPM lab and inspect forward noising, timestep conditioning, MSE and reverse sampling.
6. Review AWS template, runtime-vs-migration identities, private networking, model authorization and estimated costs before any deployment.

## Evidence links

- [RetailIQ platform guide](https://github.com/Mohan-Koruprolu/Machine-Learning/blob/main/retailiq/PLATFORM.md)
- [SentinelAI platform guide](https://github.com/Mohan-Koruprolu/incident-intelligence/blob/main/sentinelai/PLATFORM.md)
- [DDPM training and serving lab](https://github.com/Mohan-Koruprolu/Machine-Learning/tree/main/ddpm-lab)
- [RetailIQ integration CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52279080344)
- [SentinelAI integration CI](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52279087405)
- [Olist public data CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278583471)
- [Public Linux log smoke CI](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52278589484)
- [PyTorch training and serving CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278535172)

No proprietary data or internal code is required. Paid AWS resources and live external model inference have not been used in the recorded checks.
