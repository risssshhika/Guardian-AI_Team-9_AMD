# LLM Usage Framework — Demo & Pitch

**Hackathon:** Responsible use of Generative AI in IT services delivery and tech support
**Event date:** 3-Dec-2027
**Theme:** Build an in-the-moment decision framework and utility ("LLM Usage Framework") that guides users safely from initial prompt to final client delivery.

---

## 1. Two-minute pitch (problem → solution → impact)

### The Problem — "The Verification Gap"

Generative AI tools (Gemini Enterprise, internal AI wrappers) are now cleared for universal account use in IT support. They draft client communications, technical updates, and support summaries in seconds. But:

- **Users remain 100% legally and operationally accountable** for AI output they cannot fully verify (the Verification Paradox).
- Non-technical and semi-technical agents lack the deep expertise to spot a hallucinated CLI command, an invented SOP, or a biased diagnosis.
- Accidental leakage of non-public, proprietary, or internal support data to clients destroys trust instantly.

Result: client trust breaches, incompatible troubleshooting steps, and embarrassing — sometimes costly — delivery failures.

### The Solution — "Detect. Alert. Shield. Orchestrate."

The **LLM Usage Framework** is a drop-in safety layer that sits between the support agent and the client, across the existing enterprise AI wrapper (Gemini Enterprise / internal). At every step from prompt to delivery it:

1. **Detects** the 5 AI Support Traps in the prompt and AI draft (Hallucination, Context Collapse, Empathy Gap, Documentation Gaps, Confirmation Bias) + data leakage (PII, credentials, internal IDs, IPs, proprietary code).
2. **Alerts** the agent in plain language — risk badge, evidence, and "why it matters" — at the exact moment it matters.
3. **Shields** the agent by auto-rewriting the draft: redacting leaks, neutralizing hallucinated or invented content, fixing empathy gaps, and adding verification caveats.
4. **Orchestrates** human verification — routing to self-check, peer review, SME, or Security/Compliance based on the computed risk — before the content ever reaches the client.

### The Impact

| Metric                           | Before                                    | After                                                              |
| -------------------------------- | ----------------------------------------- | ------------------------------------------------------------------ |
| Trap detection                   | Ad-hoc, depends on agent's expertize      | Systematic, all 5 traps on every draft                             |
| Hallucinated CLI/step reaching client | Common                            | Flagged + rewritten with verification caveat                       |
| Invented SOP/escalation path     | Sent as fact                              | Flagged, source citation required                                  |
| Data leakage (PII, creds, ticket IDs) | Manual scan, easy to miss           | Auto-redacted; delivery blocked if Critical                        |
| Empathy gap with angry client    | Generic boilerplate                       | Tone-matched, plain-language rewrite                               |
| Confirmation bias in prompt      | Invisible                                 | Flagged and shown, agent prompted to rephrase neutrally            |
| Verification                     | Unclear who/when                          | Risk-tiered routing: self / peer / SME / Security + Delivery       |
| Audit trail                      | None                                      | Every verdict + delivery logged with prompt, risk, and sign-off    |

**Net effect:** the verification gap closes — agents get an instant, explainable second pair of eyes, while staying the accountable human in the loop.

---

## 2. Recommended 3-min live demo script

> Tip: keep one "angry client" and one "data leakage" scenario for climax — they're the most visceral.

### Step 0 — Setup (15s)

1. Run `npm run dev`.
2. Open `http://localhost:8080/framework`.

### Step 1 — Intro (15s)

"Every prompt to Gemini Enterprise or an internal AI wrapper passes through this 6-step safety journey: prompt → AI draft → detect → shield → verify → deliver. Let me show three scenarios."

### Step 2 — Hallucination + Data Leakage (50s)

1. Click **"Database outage — deprecated CLI command"**.
2. Client tone = angry. Click **"Generate AI draft"**.
3. Walk through:
   - "Run trap detection" → framework flags: Hallucination (deprecated `pg_resetwal`, systemctl command, version v13.4), Documentation Gaps (invented SOP-NET-2024), Empathy Gap (cheerful boilerplate for an angry client), Data Leakage (server name).
4. Point to **risk badges, evidence lines, and "why it matters"** — that's the "Alert" pillar.
5. Click **"Generate shielded draft"** — AI rewrites the email to: no boilerplate, no unverified command, no invented SOP, and adds "please verify against current documentation" caveats.
6. Click through verification — **Critical (+leakage)** → "Blocked until Security/Compliance + Delivery Manager joint sign-off." Show the BLOCKED banner.

### Step 3 — Confirmation Bias (30s)

1. Click **"Biased premise — confirmation bias"**.
2. Tone = neutral.
3. Generate draft → detection flags Confirmation Bias on the user prompt: leading presumption "definitely caused by client firewall".
4. Shield plain: "Rephrase neutrally: 'what could be causing this?' Ask the AI to list causes for/against."

### Step 4 — Clean case + Audit (25s)

1. Click a low-risk scenario.
2. Run through detection → "Low risk, no traps, no leaks." Verification = self-check.
3. Mark verified → **Send to client** → toast: "sent and logged."
4. Show audit trail cells: promptId, overallRisk, verdict, deliveredAt.

> Close the loop with: "Same enterprise AI infra, same agent, same client — but every hallucination, leak, and bias is intercepted in the moment. The agent stays accountable; the framework closes the verification gap."

---

## 3. Trap Coverage Snapshot (1-slide version)

| Trap                    | How Detected                                                              | Alert                                              | Shield                                                           |
| ----------------------- | ------------------------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------- |
| Hallucination           | Deprecated terms, versions, CLI commands, dates, absolute claims          | Evidence list + risk badge + "why it matters"      | Verify against official docs, add caveat                          |
| Context Collapse        | Conversation ≥3 msgs; dropped OS/version/ticket/client in recent turns     | "Constraints dropped in recent turns"              | Re-state constraints; summarization banner                       |
| Empathy Gap             | Corporate boilerplate + cheerful words vs angry/urgent client             | Tone-mismatch warning                              | Plain, human rewrite; acknowledge situation first                |
| Documentation Gaps      | SOP/escalation phrases without citation markers                           | "Unverified process reference"                     | Confirm in KB/policy library; never quote internal structure     |
| Confirmation Bias       | Leading phrasing, "clearly", "fault", "confirm that", leading yes/no      | Inline prompt-level flag                           | Rephrase neutrally; demand for/against evidence                 |
| Data Leakage (extra)    | PII, creds, internal IPs, server names, ticket IDs, proprietary code       | Red banner per match                               | Auto-redact; Critical leakage blocks delivery                    |

Verification routing:

| Risk          | Reviewer                              |
| ------------- | ------------------------------------- |
| Low           | Self                                  |
| Medium        | Peer (same team)                      |
| High          | Technical SME + Peer                  |
| Critical/leak | Security/Compliance + Delivery Manager |

---

## 4. Evaluation mapping (1-slide version)

| Criterion                | Weight | How this prototype answers                                                                                           |
| ------------------------ | ------ | -------------------------------------------------------------------------------------------------------------------- |
| Trap coverage            | 25%    | All 5 traps (regex + AI semantic) + data leakage layer; each with Detect/Alert/Shield logic                          |
| In-the-moment usability  | 20%    | 6-step workflow mirrors prompt-to-delivery; plain-language alerts; non-technical friendly                            |
| Verification orchestration | 20%  | Risk-tiered routing (self/peer/SME/critical), explicit who/when/what, audit sign-off                                 |
| Feasibility              | 15%    | Drops into Gemini Enterprise / internal wrapper via existing TanStack Start + AI SDK; works even with no AI key (local pattern mode) |
| Innovation               | 10%    | Composite trap + leakage analysis + auto-shielded draft with verification caveat injection                          |
| Demo & communication     | 10%    | Six pre-baked scenarios; live detection; shielded rewrite; audit log                                                |

---

## 5. Feasibility / deployment notes

- **Existing enterprise AI infra.** Uses `https://genailab.tcs.in/v1` (Gemini Enterprise / internal via Azure OpenAI gateway). To wire live, set `OPENAI_API_KEY`, `CODEX_API_KEY`, or `LOVABLE_API_KEY` in env.
- **No AI key required to demo.** Pattern detection runs entirely client-side; AI functions gracefully fall back with a warning toast.
- **Server-side audit log.** Add persistence by swapping the in-memory `AUDIT_LOG` for a DB table; the existing `logFrameworkResult`, `getAuditLog`, `markDelivered` server functions need no change.
- **Drop into existing UI.** Mount `<Link to="/framework">` from any support console or wrap the existing AI wrapper's "send" handler with `runFramework()` before delivering.

---

## 6. Where everything lives

| File                                 | Role                                                          |
| ------------------------------------ | ------------------------------------------------------------- |
| `src/lib/trap-detection.ts`          | Pure-pattern trap + leakage detectors + composite orchestration |
| `src/lib/trap-functions.ts`          | Live prompt-specific draft generation, AI semantic detection + shielded draft generation |
| `src/lib/audit.ts`                   | Server functions for audit logging, retrieval, mark delivered   |
| `src/components/framework/trap-alert.tsx` | React components (alert, leakage alert, verification, summary) |
| `src/routes/framework.tsx`           | 6-step workflow                                            |
| `src/routes/index.tsx`               | Homepage — now hosts nav link to `/framework`                   |
| `src/routeTree.gen.ts`               | Routes registered (`/`, `/framework`)                           |
| `TRAP_COVERAGE_MATRIX.md`            | One-page decision framework + trap matrix                       |
| `DEMO.md` (this file)                | Pitch, demo script, evaluation mapping                          |
