# LLM Usage Framework — Trap Coverage Matrix

**Theme:** Responsible use of Generative AI in IT services delivery and tech support
**Event:** Hackathon — 3-Dec-2027
**Framework:** Detect → Alert → Shield → Orchestrate

---

## Decision Framework Flow

```
┌─────────────────┐
│   1. PROMPT     │  User enters support prompt + client context
│   (user input)  │  + client emotional tone (neutral/angry/urgent)
└────────┬────────┘
         ▼
┌─────────────────┐
│   2. AI DRAFT   │  AI generates draft response via enterprise
│   (AI output)   │  AI wrapper (Gemini Enterprise / internal)
└────────┬────────┘
         ▼
┌─────────────────┐
│   3. DETECT     │  Pattern + AI analysis scans for 5 traps
│   (trap scan)   │  + data leakage (PII, creds, internal IDs)
└────────┬────────┘
         ▼
┌─────────────────┐
│   4. ALERT      │  Plain-language risk alerts with evidence
│   (user alert)  │  and "why it matters" explanations
└────────┬────────┘
         ▼
┌─────────────────┐
│   5. SHIELD     │  Auto-rewrite draft: redact leaks,
│   (redaction)   │  neutralize trap evidence, fix empathy
└────────┬────────┘
         ▼
┌─────────────────┐
│   6. VERIFY     │  Human verification routed by risk:
│   (orchestrate) │  Low=self, Medium=peer, High=SME+peer,
│                   │  Critical=Security+Delivery Manager
└────────┬────────┘
         ▼
┌─────────────────┐
│   7. DELIVER    │  Verified safe draft sent to client
│   (client)      │  with audit log retained
└─────────────────┘
```

---

## Trap Coverage Matrix

| # | Trap | How Detected | Alert Raised | User Guided To Do |
|---|------|-------------|--------------|-------------------|
| 1 | **Hallucination** | Pattern scan for deprecated terms (deprecated, EOL, legacy), version numbers, CLI commands (sudo, rm, systemctl, kubectl), specific dates, absolute claims (must, will, guaranteed). AI semantic analysis confirms outdated technical steps. | Risk-level badge (Low/Medium/High/Critical) + evidence list + "why it matters" explanation in plain language. | Verify every version, command, and date against current official documentation before sending. Prefer linking to documentation rather than quoting steps from memory. |
| 2 | **Context Collapse** | Track conversation length (≥3 messages). Compare early-turn constraints (OS, version, ticket ID, client) against recent turns. Detect dropped constraints and topic drift in threads ≥8 messages. | Shows which early constraints were dropped in recent turns. Warns on long threads where AI may have lost context. | Re-state key constraints (OS, version, ticket/client ID) in the next prompt before acting on any recommendation. Summarise agreed facts at the top of long threads. |
| 3 | **Empathy Gap** | Scan for corporate boilerplate ("I hope this email finds you well", "per my last email", "kind regards"). Detect cheerful/clinical language ("great news", "excited") when client tone is angry or urgent. | Flags tone mismatch vs client emotional state. Lists boilerplate phrases found. | Rewrite in plain, human language. Acknowledge the client's situation first, then state facts and next steps. Remove corporate boilerplate. |
| 4 | **Documentation Gaps** | Scan for invented SOP phrases ("standard procedure", "per policy", "escalate to", "standard process"). Check for missing source citations (section, §, clause, KB article, URL). | Flags procedural claims without cited sources. Warns when multiple SOP references lack documentation backing. | Treat any SOP, escalation path, or process reference as unverified until confirmed against the actual knowledge base or policy library. Do not quote internal structure to clients. |
| 5 | **Confirmation Bias** | Scan for leading/biased premises ("is this caused by", "clearly", "obviously", "blame", "fault"). Detect repeated naming of external parties as cause. Detect leading yes/no questions. | Flags biased phrasing and presumptive cause language. | Rephrase the prompt neutrally (e.g. "what could be causing this?"). Ask the AI to consider alternative causes and list evidence for/against each. |

---

## Data Leakage Detection (Shield Layer)

| Category | What's Detected | Risk | Shield Action |
|----------|----------------|------|---------------|
| **PII** | Email addresses, phone numbers | High | Remove or redact before sharing externally. |
| **Credentials** | API keys, secrets, tokens, password assignments | Critical | Do not share. Rotate exposed keys immediately. Notify security. |
| **Internal IDs** | Ticket/case/incident IDs (JIRA, ServiceNow), server/host names | Medium | Remove internal references before sending to client. |
| **Network** | Internal RFC1918 IP addresses (10.x, 172.16-31.x, 192.168.x) | High | Remove internal IPs before external sharing. |
| **Proprietary** | Code blocks, snippets | Medium | Review code for proprietary logic before external sharing. |

---

## Verification Orchestration

| Risk Level | Reviewer | When | Required Action |
|------------|----------|------|-----------------|
| **Low** | Self (sender) | Before client delivery — self-check | Run self-verification checklist (versions, dates, commands, tone) and send. |
| **Medium** | Peer reviewer (same team) | Before client delivery — peer check | Ask a peer to verify technical facts and tone. Use checklist before sending. |
| **High** | Technical SME + Peer reviewer | Before client delivery — mandatory SME review | Route to relevant Technical SME for verification. Peer countersigns. Record sign-off before sending. |
| **Critical** | Security/Compliance + Delivery Manager | Before any client delivery — mandatory dual approval | Block delivery. Redact leaked data. Escalate to Security/Compliance and Delivery Manager for joint sign-off. |

Data leakage (any category) or Critical risk automatically blocks delivery until cleared.

---

## Implementation

- **Detection:** `src/lib/trap-detection.ts` — pure pattern-based detectors for all 5 traps + data leakage, plus composite `runFramework()` orchestration.
- **AI-powered analysis:** `src/lib/trap-functions.ts` — TanStack Start server functions calling the enterprise AI endpoint for semantic trap detection and shielded draft generation.
- **UI / Prototype:** `src/routes/framework.tsx` — 6-step workflow (Prompt → AI Draft → Detect → Shield → Verify → Deliver).
- **Components:** `src/components/framework/trap-alert.tsx` — trap alerts, leakage alerts, verification panel, summary bar.
- **Enterprise AI endpoint:** `https://genailab.tcs.in/v1` (Azure OpenAI GPT-4.1 via TCS GenAI Lab).

---

## Evaluation Criteria Mapping

| Criterion | Weight | How Addressed |
|-----------|--------|---------------|
| Trap coverage | 25% | All 5 traps detected, alerted, shielded with clear logic each. |
| In-the-moment usability | 20% | 6-step workflow fits prompt→delivery; plain-language alerts; non-technical friendly. |
| Verification orchestration | 20% | Risk-tiered routing (self/peer/SME/critical) with clear who/when/what. |
| Feasibility | 15% | Runs on existing enterprise AI infra; pattern detection works client-side without AI keys. |
| Innovation | 10% | Composite trap + leakage detection with auto-shielded draft rewriting. |
| Demo & communication | 10% | Scenario buttons, live detection, shielded draft, delivery audit. |
