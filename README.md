<div align="center">

# IMAS - IndiaMART AI Assistant

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-FB015B?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=for-the-badge)
![Tests](https://img.shields.io/badge/tests-11%20passing-2ea44f?style=for-the-badge)
![Stage](https://img.shields.io/badge/Stage%201-implemented-0969da?style=for-the-badge)

**Chat, knowledge, tickets and multi-provider AI for a marketplace. Safe by design.**

</div>

---

An AI layer on top of an IndiaMART-style marketplace database. Buyers chat to get answers and post requirements, admins control what the AI knows and which AI provider it uses, and every conversation is tracked as a ticket.

**Status:** Stage 1 (Knowledge Brain, Rules & Skills, AI Keys, Buyer Chat, Tickets) is implemented. Stage 2 (Supplier Chat, Email Assistant, Admin Console UI, full Safety suite) is not started.

## Architecture

```mermaid
flowchart TB
    subgraph CLIENT["Clients"]
        direction LR
        B["Buyer Chat"]
        S["Supplier Chat<br/><i>Stage 2</i>"]
        A["Admin Console<br/><i>API now, UI in Stage 2</i>"]
    end

    subgraph API["Express API"]
        direction LR
        CH["/api/chat"]
        AD["/api/admin"]
        SAFE["Safety layer<br/>injection check, redaction, JWT"]
    end

    subgraph BRAIN["AI orchestration"]
        direction LR
        PM["Prompt builder<br/>rules, skills, knowledge, corrections"]
        PR["Provider router<br/>priority order, auto fallback"]
    end

    subgraph LLM["AI providers"]
        direction LR
        G["Gemini"] --> O["OpenAI"] --> C["Claude"] --> R["OpenRouter"]
    end

    subgraph DB["MySQL"]
        direction LR
        CORE[("IndiaMART core<br/>suppliers, requirements,<br/>categories, plans, matches")]
        AIT[("AI system<br/>knowledge, rules, skills, keys,<br/>tickets, messages, logs, lessons")]
    end

    B --> CH
    S -.-> CH
    A --> AD
    CH --> SAFE --> PM --> PR --> G
    AD --> SAFE
    PM <--> AIT
    CH --> CORE
    PR --> AIT

    classDef client fill:#0969da,stroke:#0550ae,color:#fff
    classDef later fill:#6e7781,stroke:#57606a,color:#fff,stroke-dasharray: 4 3
    classDef api fill:#2ea44f,stroke:#1a7f37,color:#fff
    classDef safe fill:#d1242f,stroke:#a40e26,color:#fff
    classDef ai fill:#8250df,stroke:#6639ba,color:#fff
    classDef llm fill:#fb8500,stroke:#c26700,color:#fff
    classDef db fill:#bf3989,stroke:#99286e,color:#fff
    class B,A client
    class S later
    class CH,AD api
    class SAFE safe
    class PM,PR ai
    class G,O,C,R llm
    class CORE,AIT db
```

### Requirement flow (buyer confirmation is enforced in code)

```mermaid
sequenceDiagram
    actor Buyer
    participant API as Chat API
    participant AI as AI provider
    participant DB as MySQL
    Buyer->>API: "I need 500 LED bulbs in Delhi"
    API->>API: injection check, redact, draft requirement
    API->>AI: prompt + rules + knowledge + supplier directory
    AI-->>API: reply + extracted fields
    API-->>Buyer: asks for missing details
    Buyer->>API: name, email, phone
    API-->>Buyer: summary, "reply yes to confirm"
    Buyer->>API: "yes"
    API->>DB: INSERT requirement (only now)
    API->>DB: match suppliers (same city first, then plan priority)
    API-->>Buyer: requirement id + top matches
```

## Tech stack

| Layer | Technology | Why |
|---|---|---|
| Runtime / API | Node.js 18+, Express 4 | Simple, fast async I/O for chat |
| Database | MySQL 8 via `mysql2` (parameterized queries) | Matches the IndiaMART schema |
| Auth | JWT (`jsonwebtoken`) | Stateless admin access |
| Secrets | AES-256-GCM (`node:crypto`) | AI keys encrypted at rest |
| AI | Gemini, OpenAI, Claude, OpenRouter over plain `fetch` | No vendor lock-in, automatic fallback |
| Uploads | `multer` (memory, 5 MB cap) | Knowledge documents |
| Tests | `node:test` | No extra dependencies |

## Stage 1 features

| Feature | What it does |
|---|---|
| **Knowledge Brain** | Admin adds custom text, uploaded files (.txt .md .csv .json .html), web pages, or a sitemap. Each source can be included/excluded, re-synced (change detected by content hash), or deleted. Site pages in `website_pages` can be imported. |
| **Rules & Skills** | Admin-defined rules and step-by-step skills, enabled/disabled and versioned on every edit. They are injected into the AI prompt. |
| **AI Keys** | Gemini, OpenAI, Claude and OpenRouter keys stored AES-256-GCM encrypted, never returned in full, tested on save. Chat tries active keys in priority order and falls back to the next provider on failure. Keys in `.env` are used if none are stored. |
| **Buyer Chat** | Answers from the knowledge base and supplier directory, replies in English or Hindi, collects requirement details, and saves the requirement **only after the buyer confirms** (enforced in code, not by the AI). Then runs matching (same city first, then plan priority; closes at 7 accepts). |
| **Tickets** | Every chat is a ticket with messages, AI provider/model/tokens/cost, and a status (`open`, `answered`, `needs_human`, `closed`). Admins can list, read, reply and close. Admins can mark an AI answer bad and supply the correct one; it is used as a lesson in later chats. |

## Safety built into Stage 1

- Prompt-injection phrases are detected and answered with a canned reply (no AI call); the ticket is flagged `needs_human`. User text, knowledge and supplier data are passed to the AI as delimited data.
- AI replies are redacted for emails and phone numbers; stored ticket text is redacted too. Supplier contact details are never put in the prompt or the response.
- A ticket can only be continued with the `session_id` issued when it was created.
- Admin routes need a JWT. All SQL is parameterized. Web-page import blocks private/local addresses.
- AI never invents suppliers: it only sees the active-supplier directory from the database.

## Quick start

Requires Node.js 18+ and MySQL 8+.

```bash
npm install
cp .env.example .env        # set DB_*, JWT_SECRET, ENCRYPTION_KEY, ADMIN_*, and at least one AI key
npm run db:setup            # creates the imas database and all 14+ tables
npm run db:seed             # 5 categories, 3 plans, 30 suppliers, 20 requirements, matches
npm run dev                 # http://localhost:3000
npm test                    # no database needed
```

Add an AI key either in `.env` (`GEMINI_API_KEY` etc.) or through `POST /api/admin/keys`.

## API

Admin routes need `Authorization: Bearer <token>` from `POST /api/admin/login`.

```
POST /api/admin/login                      {email, password} -> {token}

GET/POST        /api/admin/knowledge       POST: {source_type: custom_text|page|sitemap, source_name, content|url} or multipart file
POST            /api/admin/knowledge/import-site-pages
PUT/DELETE      /api/admin/knowledge/:id   PUT: {included: boolean}
POST            /api/admin/knowledge/:id/sync

GET/POST        /api/admin/rules           {rule_text, enabled}
PUT/DELETE      /api/admin/rules/:id
GET/POST        /api/admin/skills          {skill_name, skill_description, steps: [string], enabled}
PUT/DELETE      /api/admin/skills/:id

GET/POST        /api/admin/keys            POST: {provider, api_key, model_name?, priority_order?}
PUT/DELETE      /api/admin/keys/:id
POST            /api/admin/keys/:id/test

GET             /api/admin/tickets         ?status=&channel=&user_type=&limit=
GET             /api/admin/tickets/:id
PUT             /api/admin/tickets/:id/status
POST            /api/admin/tickets/:id/messages
POST            /api/admin/messages/:id/mark-bad   {correct_answer}
GET             /api/admin/corrections

POST /api/chat/buyer                       {message, ticket_id?, session_id?}
```

Buyer chat example:

```bash
curl -X POST localhost:3000/api/chat/buyer -H "Content-Type: application/json" \
  -d '{"message":"I need 500 LED bulbs in Delhi"}'
# -> {"ticket_id":1,"session_id":"...","reply":"...","awaiting_confirmation":false}
# send ticket_id + session_id on the next message to continue the conversation
```

## Project layout

```
server.js            Express app
src/ai.js            provider calls, key fallback, usage logging
src/chatEngine.js    prompt building and requirement-draft helpers
src/knowledge.js     fetching, chunking, retrieval
src/safety.js        redaction and injection detection
src/crypto.js        AI key encryption
src/tickets.js       ticket helpers
src/routes/          admin.js, chat.js
matching/matcher.js  requirement-to-supplier matching
database/            schema.sql, sample-data.sql, setup.js
tests/               node --test suite
```

## Known limitations

- Requirement drafts are held in memory until confirmed, so a server restart loses unconfirmed drafts (confirmed requirements are in MySQL).
- Knowledge retrieval is keyword-based, not embeddings. PDF/DOCX upload is not supported yet.
- Matching notifies suppliers by status only; sending real emails belongs to Stage 2.
- Cost figures in `ai_logs` are estimates from fixed per-provider rates.
- The test suite covers logic and HTTP auth without a database; the full chat/DB flow has not been run against a live MySQL yet.

## Roadmap

- **Stage 2 (7 Dec):** Supplier chat (own listing and quotes only), email assistant with drafts, admin console UI and analytics, security test suite.

## License

MIT
