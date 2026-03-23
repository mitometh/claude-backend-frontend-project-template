---
name: LiqDev vision and product decisions
description: LiqDev is an intent-to-ship pipeline orchestrator. Key product constraints from design review that guide all implementation.
type: project
---

LiqDev (codename "liq") is an Intent-to-Ship Pipeline Orchestrator. Product builders write natural language specs, and the system decomposes, builds with parallel AI agents, verifies, and ships.

**Why:** Code generation is cheap; orchestration, verification, and trust are the hard parts. The trust/verification layer is the key differentiator.

**How to apply:** All features serve the pipeline: spec input → decomposition → agent execution → verification → ship. Keep pipeline model simple, keep cost under $3/run.
