All scenarios, names, and numbers in this playbook are fictional and for illustration only.

# Standard Client Support Triage

## 1. Purpose

Help a support team manage a shared queue consistently, respond based on impact and urgency, resolve common issues through approved self-service and macros, and route exceptions with enough context for the next owner.

## 2. When to use it

Use for routine customer questions, account access, onboarding questions, payment status requests, product usage, API setup questions, and single-customer issues that do not meet a higher-severity trigger under the actual incident policy.

## 3. Fictional scenario (short, realistic)

A fictional client submits two requests: one asks where to find a monthly account statement, and another says a cross-border transfer is still pending. A third ticket from a separate client reports an unknown sign-in alert. The queue has a backlog. The support agent must resolve the self-service question, triage the payment status, and route the possible account compromise promptly rather than treating all three tickets in arrival order.

## 4. What to check first

- Confirm the contact is authorized and the account identity is verified at the level required for the requested action.
- Identify what the customer is trying to do, what happened, when it started, and whether money, access, data, or a deadline is affected.
- Check for a published incident, known outage, recent status change, or already-open related case.
- Classify the request by issue type, customer impact, urgency, and required decision owner.
- Use the customer's actual contracted SLA and the employer's priority definitions. The matrix below is a fictional triage aid, not a universal service commitment.

| Illustrative priority | Example | Initial handling |
|---|---|---|
| P1 — urgent risk or broad impact | Suspected account takeover, unauthorized movement, data exposure, or widespread production outage. | Follow the incident/security policy immediately; notify the authorized owner; maintain customer communication. |
| P2 — critical workflow blocked | A payment or production integration is blocked for a customer with a time-sensitive business impact. | Assign a resolver promptly, gather a complete evidence packet, and set the next update. |
| P3 — limited impact or workaround exists | A single workflow is degraded but the customer can continue with an approved workaround. | Resolve or route through the standard queue and explain the workaround clearly. |
| P4 — information or enablement request | Product question, statement location, or non-blocking setup guidance. | Use current help content or an approved macro, then confirm the customer has what they need. |

## 5. Step-by-step action order

1. Read the full message and identify the customer's requested outcome; do not classify on keywords alone.
2. Check account identity, authorization, affected product, environment, and current status using approved internal tools.
3. Apply the actual priority matrix and SLA; raise priority if new evidence increases impact or risk.
4. Resolve a documented, low-risk request with current self-service content when the customer can safely complete the task themselves.
5. Use an approved macro only after checking that its instructions still match the current product and case facts.
6. For an unresolved issue, assign the correct resolver and include evidence, customer impact, prior checks, and a specific question.
7. Send the customer a plain-English response that states what is done, what is still pending, who owns it, and when they will hear back.
8. Track the next action. If the customer replies with new facts, reassess the priority instead of leaving the ticket in its old bucket.
9. Close only after the answer or resolution is confirmed, or after the applicable contact policy is followed and documented.
10. Tag the case consistently so recurring issues can inform FAQ updates, product feedback, or queue staffing.

## 6. Escalation: who, when, and exactly what information to include

| Owner | Escalate when | Include |
|---|---|---|
| Account access / Security | Unknown sign-in, changed recovery details, suspected ATO, or inability to verify the requester. | Case ID; verified account reference; alert time; reported activity; approved containment already taken; safe customer communication; outstanding identity check. |
| Payments Operations | Payment or balance status is unclear, delayed beyond the documented expectation, returned, or inconsistent across systems. | Case ID; transaction reference; amount/currency; time and time zone; customer impact; platform status; provider/ledger check; steps already taken; question for Payments. |
| Technical Support | Reproducible production or integration issue, error code, missing event, or unresolved API behavior. | Environment; endpoint; method; redacted HTTP response; request/correlation ID; timestamp; reproduction steps; expected and actual result; relevant version/configuration details. |
| Compliance / Risk | A decision requires an authorized review, a case is pending beyond its policy threshold, or activity raises a credible risk concern. | Restricted case ID; minimal required customer reference; documented trigger; timestamps; information already requested; current owner; precise decision or status request. Do not include speculative conclusions. |
| Knowledge owner / Product | The same question recurs or published guidance appears unclear or outdated. | Anonymized issue category; frequency trend; confusing article or macro; customer impact; suggested wording; evidence source. |

## 7. Customer response templates (ready to copy, in English)

**Self-service answer**

> You can download the statement from the account’s Documents section in the official dashboard. Choose the period you need and confirm that the account shown is the correct one. If the document is missing after that, reply here and I’ll check the account-specific issue with you.

**Routine status request**

> I checked the latest available status, and the request is still in progress. I’ve routed it to the team that owns the next check. I’ll update you by the agreed update time, even if the review has not finished yet.

**Urgent security report**

> Thanks for reporting this. I’m treating the sign-in alert as a security concern and routing it through the account-protection process now. Please do not share a password, one-time code, recovery phrase, or private key in this conversation. I’ll keep you updated through this verified support channel.

**Need more diagnostic details**

> I’m ready to continue the investigation. Please reply with the approximate time, the screen or step where the issue occurred, and the error message you saw. Do not include passwords, API keys, full financial details, or another person’s information. I’ll use those details to route the case to the right team.

## 8. How to track what is pending

Track ticket ID, category, priority, first response timestamp, SLA clock status, account reference, customer impact, assigned owner, latest verified status, last customer update, next action, due time, escalation destination, pending information, and resolution code. Use queue views for unassigned urgent cases, cases approaching SLA, cases waiting on an internal owner, and cases waiting on the customer. Apply pause rules only when the employer's policy allows them.

## 9. Common mistakes to avoid

- Working tickets strictly in arrival order when a newer ticket signals account compromise or broad impact.
- Treating every mention of “urgent” as P1 without checking actual impact and policy.
- Sending a macro without confirming it fits the customer's product, jurisdiction, status, and question.
- Asking the customer for secrets or unnecessary sensitive documents.
- Leaving a ticket in “pending” without an owner, next action, or update time.
- Escalating with “please investigate” and no request ID, timestamp, evidence, or clear question.
- Closing a ticket after sending a link without confirming it answered the request.

## 10. Metrics to watch

- First response time and percentage within the applicable SLA.
- Time to resolution by category and priority.
- Backlog age, unassigned tickets, and SLA-at-risk count.
- Escalation rate and avoidable reassignments.
- First-contact resolution and reopen rate.
- Repeat-contact rate for the same issue.
- CSAT and QA results by category and macro.
- Self-service article helpfulness and search-to-ticket deflection, if the platform measures it reliably.

## Connection to my background

This playbook draws on my high-volume customer support work, early-stage support operations for cross-border payments, and experience creating FAQ content, Zendesk macros, and ticket classifications from recurring customer questions. The queue, ticket examples, and priority matrix here are fictional.
