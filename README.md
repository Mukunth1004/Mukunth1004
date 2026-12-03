### Mukunthan Karuppaiah S

**Backend & Infrastructure Engineer.** I build the systems behind Solana data products: streaming gateways, server and GPU provisioning, billing, and the platforms customers use on top.

[Portfolio](https://mukunthan-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/s-mukunth1004) · [Email](mailto:mukunth.s1004@gmail.com)

---

#### Work

**CLR3** · Backend & Infrastructure Engineer · Feb 2026 – Present

- Migrated a Solana RPC provider's customer base (~1,900 workspaces) onto a new multi-tenant platform: tenant isolation in PostgreSQL, per-workspace switches, a pilot phase and rollback rules.
- Built gRPC and shred-stream gateway operations: per-plan access, automatic data caps that pause only the gRPC stream, and self-stopping timed trials.
- Added per-connection kill to the Rust streaming gateway, so operators can close one live gRPC or WebSocket stream without touching the rest.
- Designed the billing engine: Stripe subscriptions, on-chain USDC/SOL payments, idempotent webhook provisioning and nightly reconcile jobs on Kubernetes.
- Automated server provisioning on bare-metal hypervisors, from paid order to placement, VM build and a one-time credential email, plus Firecracker microVM consoles.
- Run GitLab CI/CD on Kubernetes for 5+ sites: test, build, deploy and verify in about 68 seconds.

**Soft Suave Technologies** · Software Development Engineer · Aug 2025 – Jan 2026

- Full-stack product work: FastAPI and Node.js services on PostgreSQL and Redis, React and Next.js frontends, Docker and CI/CD.

---

#### Open source

| Project | Change | Result |
|:--|:--|:--|
| [apache/arrow-rs #12540](https://github.com/apache/arrow-rs/pull/12540) · Rust | Skip the per-element probe when decoding `FixedSizeList` rows | 6.23 ms → 123 µs (8 values), 153 ms → 5.6 ms (768 values) |
| [python/mypy #22593](https://github.com/python/mypy/pull/22593) · Python | Fix a crash when merging conditional overloads | Crash and dropped `if` bodies fixed in both parsers |

---

#### Projects

- **[NeuralServe](https://github.com/Mukunth1004/NeuralServe)**: DistilBERT inference on ONNX Runtime behind FastAPI, with dynamic batching, Rust-backed tokenizers and latency metrics.
- **[AI Document Intelligence](https://github.com/Mukunth1004/ai-document-intelligence)**: retrieval-augmented Q&A over PDF, DOCX and Markdown with pgvector search, Redis caching and a Next.js frontend.
- **[CloudDeployX](https://github.com/Mukunth1004/CloudDeployX)**: FastAPI on Google Cloud Run, shipped by a GitHub Actions test, build and deploy pipeline.

---

#### Stack

`Rust` `TypeScript` `Python` · `Solana` `gRPC` `WebSockets` · `PostgreSQL` `Redis` · `Kubernetes` `Docker` `GitLab CI` `GitHub Actions` · `Stripe` · `Next.js` `React` `FastAPI` `Node.js`
