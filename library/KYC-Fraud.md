# KYC & Fraud Operations Playbooks

**Evidence key:** Historical facts: early Brazil KYC/Fraud Ops role; approximately 60+ KYC profiles/day and 30 fraud investigations/day; manual document/profile review and analysis of transaction/device patterns. Cases below are synthetic demonstrations, not actual case outcomes. No sanction/PEP claims are made here.

## 1. KYC profile or document needs manual review

**Synthetic triggers:** name/address mismatch; incomplete/unclear document image; business representative authority unclear; or conflicting customer-submitted details.

1. Record exact discrepancy and source field/document; do not label a customer fraudulent because one field differs.
2. Check image quality, validity and approved country/document rules; use only authorized sources and tools.
3. If more information is needed, ask for one clear item through the approved secure flow, with acceptable format and reason.
4. Route policy interpretation or risk decision to the authorized Compliance owner; preserve all evidence and previous request history.
5. Keep status and customer next step accurate. Never infer approval from a document upload or automated event alone.

## 2. Possible account takeover (ATO)

1. Confirm reported activity and current account access status via approved tools.
2. Consider authorization, shared household/device use, legitimate travel/VPN, changed phone/network, and system/instrumentation error alongside unauthorized access.
3. Build a timeline using authentication/session/MFA, profile change, beneficiary, transaction approval, ledger/provider, and incident logs.
4. Use analytics such as Amplitude only as an event-sequence clue; validate in authoritative records.
5. Apply authorized protective action; escalate to Fraud/Security. Avoid blame and unsupported conclusions.
6. Record decision owner, evidence, unresolved questions, customer update and review timestamp.

## 3. Social engineering / Telegram scam report

1. Acknowledge and reassure without blaming.
2. Advise no further transfers, no sharing codes/passwords/seed phrase/private key, and use of official support channel.
3. Secure platform account only through approved controls if account compromise is suspected.
4. Collect minimal transaction and contact evidence through approved channels; redact unrelated data.
5. Distinguish account-held, pending withdrawal, on-chain confirmed, exchange-held and self-custody assets.
6. Escalate to Fraud/Security and permitted external owner; never guarantee asset recovery.

## 4. Fraud case includes multiple plausible explanations

Use a three-column case note: **observed fact**, **hypothesis it supports**, **what it cannot prove**. Keep an “inconclusive” disposition. Assign decision ownership to Fraud/Security and only reference final outcomes that the decision team confirms. Never ask support to decide family member intent or customer fault from analytics alone.

## 5. Manual review queue health

Track incoming volume by reason; aging at each stage; first useful customer response; duplicate information requests; analyst handoff completeness; decision reversals/rework; and high-risk aging. Sample QA for evidence quality, privacy, neutral language, correct routing and outcome labels. Separate case handling time from external/customer wait. Do not create productivity targets that encourage rushed risk decisions.

## 6. Customer communication boundaries

- Say what is known, what is still under review, who owns the next step, and when the customer will hear from the team again.
- Do not disclose detection thresholds, internal watchlists or another person's information.
- Do not promise account restoration, funds recovery, investigation outcome, or a decision date outside approved policy.
- Never request secrets or documents through an unapproved channel.
- For possible impersonation, direct the customer to official app/site support and warn against third-party “recovery” offers.
