# CS Operations, Fraud Operations & API Support Portfolio

**Portfolio proposal | Actual experience separated from proposed demos | Synthetic data**

This portfolio translates my fintech operations background into practical playbooks for a CS Ops team supporting API-driven payments and digital assets. It does not name a target employer. Proposed cases are not represented as production work.

## Selected outcomes

- Built customer-support foundations for Brazil at a growing international payments company; managed 50+ business relationships and 80–100 weekly inquiries, helping reduce turnaround from four days to under one hour.
- Managed 110+ institutional and high-net-worth accounts across LATAM and the U.S. in digital-asset workflows, supporting onboarding and OTC activity.
- Supported 30+ institutional and enterprise onboardings and coordinated OTC and payment workflows.
- Reached 334% of a LATAM P2P quarterly volume target in three months and built a network of 40+ merchants and partners.
- Earlier support work included 65+ daily interactions and 98% QA; fraud operations included about 30 investigations per day.

## Founding-stage experience

### Higlobe — founding Customer Support / CS hire for Brazil
I joined while the Brazil support function was being built. I created a searchable FAQ from recurring customer questions, developed Zendesk macros, organized ticket classifications, and clarified escalation paths for cases requiring Compliance or Operations. The team handled 80–100 weekly inquiries across 50+ business relationships. These process improvements helped reduce turnaround from four days to under one hour. This was a founding-stage operator role; I was not a company founder.

### Bitso — first Fraud Operations analyst for Brazil
I began in KYC and moved into fraud operations as the local function was established. My work included manual profile and document review, transaction and device-pattern review, account actions when warranted, and escalation of complex cases. In KYC, I reviewed 60+ profiles a day; in fraud operations, I investigated about 30 cases a day. I was an early local team member, not a company founder.

## Tools & evidence sources
- **Used in my work:** Zendesk for customer tickets, macros, FAQ, classifications, and follow-up; Confluence for internal documentation and process references.
- **For the proposed ATO case:** Amplitude can help inspect product-event sequences, but it is only one signal. Pair it with approved authentication/session and MFA audit logs, transaction authorization records, beneficiary changes, ledger/provider state, and incident or release logs. Do not use analytics alone to label fraud or blame a customer.
- **Illustrative workflow tooling:** Slack for cross-functional escalation and Jira for trackable follow-up are examples for a demo; I am not claiming those as tools used in the cited Bitso/Higlobe cases.



## Project 1 — Crypto Scam Triage & Customer Protection
**Proposed training and workflow based on my fraud-operations experience; fictional scenario.** A customer reports a Telegram contact who persuaded them to send crypto to a wallet or connect to a fake investment site.

1. Acknowledge the report without blame; check immediate account/wallet safety; advise the customer not to send more funds or share codes, passwords, seed phrases, or private keys.
2. Secure platform access using approved controls; route possible account compromise to Fraud/Security.
3. Collect safe evidence through approved channels: transaction hash, network, asset, amount, time, destination address, account reference, and redacted screenshots.
4. Separate platform-held funds, on-chain transfers, transfers to another exchange, and self-custody transfers; each has a different owner and path.
5. Escalate a minimal evidence packet to Fraud/Security and, where policy permits, Compliance, the receiving platform, law enforcement, or an asset issuer.
6. Set a next update and explain limits. Never promise recovery: on-chain transfers can be irreversible and any hold or recovery depends on facts, the recipient, provider, asset, and lawful process.

**Demo:** scam intake checklist, customer macro, evidence form, owner map, and tabletop case. Measure safe triage and communication, not promised recovery.

## Project 2 — ATO Investigation: Customer, Shared Access, or Platform Issue?
**Proposed analytical framework. Amplitude can surface behavioral patterns; it cannot alone prove an account takeover or assign fault.**

Compare three hypotheses: unauthorized access; customer-authorized or family/friend shared access; platform or instrumentation error. Build a timeline from customer narrative and consent; login/session, device/browser, MFA and recovery, password/email/phone changes; Amplitude product event sequence; transaction authorization and beneficiary changes; ledger/provider state; and incident/release/API records.

Use outcome labels: confirmed unauthorized access; authorized/shared access; platform processing/instrumentation issue; or inconclusive/further review. A new device, IP, or analytics event is a signal, not proof of intent. Verify with approved security audit logs and transaction evidence, preserve alternatives, and have Fraud/Security/Compliance own decisions. Do not accuse the customer or family member.

**Demo:** synthetic side-by-side timelines for suspicious login + withdrawal, shared household device, and duplicate/failed request. Show what each signal supports, what it cannot establish, missing evidence, protective steps, and customer update.

## Project 3 — Funds Investigation & Fraud Communication
**Proposed process, not a claim of recovered funds.** Route unauthorized platform activity to account security and Fraud; on-chain scam transfers to evidence preservation and authorized external escalation; wrong-address/network sends to a technical irreversibility explanation and receiving-side inquiry if available; transfers to a partner/exchange to a time-sensitive approved escalation; and platform errors to Payments/Engineering reconciliation.

The customer update should be empathetic and neutral: what is confirmed, what is being checked, what action is available, who owns the next step, and when the next update will come. No blame, reimbursement or recovery guarantee, password/code request, seed phrase, private key, or other party's data.

## Project 4 — Zendesk FAQ, Macros & Ticket Taxonomy
**Based on work I performed in a founding-stage Brazil support operation.** Build a source-controlled FAQ from repeated questions; macros for approved recurring answers; and classifications that capture customer intent, urgency, product/rail, and owner. Suggested categories: onboarding/KYB; transfer/payment status; beneficiary; account access; fees/FX; API integration; scam/fraud; and general education.

Required case fields: customer impact, environment, status, time and time zone, request/transaction reference, evidence, owner, next action, and next update. Every macro should have an owner, source, approval/review date, language, and do-not-use criteria. Cases needing a manual compliance decision, RFI, frozen/rejected status, or policy interpretation go to Compliance; CS tracks handoff completeness and customer updates, not eligibility decisions.

**Real result to reference:** 80–100 weekly inquiries, 50+ business relationships, and turnaround reduced from four days to under one hour. Do not assign a separate metric to FAQ/macros unless measured.

## Project 5 — API Integration Readiness & Launch Desk
**Proposed, synthetic demo.** Public API patterns include customer/KYB onboarding; recipients and bank/crypto destinations; onramps, offramps, swaps, one-off payouts and FX; wallets, signers and policies; and webhooks. The exact availability of each feature must be checked before customer guidance.

Launch checklist: map customer → active KYB → recipient/destination → account/payment → webhook → reconciliation; confirm sandbox vs production host, key scope and headers; protect secrets; apply idempotency to create requests; validate rail/asset/network/capability compatibility; verify webhook signatures and deduplicate event IDs; handle retries/out-of-order events; reconcile to current resource state when an event is missing; and test success, delay, failure/return, duplicate, invalid network, webhook loss, and rate-limit scenarios before launch.

**Measures:** kickoff-to-first-successful-sandbox-flow, integration blockers by category, pre-launch test completion, first-30-day support contacts, and blocker resolution time. Baseline before targets.

## Project 6 — Payment Exception Desk & Webhook Reliability
For “where is my money?” capture safe customer/account and transaction references, rail/network, asset/currency, amount, timestamp/time zone, source/destination type, current status, trace/reference, customer impact, and actions taken.

Route 400 validation/config issues to API Support; 401/403 to safe environment/header/scope checks (never ask the user to paste a key); 429 to rate-limit guidance and controlled retry; accepted/pending to rail/provider status research; missing/duplicate/out-of-order events to signature check, event-ID deduplication, delivery-log review and current-state reconciliation; return/reversal or compliance hold to Payments or Compliance. Escalate suspected compromise to Fraud/Security. Give the customer confirmed facts, unknowns, owner, and next update—never promise a third-party settlement time.

**Demo:** delayed inbound, returned payout, and webhook out-of-order tabletop. **Measures:** time to triage/update, p50/p90 resolution, correct first routing, handoff completeness, event delivery lag/recovery, backlog age, and repeat exceptions.

## Project 7 — Internal Scam & Fraud Communications Training
**Proposed 30-minute module, to be approved by Fraud/Security and Compliance.** Teach common crypto scam patterns, Telegram/social-engineering red flags, ATO signals and uncertainty, safe evidence collection, account-protection/escalation triggers, what not to promise, and neutral customer communication. Include a role-play, decision map, answer key, and knowledge check.

## AI CS Ops Copilot — safe first version

**Purpose:** find the right procedure and assemble case context faster. The copilot drafts and recommends; a human decides and sends every customer message.

Workflow: redact sensitive data → classify ticket → retrieve approved FAQ/runbook → summarize confirmed facts and missing diagnostics → suggest priority/owner → draft response with source links → human review → log disposition for quality review.

First-version access: approved knowledge base, sanitized ticket text, synthetic sandbox examples, and read-only status lookup only if authorized. Hard limits: no transfers; no creating or changing recipients, destinations, accounts, wallets, policies, mandates, or API keys; no KYB approval or fraud adjudication; no production secrets/private keys; no unreviewed customer messages; no promise of funds recovery or settlement.

Escalate suspected scam/ATO, disputed/missing funds, frozen/rejected/manual KYB review, failed webhook signature, conflicting ledger/provider status, production incident, unsupported question, or low confidence. Test with synthetic cases for wrong key environment, scope, rate limit, idempotency conflict, KYB status mismatch, delayed/returned payment, duplicate/out-of-order event, wrong network, missing signer approval, and compromise. Score grounding, routing, privacy, escalation accuracy, unsupported claims, and time saved only in a human-reviewed pilot.

## Prompt Library — CS Ops Workbench

These prompts are curated from workflows developed in my career-preparation work. Use synthetic or properly redacted inputs.

**API ticket triage**
> Classify this redacted API ticket using only the evidence and approved docs. Return confirmed facts, safe missing diagnostics, next read-only check, owner, and concise customer update. Do not ask for API keys or invent endpoint behavior. Cite the source.

**Payment case summary**
> Turn this redacted timeline into a case brief: impact, rail/network, last confirmed state, timestamps/time zone, evidence, unknowns, owner, next action, and next update. Separate facts from hypotheses. Do not promise settlement or recovery.

**KYB status explanation**
> Explain the customer-level and verification-step statuses in plain English. State the next customer action, what only Compliance can decide, and what status must be verified in the approved read path. Do not infer approval from one event.

**ATO evidence review**
> Compare unauthorized takeover, customer-authorized/shared access, and platform error against this synthetic timeline. For each signal, explain what it supports and cannot prove. List missing audit evidence and human owner. Do not assign blame.

**Scam response draft**
> Draft an empathetic, nonjudgmental customer update using confirmed facts only. Explain protective steps and next checks. Do not promise recovery or request a seed phrase, key, password, or one-time code.

**Compliance handoff**
> Prepare a neutral escalation: decision needed, customer impact, timeline, evidence, missing information, actions taken, and owner. Do not decide eligibility or recommend approval.

**Zendesk macro audit**
> Review this macro for clarity, accuracy, privacy, tone, unsupported promises, next step, and update expectation. Rewrite concise American English; identify category, trigger, owner, source, and review date.

**Weekly metrics review**
> Analyze this anonymized dataset by category, priority, language, and owner. Calculate median/p90 first response and resolution; separate active handling time from external wait; show aging, repeat contacts, routing accuracy, and handoff completeness. Flag data limits; propose three experiments without claiming causation.

**STAR story builder**
> Turn only these verified notes into a concise first-person STAR interview answer. Separate my real result from a proposed approach. Add no tools, metrics, titles, or ownership. Flag gaps.

## Time management & metrics

Example day: morning queue/incident scan; protected investigation and escalation block; onboarding and partner follow-ups; focused FAQ/macro maintenance; afternoon aging review; end-of-day handoff with owner and next update. Reserve capacity for incidents and batch low-risk work.

Priority guide, subject to the official policy: P0 suspected compromise/security or broad outage; P1 funds availability, production-blocking API issue, or materially blocked onboarding; P2 integration/config friction; P3 how-to/documentation. Prioritize risk and impact, not customer tone alone.

Scorecard: first meaningful response (FRT); p50/p90 resolution; active handling vs external wait; backlog aging; repeat/reopen rate; correct-first-routing; handoff completeness; KYB stage time and RFI follow-up; payment exceptions by rail; webhook lag/recovery; CSAT; and FAQ/macro helpfulness. Collect a 2–4 week baseline, segment by complexity, and then set realistic targets—do not invent SLAs or savings.

## Integrity & scope

Selected outcomes and founding-stage support/fraud work above describe my real experience and supplied metrics. API workflows, scam/ATO case studies, training, dashboard logic, and the AI copilot are proposals or synthetic demos, not completed production implementations. I was an early operator/team member, not a company founder. Do not include customer secrets, live transaction records, bank details, or private partner contacts in the portfolio.
