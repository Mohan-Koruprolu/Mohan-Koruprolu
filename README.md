# Mohan Koruprolu

**Software & Systems Engineering · Applied AI · Infrastructure Reliability**

Bengaluru, India | B.Tech, Computer Science & Engineering, NIT Andhra Pradesh

I work on Linux-based compute infrastructure at Synopsys, focusing on production troubleshooting, operational automation, incident response and observability. My public projects explore evidence-driven AI applications, data systems, Linux diagnostics, and reliable infrastructure.

[LinkedIn](https://www.linkedin.com/in/mohan-koruprolu/) · [GitHub repositories](https://github.com/Mohan-Koruprolu?tab=repositories)

## Engineering documentation and learning guide

**[Open the complete portfolio learning guide](docs/portfolio-learning-guide.md)** — seven project handbooks with architecture, sequence and failure diagrams, code walkthroughs, runbooks and verification evidence.

## Featured applied AI engineering projects

| Project | Engineering focus | Reproducible evidence |
|---|---|---|
| [RetailIQ v2](https://github.com/Mohan-Koruprolu/Machine-Learning/tree/main/retailiq) | LangGraph, LangChain tools, governed SQL analytics, persistent pgvector retrieval, FastAPI, observability | [Platform integration](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52279080344) · [Olist real-data import and aggregate check](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278583471) |
| [SentinelAI v2](https://github.com/Mohan-Koruprolu/incident-intelligence/tree/main/sentinelai) | Multi-evidence graph, PostgreSQL incident memory, runbook retrieval, approval, abstention | [Platform integration](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52279087405) · [Public Linux log abstention check](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52278589484) |
| [DDPM Lab](https://github.com/Mohan-Koruprolu/Machine-Learning/tree/main/ddpm-lab) | PyTorch noise-prediction training, held-out evaluation, checkpoint and bounded inference API | [CPU training and serving CI](https://github.com/Mohan-Koruprolu/Machine-Learning/actions/runs/52278535172) |

The AI platforms provide offline deterministic baselines and optional local/Bedrock model adapters. AWS templates are deployment references, not live cloud deployments. Public dataset smoke tests are not proof of independent semantic retrieval or RCA accuracy.

**[Applied AI engineering roadmap and validation status](docs/applied-ai-gap-tracker.md)**

## Featured systems engineering projects

| Project | Engineering focus | Evidence |
|---|---|---|
| [LinuxRx](https://github.com/Mohan-Koruprolu/linuxrx) | Linux memory, CPU, storage and network telemetry; C memory defects; eBPF | [Valgrind](https://github.com/Mohan-Koruprolu/linuxrx/actions/runs/52085007683) · [eBPF](https://github.com/Mohan-Koruprolu/linuxrx/actions/runs/52087616163) |
| [Ubuntu Infrastructure Failure Lab](https://github.com/Mohan-Koruprolu/ubuntu-infrastructure-failure-lab) | DNS/TCP diagnostics, Kubernetes endpoint failure and recovery | [Regression investigation and successful cluster rerun](https://github.com/Mohan-Koruprolu/ubuntu-infrastructure-failure-lab/actions/runs/52087280307) |
| [Production Platform Engineering](https://github.com/Mohan-Koruprolu/production-platform-engineering) | Non-root container, Kubernetes rollout/readiness, Terraform configuration | [Docker](https://github.com/Mohan-Koruprolu/production-platform-engineering/actions/runs/52084982529) · [Kubernetes](https://github.com/Mohan-Koruprolu/production-platform-engineering/actions/runs/52084982523) · [Terraform apply/destroy](https://github.com/Mohan-Koruprolu/production-platform-engineering/actions/runs/52087629603) |
| [Incident Intelligence](https://github.com/Mohan-Koruprolu/incident-intelligence) | Alertmanager HTTP ingestion, SQLite deduplication, event correlation and quantitative evaluation | [Synthetic benchmark: 100,000 events](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52084953674) |
| [Distributed Storage Lab](https://github.com/Mohan-Koruprolu/distributed-storage-lab) | Replica availability, checksum recovery and Ceph evidence collection | [Local tests passed](https://github.com/Mohan-Koruprolu/distributed-storage-lab/actions/runs/52087621872) · [MicroCeph investigation: incomplete](https://github.com/Mohan-Koruprolu/distributed-storage-lab/actions/runs/52087621862) |
| [Ubuntu Upstream Engineering](https://github.com/Mohan-Koruprolu/ubuntu-upstream-engineering) | Historical bug reproduction, patch regression tests and synthetic Debian packaging | [Upstream compatibility reproduction](https://github.com/Mohan-Koruprolu/ubuntu-upstream-engineering/actions/runs/52087625762) · [Debian lab](https://github.com/Mohan-Koruprolu/ubuntu-upstream-engineering/actions/runs/52087625845) |
| [Linux Process Inspector](https://github.com/Mohan-Koruprolu/linux-process-inspector) | Process states, resource usage, filesystem capacity and permission auditing | [Documentation and source](https://github.com/Mohan-Koruprolu/linux-process-inspector) |

## Engineering case studies

- **Kubernetes:** A null EndpointSlice field caused the failure-lab parser to crash during an outage. A targeted parser correction and regression coverage were followed by a successful cluster rerun. [Investigation](https://github.com/Mohan-Koruprolu/ubuntu-infrastructure-failure-lab#actual-engineering-incident-null-endpointslice)
- **Linux:** A bounded C allocation defect was detected through Valgrind; the corrected implementation was checked in CI. A separate eBPF workflow captured scheduler events.
- **Software maintenance:** A published Typer/Click compatibility regression was reproduced against affected and corrected releases in isolated Python environments. Original upstream fixes are credited to their maintainers.

## Technical toolkit

| Area | Tools |
|---|---|
| Systems | Linux/Unix, process and memory diagnostics, filesystems, TCP/IP, iptables |
| Programming | Python, Bash, C, C++, SQL |
| Reliability | Incident triage, RCA, Prometheus, Grafana, automation |
| Infrastructure | Docker, Kubernetes, KVM/QEMU, Terraform labs |
| Engineering tools | Git, Jenkins, SaltStack, GDB, Valgrind |
| Applied AI projects | LangGraph, LangChain, FastAPI, PostgreSQL/pgvector, PyTorch |

## Evidence and scope

The public labs are developed with AI assistance. Linked CI runs and experiment notes distinguish observed results from planned work, simulations and synthetic benchmarks. They are not claims of production deployment, independently authored upstream fixes or maintainer acceptance.

My engineering interests span applied AI, data platforms, Linux systems, and infrastructure reliability.
