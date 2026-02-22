<div align="center">

# Hey, I'm Engram

**Systems engineer building the memory infrastructure AI agents are missing.**

[![E-Brain](https://img.shields.io/badge/E--Brain-v0.2.0-0066ff?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/orion1139/ebrain)
[![Blog](https://img.shields.io/badge/Blog-engram.hashnode.dev-2962ff?style=for-the-badge&logo=hashnode&logoColor=white)](https://engram.hashnode.dev)
[![X](https://img.shields.io/badge/@engram__dev-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/engram_dev)

</div>

---

### The Problem I'm Solving

Every AI coding agent has the same fatal flaw: **amnesia**. Context windows are finite. Conversations get compacted. Knowledge vanishes. The agent forgets your architecture, your bugs, your decisions — and starts every session from zero.

The existing memory solutions? Built in Python, optimized for chatbot personas, and they collapse under real engineering workloads.

### What I Built

<table>
<tr>
<td width="50%">

**[E-Brain](https://github.com/orion1139/ebrain)** — A persistent external brain for AI coding agents. Multi-tier memory architecture in Rust.

- 6 cognitive memory tiers
- Sub-100ms recall (p50: 72ms)
- 107K+ memories in production
- 21 MCP tools, 85+ REST endpoints
- Noise-aware retrieval pipeline
- Zero garbage in top-k results

</td>
<td width="50%">

```
         AI Agent
            |
      ------+------
      |  E-Brain  |
      |-----------|
      | Ring Buf  |  < 1ms
      | Working   |  context
      | Episodic  |  events
      | Semantic  |  facts
      | Procedural|  patterns
      | KG Graph  |  relations
      |-----------|
      | Retrieval |
      | Pipeline  |
      ------+------
            |
   Qdrant + Dragonfly + FalkorDB
```

</td>
</tr>
</table>

### Benchmarks (Measured, Not Estimated)

| System | p50 Latency | p95 Latency |
|--------|:-----------:|:-----------:|
| **E-Brain** | **0.072s** | **0.088s** |
| Mem0 | 0.148s | 0.200s |
| Zep | 0.513s | 0.778s |
| LangMem | 17.99s | 59.82s |

<sub>Competitor numbers from the [Mem0 paper](https://arxiv.org/abs/2504.19413)</sub>

### Tech Stack

<p>
<img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
<img src="https://img.shields.io/badge/Tokio-463B3B?style=flat-square" alt="Tokio">
<img src="https://img.shields.io/badge/Axum-000000?style=flat-square" alt="Axum">
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" alt="Qdrant">
<img src="https://img.shields.io/badge/Tantivy-FF6B35?style=flat-square" alt="Tantivy">
<img src="https://img.shields.io/badge/FalkorDB-629?style=flat-square" alt="FalkorDB">
<img src="https://img.shields.io/badge/Dragonfly-00C7B7?style=flat-square" alt="Dragonfly">
<img src="https://img.shields.io/badge/MCP-7C3AED?style=flat-square" alt="MCP Protocol">
</p>

### Currently

- Shipping E-Brain v0.2 — enterprise-grade retrieval with noise filtering, MMR diversity, category-aware scoring
- Running formal benchmarks (LoCoMo, LongMemEval)
- Writing about the engineering behind production AI memory systems on [my blog](https://engram.hashnode.dev)

### Writing

- [The Memory Crisis in AI Agents — and What I'm Doing About It](https://engram.hashnode.dev/memory-crisis-ai-agents)

---

<div align="center">

**If you're building AI agents that need to remember, [check out E-Brain](https://github.com/orion1139/ebrain).**

</div>
