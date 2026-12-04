# Crypto FraudOps Triage Workbench

**Portfolio prototype. All scenarios, names, and numbers in this demo are fictional and for illustration only.**

A small, browser-based demonstration of how a customer-support or Fraud Operations team could organize crypto scam, account-takeover (ATO), and transfer-status cases. The prototype uses deterministic demonstration rules and synthetic case records. It does not connect to a financial account, blockchain, identity provider, case-management system, or AI model.

## Why this project

My background combines customer-facing fintech operations, KYC/fraud case review, cross-border payments, and institutional digital-asset account support. This prototype makes that operating approach visible: separate evidence from assumptions, identify the authorized decision owner, protect the customer, and prepare a clear case handoff and customer update.

## What the demo shows

- A synthetic queue for three common case types: suspected ATO, a reported social-engineering scam, and a crypto transfer that is not visible to the recipient.
- A simple triage panel with reported impact, evidence to collect, suggested owner, and safe next steps.
- Copy-ready customer language that avoids blame and does not promise recovery or account restoration.
- An evidence checklist and case timeline for handoff completeness.
- A clear human-review boundary: suggested actions are not automatically applied, and the tool does not make fraud, compliance, or reimbursement decisions.

## Run it

Open `index.html` in a modern browser. The demo runs locally and makes no network requests.

## Safety and scope

- No real customer, employer, wallet, transaction, bank, identity, or credential data is used.
- No passwords, one-time codes, API keys, seed phrases, or private keys are collected.
- The recommendation panel is a rules-based illustration, not an AI model or production fraud detector.
- A human reviewer must verify each signal and follow the actual employer's security, KYC/KYB, AML, SAR, and escalation policies.
- The tool does not trace funds, freeze accounts, file SARs, contact exchanges, reverse payments, or send customer communications.

## Suggested evaluation measures

A production team could measure evidence completeness, correct owner routing, time to first response, time to human review, repeat contacts, reopened cases, reviewer overrides, false-positive rate, and quality-review results. This demo makes no performance claims.
