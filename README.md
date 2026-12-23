![Marcelo Tomiello Zorzi — Platform Engineering · Agentic AI · Cloud Native](assets/banner.svg)

## About me

I'm a DevOps engineer working at the intersection of platform engineering, site reliability and software development. I build tools that help teams ship changes safely and understand how distributed systems behave in production.

My focus is developer experience on large-scale platforms that need to stay resilient and secure. I'm also exploring how AI agents can use repository context, tests and human review to make software changes easier to verify.

## Engineering focus

| Area | What I focus on |
| --- | --- |
| Platform Engineering & Developer Experience | Self-service workflows that take a service from a local build to production |
| Site Reliability Engineering | Service objectives, failure recovery and reducing repetitive operational work |
| Cloud Native Architecture & Kubernetes | Workload isolation, traffic routing and safe rollouts |
| Distributed Systems & Observability | Tracing requests across services and connecting latency to resource use |
| Agentic AI & Agentic Development Lifecycle (ADLC) | Defining what agents can plan, implement and verify, and where people review changes |
| Context Engineering & Harness Engineering | Giving agents relevant design decisions, reproducible environments and executable checks |
| Software Engineering & Automation | Building maintainable services, command-line tools and delivery pipelines |

## Featured project

### [BeeCache](https://github.com/mtzorzi/BeeCache) · Rust

An open-source, binary-safe, in-memory key-value cache. I'm using BeeCache to explore a systems design question: how can concurrent clients share a cache without every worker locking the same map?

The [engine](https://github.com/mtzorzi/BeeCache/blob/main/src/engine.rs) hashes each key to a worker thread that owns a private storage shard. A bounded queue makes producers wait when that worker falls behind. The [TCP server](https://github.com/mtzorzi/BeeCache/blob/main/src/server.rs) processes requests in order on each connection.

**Available today** — RESP2 `PING`, `SET`, `GET`, single-key `DEL` and single-key `EXISTS`. The server listens on loopback for local development. It has no authentication, expiration, persistence or storage memory limit.

## Technology landscape

| Professional experience | Technologies and practices |
| --- | --- |
| Languages | Go, Python, Bash |
| Cloud & infrastructure | GCP, Kubernetes, Docker, Terraform, Helm |
| Platform engineering | GitOps, GitLab CI/CD, Argo CD, Envoy Gateway |
| Observability | Grafana, Prometheus, OpenTelemetry, Mimir, Tempo, Pyroscope, eBPF |

**Currently exploring** — Rust through BeeCache, and agentic AI through the Model Context Protocol (MCP), context engineering and harness engineering.

## Current research & exploration

- **Systems programming in Rust and Go** — How do shard ownership and backpressure affect tail latency in high-performance caches and distributed systems?
- **AI agent orchestration** — Where should the Agentic Development Lifecycle require human review, and which checks can a harness run independently?
- **AI-powered developer platforms** — How can a platform give an agent the right context and the minimum permissions needed for a task?

## Connect

[LinkedIn](https://www.linkedin.com/in/marcelo-zorzi-9b011826/) · [GitHub](https://github.com/mtzorzi)
