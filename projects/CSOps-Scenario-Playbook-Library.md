# Customer, Fraud & Payments Operations — Scenario Playbook Library

**Reviewer guide:** real work is identified as historical evidence; all customer scenarios, scripts, routing maps, and controls below are fictional demonstrations. They do not represent actual customer incidents or production procedures. Replace every proposed action with the employer's approved policy before use.

## Career evidence these playbooks build on

- **Founding-stage support operations in Brazil:** helped establish customer support, built an FAQ from repeated questions, created Zendesk macros and ticket classifications, and clarified operational/compliance handoffs. Context: 50+ business relationships, 80–100 weekly inquiries, and turnaround improved from four days to under one hour.
- **Early Brazil Fraud Ops team member:** began in KYC, then reviewed profiles/documents and transaction/device patterns; approximately 60+ KYC profiles/day and 30 fraud investigations/day. This was an early operator role, not company founding.
- **High-volume customer operations:** 65+ daily customer interactions and 98% QA in a prior support role.
- **Institutional account management:** 110+ institutional/HNW accounts across LATAM and the U.S.; onboarding, OTC, and payment workflows; 30+ institutional/enterprise onboardings.
- **LATAM P2P business development:** achieved 334% of quarterly volume target in three months and developed 40+ merchant/partner relationships.

These results are the real evidence. Cases below show how I would apply that experience; scenario details and outcomes are illustrative unless explicitly listed above.

## Playbook format

For each case: confirm the customer's impact, establish facts and unknowns, protect the account or payment where authorized, route a complete evidence packet to the right owner, send a neutral update with a next-update time, and record the final disposition. Never ask customers for passwords, one-time codes, seed phrases, private keys, or full payment credentials. Never promise a recovery, a bank settlement time, a fraud finding, or a compliance decision.

---

## 1. Crypto scam reported through Telegram

**Historical anchor:** fraud/KYC operations and manual investigation experience. **Demo:** synthetic social-engineering report.

**Situation:** Customer says a Telegram account posing as a project representative promised investment returns and directed them to a wallet or fake site.

1. **Stabilize:** respond without blame; ask whether the customer shared login credentials, a one-time code, seed phrase/private key, or connected a wallet; advise them to stop sending funds and use official support channels.
2. **Protect:** if an exchange account may be compromised, send the case to Fraud/Security for approved session protection and account controls. Do not ask the customer to expose secret material.
3. **Capture:** record event times/time zone, platform account reference, asset, chain/network, amount, transaction hash, destination address, site/domain or Telegram handle, wallet connection/approval details if relevant, and redacted screenshots.
4. **Classify the money path:** internal account balance; pending exchange withdrawal; confirmed on-chain transfer; transfer to another custodial platform; or self-custody wallet. The owner and possible remedies differ.
5. **Escalate:** provide the minimum necessary facts to Fraud/Security, Payments, Compliance, or an authorized receiving platform. Contact law enforcement or an issuer only through policy-approved channels.
6. **Update:** distinguish confirmed facts from investigation; state owner, next action, and next update time. Explain that confirmed on-chain transfers are generally final and recovery is not guaranteed.

**Customer macro (illustrative):** “I’m sorry this happened. Please stop communicating with the account that contacted you and do not send more funds or share any codes or wallet recovery information. I’ve recorded the transaction details you provided and routed the case to the appropriate team. I can’t promise recovery, but I’ll update you by [time] with the next confirmed step.”

**Closure measures:** time to safety advice; completeness of evidence; correct first routing; update kept; recovery expectations accurately set. Do not score the team on funds recovered when the receiving network or platform controls the outcome.

## 2. ATO allegation: unauthorized access, shared access, or platform issue

**Historical anchor:** fraud investigation experience. **Demo:** synthetic evidence review. **Tool boundary:** Amplitude is a proposed source for product-event sequence, not proof and not a claimed historical tool.

### Evidence sequence

1. Build an event timeline in one time zone: customer report; login/session and device/browser; MFA/recovery; contact detail or password changes; beneficiary creation/edit; transaction authorization; ledger movement; provider/network state; and known product releases/incidents.
2. Use Amplitude or an equivalent analytics view to ask what user-facing product events occurred and in what order. Confirm critical events in authoritative authentication, audit, transaction, and ledger records.
3. Compare three hypotheses without anchoring: unauthorized account takeover; customer-authorized or family/friend shared access; and a platform, duplicate-request, or instrumentation issue.
4. Treat a new device, IP, location, or analytics event as a lead, not a conclusion. Shared devices, VPNs, carrier changes, clock offsets, retries, and event duplication can mislead.
5. Ask Fraud/Security to decide security disposition; Payments/Engineering to reconcile platform behavior; Compliance to decide restricted-account questions where policy requires it.

| Signal | May support | Does not prove by itself | Next check |
|---|---|---|---|
| New device/session | Access changed | Who operated the device or intent | Auth logs, MFA, session continuity, customer confirmation |
| Transfer after login change | Possible compromised session | Unauthorized control | Authenticated approval, beneficiary history, step-up verification logs |
| Family member recognizes device | Possible shared access | Customer authorized this specific transfer | Timing, consent, authenticated transaction evidence |
| Duplicate analytics event | Retry or instrumentation issue | Duplicate ledger movement | Idempotency/request IDs, ledger entries, provider state |

**Customer language:** “I understand why this activity concerns you. I’m checking the sign-in, verification, and transaction records with our security team. I can’t determine from a device or location signal alone who initiated the activity; I’ll share the next verified update by [time].”

**Outcomes:** confirmed unauthorized access; customer-authorized/shared access; confirmed processing or instrumentation issue; or inconclusive/escalated. Keep “inconclusive” available and preserve the evidence trail.

## 3. “I can’t find my crypto” after withdrawal

**Demo:** wrong network, missing memo/tag, pending network, or wrong-address possibilities.

1. Ask for a safe transaction reference/TxID, asset, sending and receiving platforms/wallets, network selected, time, amount, and whether the sender status is pending, failed, or completed. Do not request credentials or seed phrases.
2. Check whether the withdrawal was submitted, approved, broadcast, confirmed, returned, or still pending in the sending platform's authoritative status.
3. Compare the destination's supported asset/network and any required memo/tag. A successful transaction on one chain may be invisible in a wallet set to another chain.
4. If sent to a custodial destination, direct the customer to the receiving platform with TxID and required deposit details; only that platform can determine whether it can credit/recover a deposit.
5. If wrong address or unsupported network is confirmed on-chain, explain finality plainly. Do not claim the sending platform can reverse a completed blockchain transfer.
6. If ledger shows a debit but no matching broadcast/provider record, route to Payments/Engineering reconciliation as a possible platform discrepancy.

**Routing:** pending withdrawal → Payments; network/memo mismatch → receiving platform and technical support; wrong address → explain limits, preserve evidence, escalate only if an authorized path exists; ledger/provider mismatch → incident/reconciliation owner; possible account compromise → Fraud/Security.

## 4. Scam alert before withdrawal: customer insists recipient is legitimate

**Demo:** customer reports a known person or investment contact; risk prompt has fired.

1. Do not override a control or shame the customer. Ask a small number of open questions about how they met the recipient, what was promised, whether anyone is coaching them live, and whether they were asked to install remote-access software or keep the transfer secret.
2. Check internal risk indicators through approved tooling and policy. Customer support does not label an address or person criminal based on a single signal.
3. If the transaction is not yet submitted and policy allows, explain the warning and offer time to verify via a separately sourced contact method.
4. If a control is mandatory, explain the required review without suggesting workarounds. Route the case to the authorized risk owner.
5. If funds have already moved, shift to the scam-intake playbook and preserve the transaction evidence.

**Quality check:** customer's agency respected; no sensitive data requested; no unsupported accusation; control followed; next step clear.

## 5. Cross-border payment pending at a partner bank

**Historical anchor:** cross-border payments and founding-stage customer support; 50+ business relationships and 80–100 weekly inquiries. **Demo:** payment status exception.

1. Capture transfer reference, amount/currency, initiation time/time zone, originating and beneficiary country, rail/provider, beneficiary-name match status, and customer impact.
2. Establish last confirmed state: initiated, internal review, sent to provider, accepted by partner, pending settlement, returned, or credited. Do not equate “sent to partner” with “credited to beneficiary.”
3. Check the approved internal dashboard/API/provider status and any return or repair reason. Separate expected processing time from actual SLA and external partner wait.
4. If the item is outside the published or internal review threshold, open an owned partner/Payments escalation with the reference, timeline, checks already completed, and a clear decision/request.
5. If the case indicates a compliance review or information request, route to Compliance; do not ask the customer to guess or disclose extra personal information outside the approved secure flow.
6. Set the next customer update even when the partner has not answered; state what is known and what remains pending.

**Customer macro:** “Your transfer was initiated on [date/time]. The latest confirmed status is [status] with [team/provider]. This does not yet confirm that the beneficiary’s bank has credited it. I’ve requested a status review and will update you by [time], even if the investigation is still open.”

**FRT / aging:** first meaningful response is measured from receipt to the first useful, case-specific answer, not an auto-acknowledgement. Track internal handling separately from partner/compliance waiting. Escalate by agreed aging thresholds; do not invent a promise to the customer.

## 6. “My balance went down, but the recipient has nothing”

**Demo:** cross-border status, pending bank partner, or ledger/provider mismatch.

1. Confirm whether the balance change is a debit, authorization hold, fee, conversion, or completed posting.
2. Trace the payment through the transaction ID across the internal ledger and payment provider/rail. Compare amount, currency, beneficiary, status, timestamps and any return code.
3. If the ledger and provider agree on a pending payment, route to the rail owner and communicate pending status. If they conflict, open reconciliation/incident escalation with evidence.
4. If partner requires beneficiary correction or missing information, confirm the approved customer action securely; never ask for full bank credentials by email/chat.
5. Close only when the funds are credited, returned, or reconciled to an explained final state; communicate fees/FX only from approved terms.

**Case note must include:** last confirmed state; debit/hold distinction; provider reference; owner; waiting party; next action; promised update time.

## 7. Repeated question becomes FAQ + Zendesk macro

**Historical anchor:** built FAQ from recurring questions and created Zendesk macros/classifications at early-stage support operation.

1. Review a defined sample of tickets and cluster by customer intent, not just wording: login/access; payment status; fees/FX; transfer limits; beneficiary; verification; fraud/scam; and how-to.
2. Confirm the answer with the accountable product, operations, or compliance owner. Capture source-of-truth, language, exceptions, owner, review date, and when a human must take over.
3. Write the FAQ in customer language with “what you can do now,” expected next step, and escalation path. Write a macro that personalizes facts instead of implying automatic resolution.
4. Tag tickets using consistent issue, product/rail, risk/priority, status, and owner fields. Do not put sensitive information in tags.
5. Pilot with a small group; review misroutes, reopen rate, escalations, customer feedback, and time-to-first-useful-answer. Retire outdated content and keep an approval log.

**Do not claim:** a specific FAQ or macro reduced ticket volume unless that impact was measured. The verified result to cite is turnaround moving from four days to under one hour in the broader support operation.

## 8. Case appears stuck with Compliance

**Historical anchor:** cross-functional support and compliance handoffs. **Demo:** overdue manual review.

1. Review the last status, request-for-information date, secure submission channel, and whether the customer has already supplied the requested item.
2. Check whether the item is actually waiting on customer, Support, Compliance, or an external source; correct stale ownership before escalating.
3. Send Compliance a concise, neutral packet: case reference; customer impact; timeline; exact decision or status needed; documents already received; missing item; actions tried; urgency basis; and customer update already given.
4. Do not infer that silence means approval, adverse decision, or lost funds. Do not tell a customer how to bypass controls or repeat sensitive documents in an insecure channel.
5. Keep customer updated at an agreed cadence while the case remains with the decision owner. Support tracks aging and handoff completion; Compliance makes the decision.

**Escalate to a manager/incident route** when an approved SLA is breached, customer harm is increasing, or an urgent risk trigger is present. Include the prior handoffs to avoid duplicate work.

## 9. Password reset / account access in a crypto product

**Demo:** customer forgot password; may or may not be compromised.

1. Direct the customer to the official reset flow using an independently verified help-center route. Never ask them to share passwords, recovery codes, or one-time passcodes.
2. If reset email/SMS is absent, check safe diagnostics: correct registered channel, delivery delay, spam folder, account lockout status, and service incident.
3. If customer reports unknown recovery changes, unsolicited support contacts, or a suspicious session, switch to the account-compromise workflow and notify Fraud/Security.
4. If the reset succeeds, guide the customer to re-secure the account using supported authentication controls and review recent activity through official channel.
5. If unable to verify ownership, follow identity recovery controls; do not disclose account existence or bypass verification.

**Macro:** concise troubleshooting, official reset link, explicit statement not to share codes, branch to security team if any unrecognized activity appears.

## 10. Institutional onboarding blocked by KYB or signer setup

**Historical anchor:** 110+ institutional/HNW account relationships and 30+ institutional/enterprise onboardings; supported KYC/KYB workflows. **Demo:** one KYB document or authorized signer mismatch.

1. Identify the exact onboarding stage and legal entity/sub-client; distinguish customer-level status from document-verification step status.
2. Check the checklist and approved status source. Identify whether the blocker is missing documentation, mismatch, manual review, signer authority, destination setup, or an integration issue.
3. Send one consolidated, secure request that names the required item and acceptable formats, without suggesting a particular compliance outcome.
4. Route interpretation, risk acceptance, or policy exception decisions to Compliance. Route signer/API configuration to the technical owner.
5. Keep the account team informed of owner, expected next check, onboarding dependency, and customer update. Never promise activation before the actual approved status is active.

**Measure:** time in each stage, avoidable rework, first-pass completeness, partner/customer wait, and time from active KYB to first successful test transaction.

## 11. Institutional OTC payment exception

**Historical anchor:** institutional OTC account management and settlement workflows. **Demo:** trade/settlement status mismatch.

1. Confirm the trade/quote reference, asset/currency, amount, agreed settlement rail, timestamp, settlement account/wallet reference, and last confirmed operational status.
2. Keep trade execution, custody transfer, fiat settlement, and client-visible balance as separate milestones.
3. Compare approved trading/treasury record, custody/provider status, ledger, and client instruction. Escalate mismatch to the functional owner with exact evidence, not an informal “please check.”
4. If client-facing deadlines are at risk, notify the account owner immediately with known/unknown facts and a realistic next update.
5. Do not disclose another client's data, make unauthorized trade decisions, or suggest that a pending status means final settlement.

**Measures:** time to identify owner; settlement exception age; repeat breaks by cause; handoff completeness; client-update cadence.

## 12. LATAM P2P merchant activation / payment dispute

**Historical anchor:** LATAM P2P BD performance: 334% quarterly target attainment in three months; network of 40+ merchants/partners. **Demo:** new merchant has high failed-payment/dispute rate.

1. Confirm market/corridor, local payment methods, operating hours, transaction limits, settlement window, language, and the merchant's authorized support path.
2. Segment funnel: qualified → compliance/partner review → technically enabled → first successful transaction → repeat volume. Do not count an introduction as an activated partner.
3. For a dispute, capture order reference, buyer/seller timestamps, payment evidence through approved channels, asset release state, and current dispute owner. Never request full card/bank credentials.
4. Route suspected fraud or collusion to Risk/Fraud; partner payout or rail failure to Payments; commercial terms to BD/Legal. Preserve maker-checker and segregation-of-duty controls.
5. Diagnose by cohort and failure reason; avoid growth incentives that reward unsafe volume. Set a controlled pilot, quality guardrails, and explicit rollback trigger.

**BD scorecard:** qualified merchants, time-to-first-success, first-30-day active rate, successful volume, failure/return/dispute rate, partner concentration, margin contribution, and support burden per active merchant.

## 13. New cross-border/stablecoin feature launch across Brazil, Argentina, and Mexico

**Historical anchor:** supported OTC/payment workflows and LATAM partner development. **Demo:** fictional country comparison; not a claim of having launched this specific product.

1. Start with a common product definition, user journey, ledger model, and risk controls; list country deltas before sales enablement.
2. Validate local currency on/off-ramp, banking/partner coverage, settlement cutoffs, supported token/network, FX disclosure, limits, refunds/returns, language, and customer support hours with authorized local owners.
3. Obtain country-specific Legal/Compliance/Product approval for KYC/KYB fields, source-of-funds needs, disclosures, retention, monitoring, sanctions controls, and escalation thresholds. Do not copy one market's policy into another.
4. Map each state: signup → verification → funding → conversion → transfer → redemption/withdrawal → reconciliation. Define status ownership and webhook/API behavior for each state.
5. Launch in a limited cohort with success/failure simulations, partner-runbook, customer macros, incident contacts, rollback conditions, and daily review.
6. Expand only after operational readiness, reconciliation, customer comprehension, and risk checks pass.

**Launch scorecard:** approved rails by country; KYB completion and rework; first successful transfer; settlement exceptions; FX/fee-related contacts; fraud loss and dispute signals; support contacts per active customer; reconciliation breaks; and partner SLA performance. Establish baseline before setting targets.

## 14. Lost customer / account risk in an account portfolio

**Historical anchor:** managed large institutional/HNW account relationships. **Demo:** account health and tiering exercise.

1. Build a risk view from objective signals: usage/volume trend; product adoption; unresolved cases; payment failures; onboarding stage; executive sponsor changes; compliance dependencies; and last meaningful review.
2. Tier by operational need and risk, not revenue alone. Define service coverage, review cadence, escalation owner, and proactive check-in per tier.
3. For a deteriorating account, document the issue and customer's desired outcome, create a joint action plan with dated owners, and recap every call in CRM.
4. Separate service recovery from commercial expansion; do not upsell while an unresolved funds or compliance issue is active.
5. Track save/retention outcomes only when known and supported by data.

**CRM minimum:** segment/tier; products/rails; contacts/roles; status; health drivers; open cases; compliance dependencies; last/next touch; success plan; volume/usage source; risk owner; next milestone; evidence/source date.

## 15. BDM event lead follow-up

**Demo:** prospect met at a conference; no real prospect or commitment implied.

1. Record consented business context, buyer role, problem statement, market/corridor, current workflow, authority, urgency, and agreed follow-up in CRM. Do not scan badges or scrape personal details outside approved consent and policy.
2. Send a personalized note within the agreed follow-up window, referencing the discussion and one relevant capability; ask one clear next question.
3. Qualify need, integration, risk/compliance constraints, decision process, stakeholders, timeline, and next milestone before forecasting.
4. Create an internal handoff with discovery notes, source, assumptions, commitments, owner, and unresolved questions.
5. Measure meetings that advance to a qualified next step, time-to-follow-up, opportunity progression, and post-event sourced/influenced pipeline. Do not call badge scans pipeline.

## 16. API customer reports an error or missing webhook

**Demo:** API support triage. Relevant technical topics are described in the public API documentation links below; verify exact endpoint/schema before advising a customer.

1. Collect redacted request ID, endpoint/method, environment (sandbox or production), timestamp/time zone, status code, response body with secrets removed, idempotency key presence (not the secret itself), and expected vs actual result.
2. For authentication failures, check key/environment/scope safely; never request or reproduce the customer's secret key.
3. For rate limits, follow the published retry guidance and `Retry-After` response; avoid rapid uncontrolled retries.
4. For idempotency conflicts, compare the original request identity and resulting resource before suggesting a retry that could create duplicate work.
5. For webhook delivery, verify signature using approved instructions, identify event ID, check retries and delivery logs, deduplicate, and query current resource status when event order/gaps are possible.
6. Route product defect or broad impact to Engineering/Incident Management; continue customer updates while the owner investigates.

**Escalation packet:** impact/severity; environment; sanitized request/response; affected customer/resource references; first/last seen; reproducibility; workarounds already tried; expected behavior source; logs; owner; next update.

## 17. Weekly CS Ops review and workload management

**Historical anchor:** high-volume operations, queue triage, knowledge-base creation, and turnaround improvement. **Demo:** proposed operating rhythm.

- **Start of day:** scan security/production incidents, high-impact payment cases, aged compliance handoffs, and onboarding blockers.
- **Protected blocks:** queue triage and investigations; scheduled customer/partner follow-ups; knowledge/macro maintenance; daily aging review and handoff.
- **Priority examples (replace with official policy):** suspected account compromise or broad outage; funds unavailable or a live integration blocked; onboarding preventing go-live; routine configuration/how-to request.
- **Weekly review:** FRT, median and p90 resolution; active handling versus external wait; backlog age; reopen/repeat-contact rate; first-touch routing accuracy; handoff completeness; KYB stage age; payment exception rate by rail; webhook lag/recovery; CSAT; macro/FAQ usefulness.

Establish a 2–4 week baseline, segment by complexity, language, product and external dependency, then agree targets with owners. Do not compare agents on raw speed alone or claim causation from a short before/after sample.

## Tools: used vs. proposed

- **Historical work:** Zendesk (tickets, FAQ, macros, classifications, follow-up) and Confluence (internal process documentation) are stated from the user's work history.
- **Proposed for the ATO demo:** Amplitude for behavioral/product-event sequence, paired with authoritative authentication, transaction, ledger, and security records. It is not a standalone fraud adjudication tool.
- **Illustrative cross-functional workflow:** Slack for notifications/escalations and Jira for ownership and follow-up are demo examples only, not claimed historical tools from Bitso or Higlobe.
- **API/operations evidence:** approved dashboard/read-only API status, payment provider references, ledger, transaction state, and signed webhook/event logs; access and permitted fields depend on employer policy.

## Prompt snippets for a human-reviewed CS Ops assistant

1. **Ticket triage:** “Using only this redacted case and approved runbooks, return confirmed facts, unknowns, safe next diagnostic, suggested owner, priority rationale, and a short customer update. Cite the source; do not infer a compliance or fraud decision.”
2. **ATO hypotheses:** “Compare unauthorized access, authorized/shared access, and platform/instrumentation error. For every signal state what it supports and cannot prove, what evidence is missing, and who owns the decision. Do not assign blame.”
3. **Payment trace:** “Summarize last confirmed payment state, rail, reference, timestamp, external wait, owner, and next update. Separate initiation from settlement and credited funds.”
4. **Compliance handoff:** “Prepare a neutral escalation with decision needed, impact, timeline, evidence received, missing information, actions taken, and requested owner. Do not recommend approve/decline.”
5. **Macro review:** “Check this response for accuracy, empathy, privacy, unsupported promises, required next action, and update expectation; flag policy-dependent statements for owner review.”

## Public source references for the synthetic guidance

- Official API overview and navigation: [API documentation index](https://docs.dakota.xyz/) — product surface includes customer onboarding, destinations/recipients, webhooks, wallet/policy workflows, agentic payments, authentication, rate limits, and troubleshooting. Check availability and exact behavior in current docs before use.
- Official digital-asset support examples: [scam safety and reporting](https://www.binance.com/en/support/faq/detail/17696d291556477d88fec5b4483e5655), [withdrawal/memo troubleshooting](https://www.binance.com/en/support/faq/detail/22c5be4c4753453981c182c4a6669896), [wrong address/network](https://help.circle.com/support/en/sent-usdc-to-the-wrong-address-or-network?id=kb_article_view&sysparm_article=KB0011015), and [delayed transfer guidance](https://help.circle.com/support/en/my-transfer-is-delayed?id=kb_article_view&sysparm_article=KB0010977). These inform general scenario design; each employer's own product, custody model, policies, and support guidance take precedence.

## Privacy and accuracy

All customer names, addresses, amounts, transaction IDs, ticket excerpts, partner details, and case outcomes in these playbooks are omitted or synthetic. Real experience is limited to the historical anchors explicitly marked above. Do not publish employer-confidential procedures, private bank contacts, emails, customer data, or screenshots. Any demo dataset should be fabricated from scratch and clearly labeled synthetic.
