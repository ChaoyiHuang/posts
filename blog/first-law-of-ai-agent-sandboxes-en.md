---
title: "The First Law of AI Agent Sandboxes: Persist Everything"
layout: post
nav_order: 5
parent: Blog
description: "In AI agent infrastructure, \"Persist Everything\" is the first principle of sandbox design: 1–5 ms of storage I/O against seconds to tens of seconds of LLM reasoning."
date: 2026-12-28
---

**In AI agent infrastructure, "Persist Everything" is the first principle of sandbox design.**

When engineers design the underlying runtime for autonomous AI agents, they tend to carry over the mental habits of traditional cloud computing — most typically, trying to preserve in-memory execution state with heavyweight VM memory snapshots. But once you actually do the math on the real data bounds of an LLM and look at the wall-clock cost of a real agent workflow, a completely different physical reality emerges.

## Bounded data

Unlike traditional server applications that handle tens of thousands of concurrent requests and push gigabytes of state through memory, an AI agent is a single-instance application whose "cognitive bandwidth" is strictly bounded by the model's context limit and the API:

- **Single-turn output ceiling (~500 KB)**  
  For current frontier LLMs (such as Claude Sonnet/Opus 5.6 and GPT-6), the maximum output per turn is usually capped at **128K tokens**. At the standard ratio of **1 token ≈ 4 characters (≈ 4 bytes in UTF-8)** for English text and source code, even if the model maxes out a single turn, the total is only **about 512,000 bytes (~500 KB)**. In a real coding and tool-call loop (say, editing a piece of Python code or running a shell command), the data actually transferred is usually just a few KB.
- **Input context window ceiling (~0.8 MB to 4 MB)**  
  A typical model context window is around **200K tokens (~800 KB)**; even with frontier 1M-token long context, the plain-text ceiling is only **4,000,000 bytes (~3.8 MB)**. Even with multimodal workflows — high-resolution screenshots or images passed to the model — the API server downsamples images against a fixed pixel and patch budget (a single HD screenshot is typically compressed down to roughly 1,500–4,800 tokens). Even counting image tokens as effective information, the total data per interaction stays within a few MB.

In short: **whether input or output, every LLM call and tool execution has its data fan-in and fan-out physically bounded at the KB-to-few-MB scale.**

## Time asymmetry

Next, compare how long it takes to persist these input/output bytes to disk against how long the LLM takes to reason and generate them.

In our technical report ([arXiv:2612.29884](https://arxiv.org/abs/2612.29884)), a real **Claude Code** trace on bare metal makes the gap plain:

- **Storage I/O (1.1–5 ms):** reading or writing a regular Python source file takes just **1.1 to 1.3 ms**; even at the extreme boundary of a 1M-token context window, in production environments built on **InfiniBand (100G–400G RDMA) or all-flash high-speed distributed storage (such as NVMe-oF over RDMA)**, a full end-to-end network-persisted read or write of a **4 MB** file takes only **2 to 5 ms**.
- **Pure tool execution (0.30 s):** across the whole multi-turn task, all sandbox tool execution combined took **0.30 s**, including reading, writing, and editing Python code, running tests, and `git commit`.
- **LLM thinking and reasoning (54.31 s):** waiting on model responses across turns consumed **54.31 s** — a single call routinely takes seconds to tens of seconds.

In every turn of the agent loop, even persisting the full single-turn context limit (~4 MB) to distributed shared storage takes **single-digit milliseconds**, negligible next to the LLM's second-scale response.

**This extreme asymmetry — 1.1–5 ms of storage I/O versus seconds to tens of seconds of model inference — is the "first law" of AI agent sandboxes: everything can be persisted.**

If saving state to persistent storage costs almost nothing, then keeping state in expensive volatile memory (RAM) during the model's idle thinking gaps, or relying on memory-snapshot restore, buys no real latency benefit — and incurs huge infrastructure cost (memory footprint, snapshot storage, cross-node snapshot network traffic).

## Persist Everything

In [Sandswap](https://github.com/ChaoyiHuang/sandswap), based on the two facts from above — bounded data and time asymmetry — we made "persist everything" the first architectural principle, and it led to three fundamental shifts in sandbox design:

- **Goodbye to VM memory snapshots:** since every file edit and tool output lands on disk directly, there is no need to freeze, serialize, restore, or maintain hundred-MB VM memory images while waiting for the model to think. (Even incremental or differential snapshots that shrink what must be saved still carry non-trivial state-sync and restore overhead.)
- **True compute–disk decoupling:** the storage layer (the rootfs, i.e. SandFS) holds the complete workspace state, while the compute layer, the tinyVM, stays completely stateless (only the kernel and PID 1). A traditional stateful microVM pays **500–570 ms** of restore cost before every tool call (some products have optimized this to around 100 ms, but that is still too high). Sandswap takes **1–2 ms** to mount the persisted storage layer onto a clean, stateless compute slot (tinyVM) — in real Claude Code measurements, average per-call sandbox overhead is **1.37 ms**, less than 0.1% of total task time.
- **Native time travel (rollback, redo, replay):** when every state change is recorded plainly in the filesystem rather than trapped in opaque process memory, debugging and fault tolerance become trivially simple — any task execution can be deterministically rolled back, redone, and fully replayed from disk.

Sandswap tells the AI agent how it works and how to run at peak efficiency through auto-discovered MCP Instructions — trust that AI agents have enough intelligence to make their own decisions. That is exactly how it plays out in the real Claude Code case, where the average overhead per tool call is just 1.37 ms.

## Summary

Traditional VMs and containers were built for workloads where in-memory state is precious and disk I/O is the bottleneck. AI agents flip the equation entirely: **the LLM is the real bottleneck, input/output data is bounded by the model context, and single-digit-millisecond persistent I/O is essentially free.**

Only when persistent storage is the Single Source of Truth for state and compute returns to pure stateless execution does sandbox infrastructure truly fit the physical nature of AI agent workloads, and only then does resource efficiency reach its limit.

Both concerns get their own post: (1) extreme resource efficiency — the trusted reasoning loop moves out into logical multi-tenancy for higher density, while untrusted tool execution gets on-demand VM-grade strong isolation for higher resource-reuse efficiency; (2) tools for AI agents — server-class apps initialize slowly, and complex human-oriented tools like browsers load even more slowly, but lightweight tools built for AI agents are already happening, so on-demand tool calls won't be held back by long initialization times.

---

## Learn more about Sandswap and reproduce the benchmarks

- **GitHub repo and benchmark code:** [github.com/ChaoyiHuang/sandswap](https://github.com/ChaoyiHuang/sandswap) — full source, run the bare-metal KVM benchmarks yourself, and Stars are welcome.
- **Technical report (arXiv):** [Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes](https://arxiv.org/abs/2612.29884) — the complete architecture breakdown, four-layer isolation stack, and latency analysis.
- **Official docs and quickstart:** [chaoyihuang.github.io/sandswap](https://chaoyihuang.github.io/sandswap/) — how to plug Sandswap into MCP and local agent workflows.
