All scenarios, names, and numbers in this playbook are fictional and for illustration only.

# VIP and Tier 1 Enterprise Client Management

## 1. Purpose

Give high-impact enterprise and institutional clients clear ownership, predictable communication, and coordinated incident handling. The playbook supports account health, escalation management, executive updates, and QBR follow-through without promising service levels beyond the signed agreement.

## 2. When to use it

Use this playbook for a client designated VIP or Tier 1 in the approved CRM or support policy, especially when an issue affects a critical workflow, multiple business units, high-volume activity, an OTC settlement, a stablecoin or cross-border payments flow, or an API integration.

## 3. Fictional scenario (short, realistic)

A fictional enterprise client reports that its treasury team cannot confirm the status of a scheduled stablecoin-to-fiat payment. The client says an upcoming supplier payment may be affected. The customer dashboard shows “processing,” while the API status endpoint shows a later update. A fictional account director must coordinate Payments Operations and Technical Support, keep the client informed, and avoid calling the payment completed until the ledger and provider records agree.

## 4. What to check first

- Confirm the customer's identity and authorization through the approved channel.
- Check the CRM tier, named account owner, contracted support terms, operating hours, and documented escalation route.
- Establish the customer impact: affected entity, payment or workflow reference, currency/asset, environment, amount band, first observed time, and deadline stated by the client. Collect sensitive details only in approved systems.
- Compare the dashboard, ledger, API response, provider status, and recent webhook or event record. Record timestamps and time zones.
- Check for a broader incident or known dependency issue before treating the report as account-specific.
- Separate confirmed facts from the client's concern and from unverified hypotheses.

## 5. Step-by-step action order

1. Acknowledge the impact and take ownership of the communication thread.
2. Create or update one case record and link related technical or payment incidents; avoid duplicate tickets.
3. Apply the severity defined by the employer's actual policy. Treat a suspected security event, broad outage, data-integrity issue, or blocked critical payment as urgent under that policy.
4. Assign a single case owner and send the verified evidence packet to the responsible Payments or Technical Support owner.
5. Ask for an explicit status and next action. If the records conflict, ask the system owner to identify the source of truth; do not infer settlement from a single status label.
6. Send a concise customer update with verified facts, what is being checked, the team that owns the next action, and the next update time.
7. Continue proactive updates at the cadence in the contract or incident policy, including when there is no material change.
8. Once resolved, confirm the final status with the authorized team, explain the outcome in plain English, and ask whether the client can resume the affected workflow.
9. Add the issue to the account health record and QBR agenda if it reveals a repeat pattern, service dependency, or unresolved product need.

## 6. Escalation: who, when, and exactly what information to include

| Owner | Escalate when | Include |
|---|---|---|
| Payments Operations | A transfer is pending, returned, mismatched, or lacks an authoritative status. | Case ID; masked customer reference; transfer reference; asset/currency; amount band; timestamps and time zones; status from each system; customer impact; action already taken; requested decision; next update deadline. |
| Technical Support or Engineering | API and dashboard records disagree, a webhook is absent, or the issue appears reproducible across requests. | Environment; endpoint and method; HTTP status; request/correlation ID; timestamp; redacted request/response; relevant event ID; expected versus actual behavior; reproduction steps. Exclude credentials and customer secrets. |
| Risk, Fraud, or Compliance | There is a credible security concern, suspected unauthorized activity, or a review decision requiring their authority. | Minimum necessary identifiers in the approved case system; evidence and timestamps; actions already taken; customer communication sent; question requiring authorized review. Never state a suspected finding as fact. |
| Account leadership | The incident may affect executive confidence, renewal, a QBR commitment, or multiple business units. | Customer impact; current verified status; operational owner; customer update cadence; commercial context already authorized for the account team; decisions needed. Keep sensitive review details restricted. |

Escalate immediately when the actual incident policy requires it. A VIP label does not override security, compliance, or operational controls.

## 7. Customer response templates (ready to copy, in English)

**Acknowledgment**

> Thanks for flagging this. I understand this payment status is important to your treasury workflow. I’m coordinating a status check with Payments Operations and will keep this thread as the source of updates. I’ll send you the next update at the agreed update time, even if the review is still in progress.

**Executive update**

> Here is the verified status as of the latest check: the payment is still processing, and beneficiary credit has not been confirmed. Payments Operations is checking the provider record against the platform ledger. I’ll update you again at the agreed time or sooner if the status changes. I don’t want to characterize the transfer as complete until the responsible team confirms it.

**Resolution and close-the-loop**

> Payments Operations confirmed that the transfer reached its final status. I’ve updated the case record and summarized the result here so your team has a clear reference. Please let me know whether the treasury workflow is now unblocked or whether you still see an issue on your side.

## 8. How to track what is pending

Maintain one case record with: case owner; account tier; customer impact; current verified status; source system and last-checked timestamp; responsible resolver; open question; next action; due time; next customer update time; escalation history; and final disposition. Use a restricted incident channel for internal coordination and a customer-safe summary for external updates. Review all open Tier 1 cases at the start and end of the agreed coverage window.

## 9. Common mistakes to avoid

- Promising a faster response or resolution than the contract or incident policy allows.
- Treating “VIP” as permission to skip KYC/KYB, AML, authorization, security, or approval controls.
- Sending an executive a technical log dump instead of impact, verified status, owner, and next update.
- Sharing private wallet addresses, credentials, documents, or another client's details in email or chat.
- Giving different status updates from different internal owners without one coordinated case record.
- Closing the case when the platform status changed but the customer's workflow is still blocked.

## 10. Metrics to watch

- First response time against the contracted tier-specific SLA.
- Time between incident detection and named resolver assignment.
- Update adherence: percentage of promised customer updates sent on time.
- Time to resolution, segmented by issue type and responsible dependency.
- Repeat incident rate by account and workflow.
- Open escalations by age and owner.
- Account health signals: unresolved blockers, QBR action completion, product adoption, and customer-reported impact.
- CSAT or relationship feedback after resolution, interpreted alongside incident severity.

## Connection to my background

This playbook reflects my experience managing institutional client relationships, coordinating OTC and payment workflows, supporting enterprise onboarding, and working across customer, operations, and technical teams. The incident and customer in this scenario are fictional.
