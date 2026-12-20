### Hanish Saini

I build infrastructure for AI agents: memory, routing, context compression, evals.
Now going down the stack into LLM inference.

**Shipped**

- **[Emberforge](https://github.com/Hanishsaini/Emberforge)**: terminal coding agent that runs on free LLM tiers. Routes across 7 providers with failover; compresses context by 63–98%, measured with `emberforge bench`. 169 tests.
- **[Lore](https://github.com/Hanishsaini/Lore)**: decision memory for Claude Code, Cursor and Codex over MCP. Hybrid retrieval (sqlite-vec + BM25 merged with RRF), local-first. `pip install codelore`
- **[QA Complaint Copilot](https://github.com/Hanishsaini/qa-complaint-copilot)**: LangGraph agent for pharma quality teams. Turns an email or PDF into a structured complaint with ICH Q9 risk scoring, FDA reportability screening and duplicate detection.
- **[Mneme](https://github.com/Hanishsaini/Mneme)**: decision log for agents. Detects when a decision contradicts an earlier one, enforces plain-English policy rules, keeps a hash-chained audit trail.

**Now:** building an inference server from scratch (paged KV cache, continuous batching), benchmarked against vLLM.

Jaipur, India · open to roles at early-stage AI startups · [portfolio](https://hanishsaini.vercel.app) · [X](https://x.com/HanishSain21303)
