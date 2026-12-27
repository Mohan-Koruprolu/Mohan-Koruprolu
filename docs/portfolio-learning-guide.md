# Systems engineering portfolio | Study and documentation index

This guide organizes the seven featured repositories into a learning path from fundamentals to advanced systems troubleshooting. The projects are separate runnable labs, not one integrated production system. The six new labs and their handbooks are AI-assisted; verify the code, rerun the exercises and explain the decisions independently before representing them as personal expertise.

## Documentation library

| Order | Handbook | What you will learn | Demonstration |
|---:|---|---|---|
| 1 | [Linux Process Inspector](https://github.com/Mohan-Koruprolu/linux-process-inspector/blob/main/docs/engineering-handbook.md) | Processes, procfs, filesystems, links, permissions | Inspect process, explain df/du discrepancy |
| 2 | [LinuxRx](https://github.com/Mohan-Koruprolu/linuxrx/blob/main/docs/engineering-handbook.md) | Kernel counters, memory, PSI, CPU, disk, network, Valgrind, eBPF | Run CLI; reproduce and fix a memory leak |
| 3 | [Ubuntu Infrastructure Failure Lab](https://github.com/Mohan-Koruprolu/ubuntu-infrastructure-failure-lab/blob/main/docs/engineering-handbook.md) | DNS/TCP, Kubernetes, QEMU/KVM, LXD, cgroups | Trace a Service outage and the parser regression |
| 4 | [Production Platform Engineering](https://github.com/Mohan-Koruprolu/production-platform-engineering/blob/main/docs/engineering-handbook.md) | Container images, probes, rollout recovery, Terraform state | Show readiness failure and isolated apply/destroy |
| 5 | [Distributed Storage Lab](https://github.com/Mohan-Koruprolu/distributed-storage-lab/blob/main/docs/engineering-handbook.md) | Quorum, replica placement, recovery, Ceph PG states | Predict placement outcome; explain real failed assertion |
| 6 | [Incident Intelligence](https://github.com/Mohan-Koruprolu/incident-intelligence/blob/main/docs/engineering-handbook.md) | Alert ingestion, SQLite, idempotency, clustering, evaluation | Retry a webhook; compute precision and recall |
| 7 | [Ubuntu Upstream Engineering](https://github.com/Mohan-Koruprolu/ubuntu-upstream-engineering/blob/main/docs/engineering-handbook.md) | Regression reproduction, patch testing, binary packaging, backports | Verify historical CLI regression and package exercise |

Each handbook includes the actual component architecture, module map, relevant sequence/flow/state or data diagrams, executable commands, evidence and limitations, troubleshooting table, advanced design questions and references. Mermaid diagrams are embedded in Markdown for GitHub rendering. Links to historical CI are deliberately pinned to the evidence run rather than claiming future runs will always pass.

## How the engineering knowledge connects

```mermaid
flowchart TB
    L["Linux fundamentals: processes, memory, filesystem"] --> P["Process Inspector"]
    L --> R["LinuxRx: kernel and interval telemetry"]
    R --> N["Infrastructure Failure Lab: network and isolation"]
    N --> K["Platform Engineering: deployment and desired state"]
    R --> S["Storage Lab: availability and recovery"]
    N --> I["Incident Intelligence: event grouping and evidence"]
    K --> I
    S --> I
    R --> U["Upstream Engineering: reproducible defects and fixes"]
    N --> U
    U --> E["Cross-layer technical interview and review"]
    I --> E
```

This is a learning-dependency diagram, not a deployed integration architecture. The tools do not automatically exchange telemetry across repositories.

## A repeatable method for studying each project

1. Before reading the architecture, explain the user problem in plain language.
2. Read the module map, then redraw the system diagram from memory.
3. Clone the project, inspect its entry point and trace one input to output.
4. Run its small local tests in a disposable environment; predict results first.
5. Reproduce one fault, collect raw evidence, explain alternatives and verify recovery where supported.
6. Examine the linked CI logs and distinguish observed evidence from intended behavior.
7. Change a harmless fixture or threshold, predict the effect, test and write a short explanation.
8. Explain trade-offs, a limitation, and the next experiment without relying on generated text.

```mermaid
flowchart LR
    Q["Question / symptom"] --> H["Hypothesis"]
    H --> X["Controlled experiment"]
    X --> O["Observe and measure"]
    O --> D{"Supports hypothesis?"}
    D -->|No| H
    D -->|Yes| V["Try alternative explanations"]
    V --> F["Fix or mitigation"]
    F --> T["Regression and recovery verification"]
    T --> R["Document evidence and limits"]
```

## Suggested progression alongside work

| Stage | Work products |
|---|---|
| Fundamentals | Process Inspector and LinuxRx commands, glossary and one report |
| Infrastructure | Local outage, Kubernetes controller diagnosis, KVM vs container explanation |
| Delivery | Health/readiness behavior, manifests, Terraform state and verified cleanup |
| Reliability depth | Replica model, failed Ceph case analysis, webhook and synthetic evaluation |
| Maintenance | Patch diff, before/after tests, published bug reproduction and real backport plan |
| Interview | A five-minute demo per project and answers to the handbook questions |

Use the Intel Mac's Linux VM for lightweight Python and C experiments. Do not attempt resource-heavy nested virtualization, MicroCeph or LXD initialization in a small/shared VM. The workflows use isolated hosted runners for those labs; check actual permissions and capacity before running locally.

## Evidence snapshot

- LinuxRx: [C leak](https://github.com/Mohan-Koruprolu/linuxrx/actions/runs/52085007683), [eBPF](https://github.com/Mohan-Koruprolu/linuxrx/actions/runs/52087616163), [installable CLI](https://github.com/Mohan-Koruprolu/linuxrx/actions/runs/52087813811) passed.
- Infrastructure: [Kubernetes fix](https://github.com/Mohan-Koruprolu/ubuntu-infrastructure-failure-lab/actions/runs/52087280307), [QEMU/KVM and LXD](https://github.com/Mohan-Koruprolu/ubuntu-infrastructure-failure-lab/actions/runs/52088052753) passed.
- Platform: [Docker](https://github.com/Mohan-Koruprolu/production-platform-engineering/actions/runs/52084982529), [Kubernetes](https://github.com/Mohan-Koruprolu/production-platform-engineering/actions/runs/52084982523), [Terraform apply/destroy](https://github.com/Mohan-Koruprolu/production-platform-engineering/actions/runs/52087629603) passed.
- Storage: [local tests](https://github.com/Mohan-Koruprolu/distributed-storage-lab/actions/runs/52087621872) passed; [MicroCeph run](https://github.com/Mohan-Koruprolu/distributed-storage-lab/actions/runs/52087621862) failed at an assertion about PG state. The full integrity experiment remains incomplete.
- Incident Intelligence: [HTTP tests](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52087978947) and [synthetic benchmark](https://github.com/Mohan-Koruprolu/incident-intelligence/actions/runs/52084953674) passed.
- Upstream: [historical reproduction](https://github.com/Mohan-Koruprolu/ubuntu-upstream-engineering/actions/runs/52087625762), [synthetic Debian packages](https://github.com/Mohan-Koruprolu/ubuntu-upstream-engineering/actions/runs/52087625845) passed. No accepted upstream contribution or actual Ubuntu source-package backport is claimed.

## Interview communication framework

For any project, explain the problem, actual system boundary, data/control flow, one technical decision, evidence of one failure and recovery, trade-offs, and an honest limitation. An engineer should be able to answer why a test would fail if the implementation were wrong. Do not confuse a lab demonstration, modeled behavior, historical bug reproduction, or synthetic measurement with a production claim.
