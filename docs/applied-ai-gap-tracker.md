# Applied AI portfolio: evidence and remaining gaps

This tracker concerns the software/applied AI portfolio and not an official hiring score. Personal projects do not substitute for professional experience. All three implementations are AI-assisted; independently run, review and extend before claiming authorship or expertise.

| Requirement | Evidence | Remaining work |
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
| Professional applied AI experience | Resume describes multi-agent RCA framework at Synopsys | Verify scope, actual individual contribution, dates, architecture and measured impact; do not fabricate |
| Standalone projects | Isolated directories with READMEs, featured profile links | Create separate repos and pin manually if desired |

## Interview readiness

1. Re-run local Compose and inspect the API execution trace, SQL and returned source IDs.
2. Explain why an embedding index and lexical rank fusion are complementary, and what would be needed to measure retrieval recall.
3. Inject a transient tool failure and show bounded retry; explain why the graph does not resume across process restarts.
4. Walk through a database bottleneck, competing hypotheses and a no-metrics case; explain why the system abstains.
5. Train the DDPM lab and explain forward noising, timestep conditioning, MSE and reverse sampling.
6. Review AWS template, runtime-vs-migration identities, private networking, model authorization and estimated costs before any deployment.

## Evidence links

- [RetailIQ platform guide](https://github.com/Mohan-Koruprolu/Machine-Learning/blob/main/retailiq/PLATFORM.md)
- [SentinelAI platform guide](https://github.com/Mohan-Koruprolu/incident-intelligence/blob/main/sentinelai/PLATFORM.md)
- [DDPM training and serving lab](https://github.com/Mohan-Koruprolu/Machine-Learning/tree/main/ddpm-lab)
- [RetailIQ integration CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278773912)
- [SentinelAI integration CI](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52278781216)
- [Olist public data CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278583471)
- [Public Linux log smoke CI](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52278589484)
- [PyTorch training and serving CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278535172)

No employer data, internal code, paid AWS resources, live external model call or claims of Apple affiliation are involved.
