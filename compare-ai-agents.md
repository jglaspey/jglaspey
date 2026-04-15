# AI Agent Framework Comparison: Hermes Agent vs Letta vs OpenClaw vs Vercel Open Agents

> Compiled April 2026

## Overview

| | **Hermes Agent** | **Letta** | **OpenClaw** | **Vercel Open Agents** |
|---|---|---|---|---|
| **Created by** | Nous Research | Letta Inc. (UC Berkeley spinout) | Peter Steinberger | Vercel Labs |
| **First released** | Feb 2026 | Oct 2023 (as MemGPT) | Nov 2025 (as Clawdbot) | 2026 |
| **GitHub stars** | ~86K | ~22K | ~358K | ~2K |
| **Primary language** | Python | Python | TypeScript | TypeScript |
| **License** | MIT | Apache 2.0 | MIT | MIT |
| **Category** | Self-improving personal agent | Stateful agent platform | Personal AI assistant | Cloud coding agent template |

---

## What Each Project Is

### Hermes Agent
A **self-improving, autonomous AI agent** from Nous Research. It lives on your own infrastructure, remembers what it learns across sessions, and gets more capable the longer it runs. Its defining trait is a learning loop that creates reusable "skill" documents from completed tasks, which compound over time.

### Letta
A **platform for building stateful AI agents** with structured, tiered memory. Originated from the MemGPT research paper at UC Berkeley, which treats an LLM's context window like virtual memory in an operating system. Letta is a full agent runtime -- agents run *inside* Letta, not alongside it.

### OpenClaw
A **self-hosted personal AI assistant** that uses messaging platforms (WhatsApp, Telegram, Slack, Discord, etc.) as its primary interface. Originally called Clawdbot, it went viral in late 2025 and became one of the fastest-growing open-source projects in history. Creator Peter Steinberger later joined OpenAI; the project is now stewarded by a non-profit foundation.

### Vercel Open Agents
A **reference implementation/template** for building cloud-hosted coding agents on Vercel's infrastructure. It provides the full stack -- web UI, durable agent workflow, isolated sandbox, and GitHub integration -- designed to be forked and customized rather than used as a black box.

---

## Architecture Comparison

### Memory Systems

| | **Hermes Agent** | **Letta** | **OpenClaw** | **Vercel Open Agents** |
|---|---|---|---|---|
| **Memory model** | 3-layer (frozen prompt, episodic skills, session search) | 3-tier (core in-context, recall history, archival long-term) | File-based (SOUL.md, MEMORY.md, USER.md) | Stateless per-session (snapshot-based sandbox resumption) |
| **Self-editing memory** | Yes -- auto-generates skill docs | Yes -- agent actively edits its own memory blocks | Limited -- file-based persistence | No -- template focuses on coding tasks |
| **Cross-session persistence** | Yes (SQLite FTS5 index + skill files) | Yes (database-backed, queryable) | Yes (Markdown files on disk) | Limited (sandbox snapshots) |

**Verdict:** Letta has the most sophisticated memory architecture with its OS-inspired tiered system. Hermes Agent's self-improving skill loop is unique and practically powerful. OpenClaw keeps it simple with file-based persistence. Vercel Open Agents is largely stateless by design.

### Agent Loop

| | **Hermes Agent** | **Letta** | **OpenClaw** | **Vercel Open Agents** |
|---|---|---|---|---|
| **Loop type** | Conversation loop with periodic nudges | Tool-calling loop with heartbeat mechanism | ReAct loop | Durable workflow with streaming |
| **Autonomous operation** | Yes (cron scheduler) | Yes (via APScheduler/Temporal) | Yes (heartbeat daemon) | Yes (background cloud execution) |
| **Multi-agent** | Yes (isolated subagents) | Limited (single-agent focus) | Yes (multiple specialized agents per instance) | Yes (subagents for specialized tasks) |

### Platform & Integration

| | **Hermes Agent** | **Letta** | **OpenClaw** | **Vercel Open Agents** |
|---|---|---|---|---|
| **Messaging platforms** | 15+ (Telegram, Discord, Slack, WhatsApp, Signal, Matrix, etc.) | Via integrations (Telegram, Slack, WhatsApp, Signal) | 50+ (broadest coverage) | Web UI only |
| **LLM support** | 200+ models via OpenRouter, Ollama, etc. | Model-agnostic (recommends Opus 4.5, GPT-5.2) | Claude, GPT, DeepSeek, Gemini, others | Anthropic + OpenAI |
| **Local/offline capable** | Yes (via Ollama) | Yes (self-hosted) | Yes (self-hosted) | No (requires Vercel cloud) |
| **MCP support** | Yes (with OAuth 2.1) | Yes | Not mentioned | Not mentioned |
| **Tools/skills** | 40+ built-in tools, skill auto-generation | Full API + custom tools | 100+ built-in skills + ClawHub registry | File, search, shell, task, skill, web tools |

---

## Strengths & Weaknesses

### Hermes Agent

**Strengths:**
- Self-improving skill system that compounds productivity over time
- Memory as a first-class architectural concern
- Model-agnostic with 200+ model support, including fully local/private via Ollama
- Cost-effective ($5/month VPS possible; serverless hibernation)
- Zero agent-specific CVEs to date
- 15+ messaging platform gateway from a single daemon

**Weaknesses:**
- Self-evaluation is unreliable -- the agent tends to think it succeeded even when it didn't
- Performance overhead with local models (1-2 tok/s vs 45 tok/s native)
- Skills can encode incorrect procedures without guardrails
- Smaller community than OpenClaw
- Documentation gaps

### Letta

**Strengths:**
- Most sophisticated memory architecture (core/recall/archival tiers)
- White-box system with full developer control over agent state
- Strong academic foundation (MemGPT paper, UC Berkeley)
- Production-ready with comprehensive APIs and SDKs (Python + TypeScript)
- Agent Development Environment (ADE) for real-time inspection and editing
- Backed by notable investors (Jeff Dean, Clem Delangue, etc.)

**Weaknesses:**
- It's a full runtime, not a pluggable memory layer -- replaces your agent stack, doesn't augment it
- Upfront design overhead before you can move fast
- Multi-agent orchestration is limited; needs external orchestrators for complex workflows
- Memory quality depends heavily on underlying LLM capability
- Steeper learning curve than simpler alternatives
- Only seed-funded ($10M) -- long-term viability unproven

### OpenClaw

**Strengths:**
- Largest community by far (~358K stars)
- Broadest messaging platform support (50+)
- Self-hosted with full data ownership
- 100+ built-in skills + large community ecosystem (ClawHub)
- Multi-agent architecture for specialized domains
- Extensive real-world use case documentation

**Weaknesses:**
- **Serious security track record**: Multiple critical CVEs including RCE, command injection, privilege escalation (CVSS 9.9), SSRF, and path traversal
- Supply chain attacks via ClawHub ("ClawHavoc" campaign found 341+ malicious skills)
- 40K+ internet-exposed instances found vulnerable
- Plaintext credential storage
- Complex setup; not beginner-friendly
- Founder departed for OpenAI; governance transition to non-profit still in progress

### Vercel Open Agents

**Strengths:**
- Complete, production-grade reference implementation (UI + agent + sandbox + GitHub)
- Security-conscious design (agent and generated code in separate security contexts)
- Durable workflows with pause/resume/retry and snapshot-based resumption
- Fork-friendly architecture designed for customization
- Modern TypeScript stack (Next.js, Bun, Turborepo, AI SDK 6)
- Backed by Vercel's infrastructure and ecosystem

**Weaknesses:**
- Heavy Vercel platform lock-in; significant re-engineering needed to run elsewhere
- Skills invocation issues (56% of cases, skills were never invoked in Vercel's own evals)
- Smallest community (~2K stars); still early-stage
- Template/reference app, not a polished end-user product
- TypeScript only
- Requires external services (PostgreSQL, Vercel account, GitHub App)

---

## Best For

| **Use Case** | **Best Choice** | **Why** |
|---|---|---|
| **Personal automation across messaging apps** | **OpenClaw** | 50+ platform integrations, heartbeat daemon, huge skill ecosystem |
| **Privacy-sensitive / air-gapped environments** | **Hermes Agent** | Fully local via Ollama, zero cloud dependency, MIT license |
| **Building production agent products with memory** | **Letta** | Most mature memory architecture, full APIs/SDKs, production-ready runtime |
| **Cloud-hosted coding agents on Vercel** | **Vercel Open Agents** | Purpose-built for this; durable workflows, sandbox isolation, GitHub integration |
| **Self-improving workflows over time** | **Hermes Agent** | Unique skill auto-generation that compounds across sessions |
| **Rapid prototyping with strong community support** | **OpenClaw** | Largest ecosystem, thousands of community skills, extensive tutorials |
| **Enterprise with compliance requirements** | **Letta** or **Hermes Agent** | Letta for structured memory control; Hermes for fully local deployment |
| **Security-critical deployments** | **Hermes Agent** | Zero CVEs vs OpenClaw's numerous critical vulnerabilities |

---

## Community Consensus (per Reddit/HN discussions)

A common developer setup emerging in 2026:
- **Claude Code** for IDE-based coding
- **Hermes Agent** for personal automation and learning
- **OpenClaw** or Slack-native bots for team-wide operations
- **Letta** when building agent products that need structured memory

---

## Summary

These four projects occupy different niches despite all being "AI agent frameworks":

- **OpenClaw** is the most popular and broadly capable personal assistant, but its security track record is concerning. Choose it for breadth of integrations and community size, but invest heavily in hardening.

- **Hermes Agent** is the most innovative in terms of self-improvement and learning. Choose it for workflows that repeat and compound, or when privacy/local execution is non-negotiable.

- **Letta** is the most architecturally mature for memory-first agent development. Choose it when building a product where structured, queryable, persistent agent memory is the core differentiator.

- **Vercel Open Agents** is the most focused -- it solves one problem well (cloud coding agents) with a clean, forkable implementation. Choose it if you're building on Vercel and want a coding agent you can customize.
