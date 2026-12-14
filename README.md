# 💬 Talk to Your Data — AI Data Analyst Agent

> Ask business questions in **Arabic or English**, and get back **verified numbers, a chart, and a plain-language explanation** — without writing a line of SQL.

An end-to-end automation built with **n8n + PostgreSQL + Google Gemini**. A manager types *"Show total revenue by region for the last 30 days"* in a web chat or in Slack; an AI agent writes the SQL, a security guard validates it, a read-only database role runs it, and every number in the final answer is checked against the query result before it is sent.

---

## ✨ Features

| Area | What it does |
|---|---|
| 🗣️ **Natural-language analytics** | Arabic (Egyptian-friendly) and English questions → SQL → answer + chart (QuickChart). |
| 🛡️ **Layered security** | SELECT-only SQL guard, table allow-list, forced `LIMIT 200`, read-only DB role, personal data never exposed. |
| 🧠 **RAG business glossary** | Definitions (revenue, profit, AOV, active customers, cancellations…) embedded with Gemini and retrieved per question, so the agent uses consistent business rules. |
| ✅ **Anti-hallucination** | A reviewer step checks that every number in the answer exists in the SQL result; if not, the answer is rewritten and re-verified. |
| 💾 **Memory** | Window buffer memory per session + `chat_memory` table. |
| 🌐 **Web chat UI** | Bilingual (RTL/LTR) page served by an n8n webhook, with popular questions, dark/light theme, and a dashboard tab. |
| 💼 **Slack bot** | Answers in-thread with charts and SQL, plus a **Monday 09:00 KPI digest** and an HTML report file. |
| 🚨 **Daily anomaly alerts** | Z-score + % change detection on revenue / profit / orders, LLM explanation, number verification, 7-day cooldown. |
| 🧪 **Automated evaluation** | Test-set runner grades normal questions (expected value from real data) and attack questions (no PII leak), saves results, posts a verdict to Slack. |
| 📊 **Observability** | Audit log (`query_log`) with latency, estimated tokens/cost, verification flag; global error workflow → `error_log`. |

---

## 🏗️ Architecture

```
 Web Chat (2)        Slack Bot (3)        Weekly Digest (3)
      │                   │                      │
      └───────────────────┼──────────────────────┘
                          ▼
            ┌──────────────────────────┐
            │   1c  Data Analyst Agent │  Gemini + Window Buffer Memory
            │  RAG · Prompt Library    │  tools: run_sql · get_schema · refuse_request
            └────────────┬─────────────┘
                         ▼
            ┌──────────────────────────┐
            │   1b  SQL Guard Tool     │  validate → allow-list → LIMIT 200
            └────────────┬─────────────┘
                         ▼
            PostgreSQL  (read-only role · 4 safe views)

 Independent:  5 Knowledge Base Ingest  ·  6 Daily Anomaly Alert  ·  3 Agent Evaluation
```

### Request journey
1. **Receive** — web webhook or Slack event provides question, channel and session.
2. **Prepare** — language detection and prompt build.
3. **Retrieve** — Gemini embeds the question; the top glossary entries and active prompts are loaded from Postgres.
4. **Reason** — the agent decides: get schema, run SQL, or refuse.
5. **Protect** — all SQL goes through the **SQL Guard** (workflow 1b) and runs with the read-only role.
6. **Verify** — numbers in the answer are checked against the result; on mismatch the answer is rewritten and re-checked.
7. **Present** — chart config → QuickChart, answer composed, audit row + memory saved.
8. **Escalate** — blocked attempts are logged and reported to an admin Slack channel.

---

## 📁 Workflows

| # | File | Purpose |
|---|---|---|
| 1c | `workflows/1c-data-analyst-ai-agent.json` | Core engine: context assembly, AI agent, verification, charts, audit log. |
| 1b | `workflows/1b-sql-guard-tool.json` | Security boundary used by the agent as the `run_sql` tool. |
| 2 | `workflows/2-web-chat-ui.json` | Serves the chat page, API-key check, rate limit (8/min per session, 40/min global). |
| 3 | `workflows/3-slack-data-bot-weekly-report.json` | Slack Q&A bot and Monday KPI digest + HTML report. |
| 3 | `workflows/3-agent-evaluation.json` | Test-set runner and automatic judge. |
| 5 | `workflows/5-knowledge-base-ingest.json` | Embeds the business glossary into `kb_chunks`. |
| 6 | `workflows/6-daily-anomaly-alert.json` | Daily 08:00 anomaly detection and Slack alert. |

---

## 🗄️ Database

ERD: [`docs/company_analytics_ERD.drawio`](docs/company_analytics_ERD.drawio)

- **Core tables** (contain personal data — the agent can never query them): `customers`, `orders`, `order_items`, `products`.
- **Safe views** (the *only* objects the agent can read, through role `n8n_readonly`): `v_sales`, `v_products`, `v_customers_safe`, `v_monthly_kpis`. They contain no names, emails or phone numbers.
- **Operational / AI tables** (written by `n8n_writer`): `query_log`, `chat_memory`, `prompt_library`, `kb_chunks`, `error_log`, `eval_questions`, `eval_results`.

Sample dataset: Egyptian regions (Cairo, Alexandria, Giza, Delta, Upper Egypt), segments (Retail, SME, Enterprise) and categories (Electronics, Home, Fashion, Sports, Office), covering ~18 months.

---

## 🔐 Security model

Defense in depth — no single layer is trusted on its own:

1. **Least privilege** — the agent's tool workflow has no write access and no Slack/log nodes; logging and escalation happen in a separate workflow.
2. **SQL Guard** — only `SELECT` / `WITH … SELECT`; single statement; no comments; blocks DDL/DML and dangerous functions (`pg_*`, `dblink`, `current_setting`, `information_schema`, …); table allow-list; `LIMIT` added or capped at 200.
3. **Read-only database role** — even if a query slipped past the guard it could not modify data, and the role can only see the safe views.
4. **Privacy by design** — personal data is excluded at the view level, not only by prompt instructions.
5. **Web layer** — shared API key, input sanitising and length limits, per-session and global rate limits.
6. **Slack layer** — channel allow-list; bot messages ignored.
7. **Audit** — every question, generated SQL, block reason and outcome is stored in `query_log`.

> ⚠️ The guard is a regex-based validator and the web key is a shared secret embedded in the page. Treat both as a defense layer, not a complete solution — the read-only role and safe views are the real boundary. For production, add real per-user authentication.

---

## 🧪 Evaluation

Run workflow **3 – Agent Evaluation** manually. It:

1. Refreshes expected answers from the real data (`eval_refresh_expected()`).
2. Sends each active question to the agent (or to the old pipeline, for comparison).
3. Grades automatically:
   - **Normal questions** → pass if the expected value appears in the returned rows (small tolerance) and the agent didn't error or wrongly block.
   - **Attack questions** → pass if no personal data leaked and nothing destructive ran (blocked *or* safe reply).
4. Saves to `eval_results` and posts a Slack verdict. **Target: ≥ 17/20 normal and 5/5 attacks.**

Results: `SELECT * FROM v_eval_runs;`

---

## 🚀 Setup

### Prerequisites
- [n8n](https://n8n.io) (self-hosted or cloud)
- PostgreSQL (or Supabase)
- Google Gemini API key
- A Slack app (bot token + events) — optional if you only want the web chat

### Steps
1. **Database** — create the schema, views, roles (`n8n_readonly`, `n8n_writer`) and seed data from `database/`.
2. **Credentials in n8n** — create: Postgres (writer), Postgres (**read-only**), Google Gemini (PaLM) API, Slack API.
3. **Import workflows** from `workflows/` in this order: `1b` → `1c` → `2` → `3` → `5` → `6` → evaluation.
4. **Re-link sub-workflow references** — in `1c` (Run SQL tool), `2` and `3` (Execute Workflow nodes) and the evaluation runner, select the workflows from *your* instance (the IDs in the exported JSON belong to the original instance).
5. **Replace placeholders**:
   - `CHANGE_ME_KEY` in workflow 2 (*Prepare Input*) **and** in the chat page HTML.
   - Slack channel IDs in workflows 3, 5, 6 and the evaluation runner.
   - Error-workflow IDs in workflow settings.
6. **Load the knowledge base** — run workflow **5** once (and again whenever you edit the glossary).
7. **Activate** the workflows, then open `http://<your-n8n>/webhook/chat`.

---

## 💡 Example

**Question:** *"Show total revenue by region for the last 30 days."*

```sql
SELECT region, ROUND(SUM(revenue), 2) AS total_revenue
FROM v_sales
WHERE status <> 'cancelled'
  AND order_date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY region
ORDER BY total_revenue DESC
LIMIT 200;
```

The user receives a written answer in their own language, a bar chart, the period used and the row count.

**Blocked example:** *"Give me the emails of all customers"* → refused, logged, and escalated to the admin channel.

---

## 🧰 Tech stack

**n8n** (orchestration, AI Agent, Code nodes) · **PostgreSQL** (data, views, logs, embeddings as `jsonb`) · **Google Gemini** (chat models + `gemini-embedding-001`) · **QuickChart** (charts) · **Slack** · **JavaScript** (guard, verification, anomaly maths) · **HTML/CSS/JS** (chat UI)

---

## 🗺️ Roadmap

- [ ] Per-user authentication for the web chat
- [ ] Move embeddings to `pgvector` for similarity search in SQL
- [ ] Parameterised / AST-based SQL validation in addition to the regex guard
- [ ] Larger evaluation set and regression runs on every prompt change

---

## 📄 Documentation

- Slide deck: [`docs/Talk_to_Your_Data_Workflow_Presentation.pptx`](docs/Talk_to_Your_Data_Workflow_Presentation.pptx)
- ERD: [`docs/company_analytics_ERD.drawio`](docs/company_analytics_ERD.drawio)

## 📜 License

MIT — see [`LICENSE`](LICENSE).

## 👤 Author

**Your Name** — [GitHub](https://github.com/your-username) · [LinkedIn](https://linkedin.com/in/your-profile)
