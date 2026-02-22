<h1 align="center">Engram</h1>

<p align="center">
<em>Systems engineer obsessed with giving AI agents real memory.</em>
</p>

<p align="center">
  <a href="https://github.com/orion1139/ebrain"><img src="https://img.shields.io/badge/E--Brain-v0.2.0-blue?style=for-the-badge&logo=rust&logoColor=white" alt="E-Brain"></a>
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/sub_100ms-recall-orange?style=for-the-badge" alt="Latency">
</p>

---

### What I'm Building

**[E-Brain](https://github.com/orion1139/ebrain)** — A persistent external brain for AI coding agents. The core problem: every AI agent starts every session with amnesia. Context windows are finite. Conversations get compacted. Knowledge gets lost.

E-Brain solves this with a multi-tier memory architecture built in Rust, designed to scale to hundreds of thousands of memories without degradation.

### Why Memory Matters

I've spent thousands of hours working with AI coding agents. The single biggest productivity killer isn't model capability — it's **context loss**. Every compaction destroys continuity. Every new session starts from zero. The agent forgets your architecture, your bugs, your decisions.

The existing solutions are built in Python, optimized for chatbot personas, and break down under real engineering workloads. None of them are designed for the unique demands of AI coding agents — where precision, latency, and noise rejection matter more than conversational memory.

So I built one from scratch. In Rust. For the workload that actually exists.

### Current Focus

- E-Brain v0.2 — multi-tier memory architecture with enterprise-grade retrieval
- Benchmarking against industry standards (LoCoMo, LongMemEval)
- Writing about the engineering behind production-grade AI memory systems

### Tech

```
Rust · Qdrant · Dragonfly · FalkorDB · Tantivy · Axum · MCP Protocol
```

### Connect

- Read about E-Brain: [github.com/orion1139/ebrain](https://github.com/orion1139/ebrain)
- Discussions & feedback: [E-Brain Discussions](https://github.com/orion1139/ebrain/discussions)
