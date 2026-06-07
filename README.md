# AI Automation Portfolio — Madalin Stan

AI automation systems built with Claude API, n8n, Supabase, and MCP.
Each project is deployed, documented, and recorded in a Loom walkthrough.

**Stack:** Claude API (Anthropic) · n8n (self-hosted) · Supabase · TypeScript · React/Tailwind

---

## Projects

### 1. n8n MCP Server
**Make your n8n instance agent-controllable via Claude Desktop or any MCP client.**

An MCP server that exposes n8n as typed tools — list/inspect workflows and executions,
trigger workflows conversationally. Read-only by default, one explicit trigger tool.

- **Why it matters:** agents need a safe, typed interface to automation platforms.
  This is the tool layer that makes n8n agent-native.
- **Stack:** TypeScript · MCP SDK · n8n Public REST API · Zod
- **Repo:** [madalinstann/n8n-mcp-server](https://github.com/madalinstann/n8n-mcp-server)

---

### 2. Sofia — Real Estate AI Agent
**Conversational AI that qualifies real estate leads over Telegram.**

A single n8n workflow with a Claude tool-using agent at its core. Sofia chats with
prospects in Romanian, progressively extracts qualification data (budget, zone, urgency),
persists everything to Supabase, and notifies the human agent when a lead is sales-ready.

- **Why it matters:** shows agentic tool use in a real business context — not just chat,
  but structured data extraction + CRM writes + agent notification logic.
- **Stack:** n8n · Claude API (tool use) · Supabase · Telegram Bot API
- **Repo:** [madalinstann/sofia-real-estate-agent](https://github.com/madalinstann/sofia-real-estate-agent)

---

### 3. SODO AI Operating System
**Multi-agent system where Claude, Gemini-based, and custom agents coordinate autonomously.**

Built for my own business operations: task routing via Notion AI OS, automated morning
briefs, job pipeline scoring, Telegram delivery, and scheduled cron workflows — all
without manual triggers. Hermes (dispatcher) runs 24/7 on a Hetzner VPS.

- **Why it matters:** production system, not a demo. Demonstrates agentic orchestration,
  MCP server integration, multi-agent routing, and real ops automation at scale.
- **Stack:** n8n · Claude API · Supabase · MCP servers · Notion API · Telegram Bot API · Hetzner VPS
- **Architecture:**
  ```
  Telegram → Hermes (VPS) → classify intent
                          → route to Claude Code / Antigravity / Research
                          → write results to Notion AI OS
                          → deliver via Telegram
  ```
- *(Private codebase — available for walkthrough in interviews)*

---

## Skills Demonstrated

| Skill | Projects |
|---|---|
| Claude API — tool use / structured output | Sofia, AI OS |
| MCP server design | n8n MCP Server, AI OS |
| n8n workflow automation | Sofia, AI OS |
| Supabase (Postgres, RLS, Edge Functions) | Sofia, AI OS |
| Agentic orchestration (multi-agent) | AI OS |
| TypeScript | n8n MCP Server |
| Telegram Bot API | Sofia, AI OS |
| Self-hosted infra (VPS, cron) | AI OS |

---

## About

Madalin Stan — AI Automation Engineer based in Romania.
Building production-grade agentic systems with Claude API, n8n, and MCP.

[GitHub](https://github.com/madalinstann) · madalinstann@gmail.com
