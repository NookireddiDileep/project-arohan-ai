# Red Hat AI + NVIDIA RTX PRO AI Factory (2-8-5-200) — Reference Notes

> Status: **future reference** (AI infra track). Not a lab yet — no GPU hardware.
> Source: [Red Hat AI and NVIDIA RTX PRO Deployment Overview](https://docs.redhat.com/en/documentation/red_hat_ai_enterprise/3/html-single/red_hat_ai_and_nvidia_rtx_pro_deployment_overview/index) (Red Hat AI Enterprise 3.5, OpenShift 4.22.14)
> Companion: [NVIDIA RTX PRO AI Factory Enterprise RA](https://docs.nvidia.com/enterprise-reference-architectures/rtx-pro-ai-factory/latest/)

## 1. What it is
A validated design for running production AI (training, fine-tuning, distributed inference, agents) on **bare-metal OpenShift** with NVIDIA RTX PRO GPUs and Spectrum-X Ethernet. Red Hat supplies the platform (OpenShift, OpenShift AI, ODF); NVIDIA supplies GPUs, NICs/DPUs, switches and operators.

## 2. The 2-8-5-200 node pattern (per GPU worker)
| Code | Meaning | Detail |
|---|---|---|
| 2 | Host CPUs | Dual-socket x86 (Xeon 6 / EPYC) |
| 8 | GPUs | RTX PRO 6000 Blackwell Server Edition, 96 GB GDDR7 each |
| 5 | Network cards | 4x BlueField-3 B3140H 400G SuperNICs (East/West) + 1x BlueField-3 B3220 dual-port 200G DPU (North/South) |
| 200 | Interface baseline | 200G per N/S port; E/W total 4 × 400G = 1.6 Tbps per node |

Note: the doc's §1.1 says "up to 4 GPUs" per worker — inconsistent with the 8-GPU pattern elsewhere.

## 3. Cluster building block — Scalable Unit (SU)
- 1 SU = 4 GPU workers = 32 GPUs
- Base cluster: 3x 1U control plane + 4x 4U GPU workers (7 nodes)
- Scale: 1 SU (single-tier fabric) → 4 SUs/128 GPUs (collapsed fabric) → 8 SUs/256 GPUs (2-tier spine-leaf) → beyond (fat-tree)

## 4. Three network fabrics
| Fabric | Purpose | Tech |
|---|---|---|
| East/West (GPU compute) | GPU-to-GPU across nodes | Rail-optimised, lossless RoCEv2; PFC on priority 3, ECN; rail1–rail4 |
| North/South (CPU converged) | Storage, ingress, provisioning, host mgmt (4 VLANs) | BGP EVPN-VXLAN via BF-3 DPU; ns-nic0/1 bonded as ns-bond0 |
| Out-of-band | BMC/IPMI | Isolated 1 GbE |

Guaranteed minimums per GPU: storage 12.5 Gbps, ingress 25 Gbps.

## 5. Software stack and install order
1. Bare-metal OpenShift via **Agent-Based Installer** (OVN-Kubernetes, NMState static networking, RHCOS 9.8)
2. **NVIDIA Network Operator** (DOCA driver) + **SR-IOV Network Operator** — RDMA VFs passed straight into pods
3. **NFD + NVIDIA GPU Operator** — drivers, device plugin (`nvidia.com/gpu`), DCGM metrics
4. Storage: **ODF** (RBD + CephFS) or any certified array; **MetalLB** for LoadBalancer IPs
5. **Red Hat OpenShift AI 3.5** (KServe, Model-as-a-Service, dashboard)
6. **llm-d** + vLLM/SGLang — distributed inference
7. **NVIDIA AI-Q Blueprint** (agentic research app) via **OpenShift GitOps / Validated Patterns**

## 6. Key versions (as validated)
| Component | Version |
|---|---|
| OpenShift / Kubernetes | 4.22.14 / 1.35.6 |
| RHCOS / CRI-O | 9.8 / 1.35.7 |
| NVIDIA GPU Operator | v26.7.0 |
| NVIDIA Network Operator | v26.7.0-1 |
| NVIDIA Maintenance Operator | v0.2.3 |
| CUDA driver / DOCA driver | 580.105.08 / doca3.5.0-26.07 |
| OpenShift AI / KServe | 3.5.0 / v0.15 |
| llm-d / Gateway API | v0.2.0 / v1.1.0 |
| AI-Q / NeMo Agent Toolkit | 2.2.0 / 1.8.0 |

## 7. Operational gotchas (interview-worthy)
- **Time sync:** chrony drift must stay **< 1 ms** across all nodes — RoCE and distributed inference are clock-sensitive.
- **No Service Mesh / Istio:** their CRDs conflict with the Gateway API used by llm-d.
- **User Workload Monitoring** must be enabled or DCGM GPU metrics aren't exported.
- **Homogeneous GPUs:** each worker must carry GPUs of the exact same type.
- **Lossless RoCE is end-to-end:** switch + host NIC + pod must all agree on PFC/ECN/DSCP mapping (RoCE data CoS 3 / DSCP 26; CNP CoS 6 / DSCP 48).
- **Scheduling ≠ routing:** default scheduler places pods by `nvidia.com/gpu` requests; llm-d's endpoint picker routes requests to those pods.
- **Registries:** needs access to registry.redhat.io, quay.io and nvcr.io (NGC API key).

## 8. llm-d in one paragraph
Kubernetes-native LLM serving (CNCF; Red Hat, NVIDIA, Google, IBM, CoreWeave). Uses the Gateway API as an Inference Gateway, does prefix-cache-aware routing, and splits **prefill** (compute-bound) from **decode** (memory-bound) workers, moving KV cache between them over RDMA. Runs on top of vLLM or SGLang.

## 9. Skills bridge (HPC/Linux → AI factory)
| Existing background | New to learn |
|---|---|
| Bare-metal, BMC/IPMI, RAID/boot volumes | Agent-Based Installer, NMState |
| InfiniBand / RDMA (HPC clusters) | RoCEv2, PFC/ECN, SR-IOV, GPUDirect RDMA |
| chrony, bonding, VLANs on RHEL | MachineConfig-driven node config |
| OperatorHub (DO280) | GPU/Network operators, Gateway API, llm-d, KServe |

## 10. Labs possible without GPUs (later)
1. Install NFD; inspect node labels.
2. `oc explain` the GPU Operator `ClusterPolicy` and SR-IOV policy CRDs.
3. Enable User Workload Monitoring.
4. Chrony MachineConfig; measure drift.
5. MetalLB IP pool for LoadBalancer services.
6. CPU-only vLLM with a tiny model behind a Gateway API route.
