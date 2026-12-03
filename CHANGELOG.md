# PROJECT AROHAN — CHANGELOG

> **One Step Higher. Every Day. 🚀**

This changelog records significant implementation, architecture, documentation, engineering, and maturity milestones in PROJECT AROHAN.

The changelog records **what has actually changed**.

Future capabilities described in `ROADMAP.md` must not be recorded here until they have been implemented and supported by engineering evidence.

---

# Changelog

## 2026-08-10 — Evolution and Roadmap Framework

### Documentation Architecture

Established the formal documentation framework for tracking the evolution of PROJECT AROHAN.

Introduced:

- `EVOLUTION.md`
- `ROADMAP.md`
- `CHANGELOG.md`

### Evolution Model

Defined the progressive AROHAN capability journey:

**Platform Engineering → AI Infrastructure → AI Operations → Autonomous Operations → Autonomous AI Factory**

### Roadmap Model

Defined a capability-driven roadmap covering:

- Platform Engineering
- AI Infrastructure
- AI Operations
- Autonomous Kubernetes Operations
- Autonomous AI Operations
- Predictive Operations
- Autonomous Optimization
- Multi-Agent Operations
- Autonomous AI Factory

### Autonomy Maturity

Established the principle that AROHAN must progressively earn autonomy through:

1. Observability
2. Evidence
3. Automation
4. Policy
5. Guardrails
6. Verification
7. Explainability
8. Auditability

### Governance Principle

Established the core autonomy principle:

> **The AI agent proposes and reasons. Policy determines what the agent is allowed to execute.**

### Documentation Flow

Established the relationship between strategic direction, planning, implementation, and evidence:

**MISSION → EVOLUTION → ROADMAP → SPRINT → ENGINEERING ASSET → VALIDATION → RELEASE → CHANGELOG**

### Evidence Principle

Established:

> **Build before claiming.**

A capability should not be marked as implemented without supporting engineering evidence.

---

## 2026-08-10 — Lab 01: Workload Reliability Foundation

### What changed

Built and validated the first reliability control loop on a K3s cluster: baseline workload and service, Prometheus and kube-state-metrics, a workload-reliability SLI and alert rule, controlled memory-pressure failure injection, alert lifecycle and recovery validation, and promtool rule validation.

### Evidence

[Lab 01 validation record](labs/01-workload-reliability/evidence/AROHAN-Lab-01-VALIDATION.md)

### Outcome

Lab 01 ✅. Control loop demonstrated: workload → metrics → rule → detection → alert → recovery → verification → evidence.

---

## 2026-11-16 — Documentation Consolidation

### What changed

- Merged `MISSION.md` into `CHARTER.md`: one document for vision, mission, target identity, strategic direction and ethics.
- Rewrote `standards/ENGINEERING_PRINCIPLES.md` as the single source of engineering principles; principles removed from `CHARTER.md`, `MISSION.md`, `standards/README.md` and `engineering/README.md`.
- `standards/README.md` is the single source for the status model, Definition of Done, evidence and Git standards; fixed a broken code fence that hid most of the file.
- One status model (✅ 🔵 🟢 🟡 ⚪) across README, ROADMAP and standards.
- Current status lives only in the README status table; EVOLUTION and the changelog link to it.
- `engineering/README.md` rewritten as an index of the engineering notes.
- Added the `engineering/workload-management/` module.

### Problem

The same principles, Definition of Done and status lists existed in up to five files with different wording and conflicting status icons, so the documents disagreed with each other.

### Outcome

Each topic now has one owning document; other documents link to it.

---

## 2026-11-16 — Repository Quality Pass

### What changed

- Lab 01 README rebuilt: an unclosed code fence had turned most of the page into one code block. All facts kept; evidence screenshots embedded; honesty note and known gaps (namespace `default`, uncommitted test-pod manifest, rule hardening) added. Validated manifests and rule left unchanged.
- Lab 01 folder renamed `01-gpu-workload-reliability` → `01-workload-reliability` (the lab uses no GPU); evidence images renamed to kebab-case.
- Lab 01 observability README updated from "Prometheus: Planned" to its real, completed state.
- `EVOLUTION.md` merged into `ROADMAP.md` (stages, autonomy chain, gates and levels now in one place).
- `engineering/NVIDIA/README.md` cut to an index of the NCA-AIIO notes that exist; aspirational sections and inflated statuses removed.
- AI-infra curriculum Block B (scheduling) handed to the workload-management series so the two note series don't overlap.
- Lab 02 load-testing scripts hardened (`set -eu`, quoting, GNU `date` dependency stated); inline copy of a script replaced with a link.
- CI: added kubeconform manifest validation and an unclosed-code-fence check; added `.gitignore`.
- README: "Proof so far" section with Lab 01 evidence; honest start dates for the two note series.

### Outcome

Every page renders correctly, statuses match the repository, and CI now catches the two classes of error found in this pass.

---

## 2026-11-17 — HPC & AI Infrastructure Mastery Module

### What changed

- Added the `engineering/hpc-ai-infrastructure/` module: a six-phase hands-on track for Tier 3 HPC & AI Factory operations (Slurm, Base Command Manager, InfiniBand/RDMA, GPU stack, GPUs on Kubernetes/OpenShift, operations layer), with lab checklists, failure drills, an Xid triage table and an interview-readiness checklist.
- Linked it from `engineering/README.md` and the README status table (🟡 Planned).

### Problem

Tier 3 HPC/GPU roles need production-style skills (Slurm, BCM, RDMA, GPU triage) that no existing AROHAN module covered as hands-on operations work.

### Outcome

One plan for that skill gap. Theory stays in the AI-infra notes and workload-management module, which this module links to instead of repeating. No labs run yet.

## 2026-11-18 — Linux Internals Foundation Notes

### What changed

- Added `engineering/linux-internals/`: ten notes covering process lifecycle, memory and OOM, files and /proc, tracing and debugging, cgroups and namespaces, systemd and time, networking and firewall, 12 production scenarios in RCA format and 60 rapid-fire questions.
- Written for a general audience: every concept goes from definition to kernel mechanism, commands, production impact and fix, with a safe lab per topic.
- Linked from `engineering/README.md` and the README status table (✅ Written).

### Problem

Every AROHAN lab (OOMKilled pods, CPU throttling, stuck volumes, node pressure) ends in Linux kernel behaviour, but the project had no note covering that base layer.

### Outcome

One shared foundation the labs and the Kubernetes, inference and GPU notes can link to instead of re-explaining kernel behaviour. Theory only: no lab evidence is claimed.

## 2026-11-18 — OpenShift vs Kubernetes Architecture Note

### What changed

- Added `engineering/platform/OPENSHIFT_VS_KUBERNETES.md` with a layer diagram: control plane, operators and the CVO, RHCOS and the MCO, CRI-O, networking and Routes, SCCs, built-in add-ons, node roles and install methods, kubectl vs oc, 10 interview Q&As and break-and-fix labs.
- New section on what changes for GPU and inference workloads (driver containers on RHCOS, GPU MachineSets, random-UID model images, OpenShift AI).
- Linked from `engineering/README.md` and the README status table (✅ Written).

### Problem

Stage 1 (platform engineering) had no note explaining how OpenShift relates to upstream Kubernetes, which shapes how every later GPU and inference lab is run.

### Outcome

One reference for platform choice and interviews. Theory only: lab evidence lives in the OpenShift lab records repo.

## 2026-11-19 — Linux Internals: Infrastructure View and Depth by Role

### What changed

- Added `engineering/linux-internals/10-infrastructure-view-and-depth.md`: a plain-language map of Linux internals (processes, memory, files, disk I/O, networking, cgroups/namespaces, systemd, tracing), each with a production scenario and a break-it lab for a throwaway VM.
- Added a depth model (L1 know → L4 predict and design) mapped to admin, platform and AI-infrastructure roles.
- Linked from the Linux internals README.

### Problem

The existing notes go deep per topic, but there was no single plain-language entry point explaining how the pieces show up in real infrastructure incidents, or how deep each role needs to go.

### Outcome

A starting page for newcomers and a study guide for interviews. Theory and lab instructions only: no lab evidence is claimed.

## 2026-11-23 — Kernel Troubleshooting & RCA Mastery Roadmap

### What changed

- Added `engineering/kernel-troubleshooting/` with a module README and `ROADMAP.md`: 14 phases from RCA method and kernel foundations through process hangs, CPU/scheduler, interrupts, memory, storage, networking, eBPF tracing, vmcore and hardware RCA, virtualization, OpenShift node internals and the GPU/HPC kernel layer.
- Each phase has *read first* links to existing notes, *go deeper* topics, tools, break-and-fix labs and exit criteria; role tracks map phases to platform, principal systems and AI/HPC infrastructure roles.
- Extends the Linux internals notes rather than repeating them: concepts, the L1–L4 depth scale (note 10), node-level Kubernetes topics and GPU operations stay in their existing modules and are linked.
- Linked from `engineering/README.md` and the README status table (🟡 Planned).

### Problem

The Linux internals notes explain concepts, but there was no structured path to the deeper skill senior panels test: proving a root cause with kernel evidence (interrupts, perf, tracing, vmcore analysis).

### Outcome

A single learning track for kernel-level troubleshooting and RCA. Theory only: no lab evidence is claimed.

## 2026-11-23 — Monolith vs Microservices: Operator's View Note

### What changed

- Added `engineering/platform/MONOLITH_VS_MICROSERVICES_OPS.md`: operational lifecycle of a monolith, per-hop costs of microservices, tail-latency math, myths vs reality (Prime Video, Shopify), when splitting is justified, modular-monolith rules, strangler-fig migration, an operator's checklist and interview questions, with sources.
- Links to Linux internals notes 05 and 07, the kernel troubleshooting roadmap and the AI inference note instead of re-explaining them.
- Linked from `engineering/README.md` and the README status table (✅ Written).

### Problem

Platform choices were covered (OpenShift vs Kubernetes) but not the application-shape decision that drives most of a platform's operating cost.

### Outcome

One reference for the architecture debate from the operations side. Theory only: no lab evidence is claimed.

## 2026-11-23 — Labs 04 and 05: GPU Infrastructure and GPU Cluster Operations Runbooks

### What changed

- Added `labs/04-gpu-infra-hands-on/`: 10 exercises on real NVIDIA GPUs (GCP Spot) covering the driver/CUDA stack, `nvidia-smi` and CUDA samples, DCGM, a kernel-update driver break-fix RCA, containers with CDI, multi-GPU NCCL, the GPU Operator, time-slicing and MIG, Triton serving with a capstone incident drill, a design drill and an interview-question map.
- Added `labs/05-gpu-cluster-operations/`: 9 exercises covering Terraform and Ansible, Slurm with GPU GRES and cgroup isolation, DCGM prolog auto-drain, Enroot/Pyxis, multi-node NCCL hang diagnosis, Soft-RoCE RDMA, GPU fleet alerting and Kueue.
- Exercise selection follows skills repeated across current AI-infrastructure job postings (Slurm, GPU Operator, DCGM, NCCL, RDMA, node validation, IaC).
- Linked from the README status table (🟡 Planned); README constraints updated for GPU usage.

### Problem

AROHAN had GPU theory and simulated-GPU scheduling labs, but no runbooks for the real device stack or cluster-level GPU operations.

### Outcome

Two runbooks ready to execute. Not yet run: no lab evidence is claimed.

## 2026-11-23 — Lab 05: Checkpoint Recovery and Topology-Aware Placement

### What changed

- Added Lab 05 Exercise 10 (NFS shared checkpoint storage, `fio` bandwidth, Slurm `--requeue` resume after node loss, Kubernetes Job retry with a shared volume) and Exercise 11 (Kubernetes CPU/Topology Manager and Slurm `--gpu-bind` for CPU↔GPU NUMA alignment).
- Exercise map, interview questions, evidence checklist and README status row updated.

### Problem

A GPU cluster orchestration review showed the lab lacked shared checkpoint storage, job recovery after hardware failure and topology-aware placement.

### Outcome

Lab 05 covers the full submit → queue → schedule → execute → monitor → recover lifecycle. Not yet run: no lab evidence is claimed.

## 2026-11-23 — GPU Cluster Orchestration Overview Note

### What changed

- Added `engineering/gpu-scheduling/GPU_CLUSTER_ORCHESTRATION_OVERVIEW.md` with an original SVG diagram (`images/gpu-cluster-orchestration-layers.svg`): five layers, Kubernetes vs Slurm control planes, the health and recovery loop, lifecycle failures mapped to Labs 03–05, corrections to common orchestration diagrams and an interview drill.
- Links to the scheduling deep dive and labs instead of repeating them.
- Linked from `engineering/README.md` and the README status table (✅ Written).

### Problem

The repo had deep scheduling theory and hands-on labs, but no single page showing how the layers and the job lifecycle fit together.

### Outcome

One entry point for GPU cluster orchestration. Theory only: no lab evidence is claimed.

## 2026-11-23 — GPU Cloud Service on OpenShift Note

### What changed

- Added `engineering/platform/GPU_CLOUD_SERVICE_ON_OPENSHIFT.md`: cluster vs cloud service, the service stack mapped to OpenShift building blocks, tenancy models, GPU SKUs, Red Hat build of Kueue quota (including GPU-memory quota with DRA), allocated vs used metering, governance, sovereignty dimensions, day-2 operations, the Red Hat + Rafay reference architecture split and an interview drill, with sources.
- Links to the OpenShift vs Kubernetes note, the orchestration overview and Labs 04–05 instead of repeating them.
- Linked from `engineering/README.md` and the README status table (✅ Written).

### Problem

The repo covered running GPUs on OpenShift but not delivering them as a governed, self-service, metered service.

### Outcome

One reference for GPU-as-a-Service platform design on OpenShift. Theory only: no lab evidence is claimed.

## 2026-11-23 — NCA-AIIO Ecosystem Map

### What changed

- Added `engineering/NVIDIA/NCA-AIIO-ECOSYSTEM-MAP.md`: exam blueprint, an end-to-end chain from user request through CUDA and the GPU to operations, comparison tables (interconnects, GPU sharing, monitoring and management, serving, systems, GPUDirect), corrections to the first-pass module notes, what the certification does not cover, next NVIDIA certifications and a revision checklist.
- Added the Credly verification link to the NVIDIA README, the new map and the README status table.

### Problem

The NCA-AIIO notes were three separate first-pass modules with one-line comparisons and no single view of how the topics connect.

### Outcome

One revision-ready reference linking the module notes, the labs and the professional-level next steps.

## 2026-11-24 — Lab 06: eBPF for Kubernetes and OpenShift

### What changed

- Added `labs/06-ebpf-platform-observability-security/`: 8 exercises covering eBPF fundamentals with `bpftool`, Cilium as kube-proxy replacement with L3/L4/L7 policies, Hubble drop analysis, the OpenShift Network Observability Operator, Falco and Tetragon runtime security mapped to RHACS, a network-vs-CPU incident drill, eBPF + DCGM correlation on a GPU inference node, and eBPF overhead and safety.
- Includes an upstream ↔ OpenShift mapping and an interview-question map; links to Linux internals 04, kernel roadmap Phase 8 and Lab 04 instead of repeating them.
- README status row added (🟡 Planned) and constraints line updated.

### Problem

eBPF was covered for node troubleshooting only, not as the platform layer for networking, flow visibility and runtime security around AI workloads.

### Outcome

A runbook for eBPF at the platform level. Not yet run: no lab evidence is claimed.

## 2026-11-24 — eBPF for Platform Engineers Note

### What changed

- Added `engineering/platform/EBPF_FOR_PLATFORM_ENGINEERS.md`: why eBPF exists, the load → verify → JIT → attach → maps lifecycle, hooks and program types, map types, BTF/CO-RE, Cilium vs kube-proxy vs OVN-Kubernetes, Hubble and OpenShift Network Observability internals, Falco vs Tetragon vs RHACS vs Security Profiles Operator, limits and risks, eBPF on AI platforms and an interview drill, with sources.
- Lab 06 now links it as "read first"; linked from `engineering/README.md` and the README status table (✅ Written).

### Problem

Lab 06 had hands-on exercises but the concepts behind them were only listed, not explained.

### Outcome

Infrastructure-level eBPF theory alongside the lab. Theory only: no lab evidence is claimed.

## 2026-11-24 — NVIDIA Module Status Fix

### What changed

- Marked Final Revision, Exam Ready and Exam passed (with the Credly link) in all three NCA-AIIO module READMEs, and pointed them to the consolidated ecosystem map.
- Updated `Progress.md`: status shows exam passed, Credly link added, next steps now point to the ecosystem map and Labs 03–05.

### Problem

The module checklists still showed the exam as not ready although it was passed in August 2026.

### Outcome

Status across the NVIDIA notes is consistent with the certification result.

---

# Changelog Entry Standard

Every significant future entry should document:

### What changed?

The capability or engineering asset that was implemented.

### Problem

The infrastructure or operations problem being addressed.

### Engineering approach

How the problem was solved.

### Technologies

Relevant technologies and components.

### Evidence

Links or references to:

- Architecture
- Source code
- Lab
- Automation
- Runbook
- Metrics
- Benchmark
- Incident scenario
- RCA
- Validation

### Outcome

The resulting engineering capability and measurable impact where applicable.

### Lessons learned

Important engineering findings.

### Next step

The next capability or improvement enabled by the work.

---

# Entry Template

## YYYY-MM-DD — Capability Name

### What changed

### Problem

### Engineering approach

### Technologies

### Evidence

### Outcome

### Lessons learned

### Next step

---

# Historical Record Policy

The existing release and sprint documents may contain future or incomplete project records.

AROHAN will not invent historical implementation details.

Historical entries will be added only when supported by actual project artifacts, implementation evidence, or documented decisions.

From this point forward, significant AROHAN work should be recorded in this changelog as it happens.

---

# Release Relationship

Releases represent meaningful project maturity milestones.

The relationship is:

**Development → Sprint → Engineering Evidence → Validation → Release → CHANGELOG**

The changelog should summarize the release and direct readers toward the underlying evidence.

---

# Long-Term Principle

The changelog is the historical memory of PROJECT AROHAN.

It should answer:

> **What did AROHAN actually become over time?**

`ROADMAP.md` explains the journey and the intended direction.

`CHANGELOG.md` records the reality.

---

> **Build it.**
>
> **Validate it.**
>
> **Document it.**
>
> **Release it.**
>
> **Record it.**
>
> **One Step Higher. Every Day. 🚀**

## 2026-11-30 — Red Hat AI + NVIDIA RTX PRO AI Factory Reference Note

### What changed

- Added `engineering/hpc-ai-infrastructure/reference/redhat-nvidia-rtx-pro-ai-factory.md`: summary of the Red Hat AI Enterprise 3.5 / OpenShift 4.22.14 deployment on the NVIDIA RTX PRO AI Factory (2-8-5-200) reference architecture.
- Added a "Reference architectures" table to the HPC & AI infrastructure module README.

### Problem

The module had no worked example of a full validated AI factory design tying OpenShift, GPU/Network operators, RoCE fabrics and distributed inference together.

### Outcome

A single reference for Phases 3 and 5. Reference only: no lab evidence is claimed.

## 2026-12-03 — Lab 07: LLM Gateway on OpenShift (planned)

### What changed

- Added `labs/07-llm-gateway-on-openshift/README.md`: planned lab to run an open-source LLM gateway (FreeLLMAPI or OmniRoute, LiteLLM as comparison) on OpenShift with TLS route, secrets, per-team quotas, monitoring and 5 break-fix drills.
- Listed Lab 07 in the main README.

### Problem

The project had no lab on the API/gateway layer of AI inference: routing, rate limits, failover and cost/quota control.

### Outcome

A one-weekend lab outline that bridges OpenShift platform skills and AI inference operations. Planned only: no lab evidence is claimed.
