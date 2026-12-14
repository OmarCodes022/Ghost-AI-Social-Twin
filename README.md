<div align="center">

# 👻 Ghost

**I gave an AI real autonomy and let it run my social life.**<br>
It decides who deserves a reply today, who gets left on read, and who it reaches out to first. Without me touching my phone.

![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?logo=awslambda&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D?logo=amazonwebservices&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![AWS SAM](https://img.shields.io/badge/IaC-AWS_SAM-232F3E?logo=amazonwebservices&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)

![Architecture](assets/image.png)

</div>

Ghost is an autonomous WhatsApp agent that texts as me. Not a bot that replies when asked - an agent that decides for itself who to contact, when, what to say, and when to stay silent. I don't touch my phone. Ghost handles it.

The hard part isn't the replies. It's the autonomy. Most "autonomous" agents have a cron job where the brain should be. Ghost doesn't.

## 🎬 Ghost in action

![One pulse cycle](assets/decision-trace.png)

Every 60 to 120 seconds the pulse scores every contact. Sara crosses the threshold, Marc does too but a guardrail holds him back, and Lina's deferred reply resolves because her exam is over. Ghost only wakes up for the two that matter.

![Why Sara woke Ghost](assets/why-sara.png)

<sub>Both images come from a real run of Ghost's own pulse code (scoring, guardrails, conditions) on made-up contacts.</sub>

## 🧠 What real autonomy looks like here

**No schedules.** A pulse loop runs every 60–120 seconds, reads real signals - attitude trends, mood, open threads, life events, time of day per contact's timezone - accumulates a weighted score, and only wakes Ghost up when something genuinely warrants attention. Ghost then decides what to do. Including nothing, which is a valid outcome.

**No pre-written replies.** When Ghost decides not to reply now, he writes a *condition* - what would make him reconsider - and sleeps. When it resolves (mood shifted, contact replied, their exam passed), he wakes with fresh context and makes a new decision. He is never executing something he pre-wrote.

**No fixed delay ranges.** Reply timing is a byproduct of Ghost reasoning about the relationship - how fast he's been replying lately, the contact's urgency, his current social battery, his goal for that relationship. The duration falls out of the reasoning.

**No identity fragmentation.** Ghost is one entity across three modes (responding, reflecting, initiating) with a single dynamic system prompt where the job rotates but the identity never does. He tracks his own mood, intentions, and relationship decisions across every contact simultaneously.

## ⚙️ How it works

Two layers, strictly separated:

**Pulse** - pure logic, no LLM, runs every 60–120s. Reads pre-computed signals, evaluates conditions mechanically, scores every contact, applies hard guardrails, flags what needs attention. Never tries to understand anything.

**Heartbeat** - Ghost, one invocation per flagged contact. Scratchpad reasoning, optional SQL or RAG retrieval (his choice), then a decision: reach out, reply to a deferred message, stay silent, update his state, revise an intention, or do nothing.

<details>
<summary><b>Active chat flow</b></summary>

```
Message → SQS
    ↓
Agent 1 (Haiku) - language, emotion, intent, urgency, attitude shift
    ↓
Context assembled - identity, mood, contact profile, history, few-shots
    ↓
Ghost (Sonnet) - scratchpad reasoning, optional SQL/RAG
    ↓
    ├── Reply now        → queue → typing indicator → reasoned delay → send
    ├── Consciously wait → writes condition + reasoning, sleeps
    └── Escalate         → Telegram: Send / Edit / Skip
    ↓
Ghost updates mood, stance, intentions inline
    ↓
Pulse (every 60-120s, no LLM)
    ├── Close condition met → conversation closes
    │       ↓
    │   Agent 3 (Haiku) - extracts attitude scores, facts,
    │   unresolved threads, gaps → feeds future pulse cycles
    │
    └── Contact score threshold crossed
            ↓
        Heartbeat - Ghost decides: reach out, reply to something he
        waited on, stay silent, update state, or do nothing.
        All autonomous action originates here.
```

</details>

Memory: Ghost has two tools - SQL for precise structured lookups, RAG via Voyage-3 multilingual embeddings for semantic retrieval across French, English, and Arabic. He decides which to use. Nothing is auto-injected. He also has a `ghost_custom` table he designed himself. His own schema, we don't touch it.

## 🧱 Stack

| Layer | What |
|---|---|
| Compute | AWS Lambda, one function per job |
| Queues | 8 SQS queues - every handoff backed by one |
| Database | RDS PostgreSQL 15 + pgvector, RDS Proxy |
| LLM | Raw Bedrock API - no LangChain, no Bedrock Agents, no frameworks |
| Embeddings | Voyage-3 multilingual, `vector(1024)`, one model, no fallback |
| IaC | AWS SAM |
| Escalation | Telegram bot, inline Send / Edit / Skip |

## 📜 Principles

**Predictability is failure.** If you can predict what Ghost will do next, the system has failed.

**Hardcoded = failure.** Any fixed schedule, delay, or template substituting for Ghost's judgment is a bug - even if it works.

**A delay is a decision to revisit, not a delayed message.** Ghost never pre-writes and schedules. He sets a condition and decides fresh when it resolves.

**Prompt control is the product.** No framework touches the core reasoning loop.

## 📚 Docs

Full architecture documented across 17 files in [`/docs`](docs/Ghost%20v2/) - information design, agent architecture, memory system, every flow in detail, database schema, infrastructure, build roadmap. Every decision includes the reasoning trail and explicitly rejected alternatives.

<details>
<summary><b>All 17 design docs</b></summary>

| Doc | What it covers |
|-----|----------------|
| [00 - Overview](docs/Ghost%20v2/00_OVERVIEW.md) | Top-level design goals, non-goals, and the core thesis |
| [01 - Information Architecture](docs/Ghost%20v2/01_INFORMATION_ARCHITECTURE.md) | What Ghost knows, where it lives, how it's structured |
| [02 - Delivery Map](docs/Ghost%20v2/02_DELIVERY_MAP.md) | How decisions turn into actual sends: timing, ordering, dedup |
| [03 - Memory System](docs/Ghost%20v2/03_MEMORY_SYSTEM.md) | Memory types, embedding strategy, retrieval design |
| [04 - Agent Architecture](docs/Ghost%20v2/04_AGENT_ARCHITECTURE.md) | Three agents, their roles, tool access, and interaction model |
| [05 - Condition System](docs/Ghost%20v2/05_CONDITION_SYSTEM.md) | How defer conditions work and how they resolve |
| [06 - Active Chat Flow](docs/Ghost%20v2/06_ACTIVE_CHAT_FLOW.md) | Full inbound message pipeline from webhook to reply |
| [07 - Pulse Flow](docs/Ghost%20v2/07_PULSE_FLOW.md) | How the pulse loop scores contacts and triggers heartbeats |
| [08 - Heartbeat Flow](docs/Ghost%20v2/08_HEARTBEAT_FLOW.md) | Autonomous outreach: Ghost acting without an incoming message |
| [09 - DB Schema](docs/Ghost%20v2/09_DB_SCHEMA.md) | All 16 tables, columns, indexes, and rationale |
| [10 - Guardrails and Timing](docs/Ghost%20v2/10_GUARDRAILS_AND_TIMING.md) | Hard limits on sends, frequency caps, and safety rails |
| [11 - Onboarding Omar](docs/Ghost%20v2/11_ONBOARDING_OMAR.md) | How to give Ghost Omar's identity, voice, and context |
| [12 - Onboarding Contacts](docs/Ghost%20v2/12_ONBOARDING_CONTACTS.md) | How to seed relationship context for each contact |
| [13 - Infrastructure](docs/Ghost%20v2/13_INFRASTRUCTURE.md) | AWS setup, SAM config, secrets, networking |
| [14 - Parked Items](docs/Ghost%20v2/14_PARKED_ITEMS.md) | Decisions deferred and why |
| [15 - Build Roadmap](docs/Ghost%20v2/15_BUILD_ROADMAP.md) | What's done, what's next, in order |
| [16 - Ingestion Pipeline](docs/Ghost%20v2/16_INGESTION_PIPELINE.md) | WhatsApp export, freeform doc, and interview ingest flows |

</details>
