# AROHAN Lab 07: LLM Gateway on OpenShift. Routing, rate limits, failover and observability for model APIs

## Status

**LAB 07: PLANNED 🟡 (runbook outline, not yet run)** (related: [Lab 02 AI inference reliability](../02-ai-inference-reliability/README.md) · [Red Hat AI + NVIDIA AI Factory reference](../../engineering/hpc-ai-infrastructure/reference/redhat-nvidia-rtx-pro-ai-factory.md), llm-d section)

**Project:** AROHAN AI · AI inference platform track
**Platform:** any OpenShift lab cluster (or K3s / `kind` for a first pass), CPU only
**Time:** about 6–8 hours (one weekend)
**Budget:** USD 0 for the gateway; only free provider tiers or a local model

> Goal: operate an **LLM gateway** the way a platform team would — one endpoint in front of many model providers, with routing, rate-limit handling, failover, secrets, monitoring and break-fix drills — on OpenShift.

> **Honesty note:** this is an outline. Commands come from project documentation and have **not yet been run**; record real steps and differences in `evidence/` on the first run.

---

## Key idea: why gateways matter in AI infrastructure

Applications should not talk to each model provider directly. A gateway sits in front and handles:

| Concern | What the gateway does | Production equivalent |
|---|---|---|
| Routing | Picks a model/provider per request (speed, cost, capability) | llm-d inference gateway, LiteLLM, cloud AI gateways |
| Rate limits / quotas | Tracks per-key limits, cools down keys that return 429 | API management, per-team quotas |
| Failover | Moves traffic when a provider fails or a quota ends | Multi-region / multi-model fallback |
| Secrets | Stores provider keys encrypted, never in apps | OpenShift Secrets, Vault |
| Observability | Latency, errors, tokens, cost per caller | Prometheus/Grafana, chargeback |

The same operations thinking applies whether the backends are external APIs (this lab) or your own GPU model servers (llm-d over vLLM).

## Candidate gateways (open source, MIT)

| Project | Notes |
|---|---|
| [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) | Self-hosted router; OpenAI-compatible endpoint; free-tier providers; key cooldown/rotation on 429/5xx; keys encrypted in SQLite; Docker image. Describes itself as for personal experimentation. |
| [OmniRoute](https://github.com/cheaper-inference/OmniRoute) | AI gateway; many providers; routing strategies and quota-aware fallback; OpenAI-style API; works with coding tools. |
| LiteLLM proxy | Widely used enterprise-style alternative, good comparison point. |

Pick **one** for the lab; note why in `evidence/`.

## Safety rules (read first)

- **No work, client or personal data** through free tiers — many free tiers may use prompts for training, and the gateway sees every prompt and key.
- **Read each provider's terms** before enabling it; don't create multiple accounts to stack limits.
- Provider keys only in OpenShift **Secrets**; nothing in Git; rotate keys after the lab.
- Expose the gateway with a TLS Route and a gateway API key; never leave it open.

---

## Exercises

| # | Exercise | Do | Done when |
|---|---|---|---|
| 1 | Deploy | Project `llm-gw`; Deployment from the gateway's container image; PVC for its database; Service; **edge TLS Route** | `curl https://<route>/v1/models` returns a model list |
| 2 | Secrets | Provider keys as a Secret mounted/env-injected; gateway key as a second Secret | `oc get deploy -o yaml` shows no plaintext keys |
| 3 | Health | Readiness + liveness probes; requests/limits; 2 replicas if the gateway supports shared state (else 1 + note why) | Pod restarts cleanly; probes visible in `oc describe pod` |
| 4 | Routing + failover | Enable 2–3 providers (or 1 provider + a local Ollama model); send a scripted burst; watch it move providers on 429 | Log/evidence shows fallback to the next provider |
| 5 | Quotas for callers | Separate keys/limits per "team"; OpenShift ResourceQuota + LimitRange on the project | Team B can't exhaust Team A |
| 6 | Observability | Expose metrics (or scrape logs); Prometheus ServiceMonitor (user workload monitoring); Grafana panel: requests, errors, p95 latency, tokens | Dashboard screenshot in `evidence/` |
| 7 | Break-fix drills | (a) revoked provider key → 401s, (b) all providers rate-limited, (c) memory limit too low → OOMKilled, (d) wrong Service port → Route 503, (e) PVC lost → state reset | 5 RCAs in the standard format |
| 8 | Compare | One page: this gateway vs llm-d inference gateway (external APIs vs own vLLM pods; prefix-cache-aware routing; Gateway API) | Comparison table in `evidence/` |

## Write-up format (each drill)

Problem statement · detailed description of the problem · lab setup with all commands · execution summary · observations · results · detailed solution explanation (RCA) · learnings.

## Interview value

- "I ran an LLM gateway on OpenShift: secrets, TLS route, quotas per team, Prometheus metrics, and I debugged provider rate limits, key revocation and OOM kills."
- Bridges platform skills (OpenShift) and AI-infra skills (inference routing, quota and cost control).
