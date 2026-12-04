All scenarios, names, and numbers in this playbook are fictional and for illustration only.

# Developer Sandbox and Staging Support

## 1. Purpose

Help a developer diagnose an integration issue in a non-production environment without exposing secrets, mixing test and real customer data, or implying that a successful test proves production readiness.

## 2. When to use it

Use when a developer says a test payment, onboarding application, wallet action, quote, webhook, or API call is failing in a demo, sandbox, staging, or other non-production environment. Also use when the customer is preparing to move from testing into production.

## 3. Fictional scenario (short, realistic)

A fictional developer reports that a webhook never arrived after a test transfer. The customer’s request log indicates a staging endpoint, but the event dashboard is filtered to production. The developer also pasted part of an authorization header into the original ticket. Support must protect the exposed credential, confirm the environment, reconcile the test event, and guide the customer through a production-readiness check without using real funds or real customer data.

## 4. What to check first

- Confirm the support contact and the account/project they are authorized to discuss.
- Identify the environment from approved configuration metadata: configured API host, environment label, credential scope, dashboard selection, and event or request metadata. Do not infer it from a screenshot color or a customer’s description alone.
- Determine whether the request used a test credential or a production credential. Never ask the customer to paste either one.
- If a secret was exposed, follow the security process to restrict or rotate it; do not quote it back or copy it into Slack, Jira, notes, or a public issue.
- Confirm the endpoint, HTTP status, request/correlation ID, event type, timestamp and time zone, delivery attempts, and redacted response.
- Check the current public integration guide and the customer's own configuration before recommending a change.
- Confirm that the customer has not used real personal, payment, or production data in the test environment, and has not treated synthetic data as a real transfer.

## 5. Step-by-step action order

1. Acknowledge the issue and confirm that the investigation will remain in the reported non-production environment.
2. If a key or token appears exposed, stop routine troubleshooting and initiate the approved credential-response path.
3. Ask the developer to redact secrets from any shared logs and, if supported by company policy, remove or restrict the original attachment or message.
4. Verify the API host, credential type, dashboard environment, and request/event ID using approved metadata.
5. Reproduce the reported call only in the permitted test environment, with synthetic data and a non-production destination.
6. Compare expected and actual behavior against the current API documentation: request schema, authentication scope, idempotency behavior, event subscription, endpoint response, and retry or delivery history, as applicable.
7. Separate customer configuration issues from platform-side errors. If Support cannot inspect the relevant system or payload, explain that boundary and route the redacted evidence to Technical Support.
8. Give the developer a small next step that is safe to test, such as checking the event subscription, matching the event ID, or confirming the response status.
9. Before production, confirm that the customer has completed the required internal readiness review: approved production credentials stored securely, correct production endpoint, access controls, webhook signature verification, idempotency and retry handling, monitoring, support owner, and rollback or incident contact path.
10. Close the test issue only after the non-production test is confirmed. Track production readiness separately so a sandbox pass is not misrepresented as a completed live launch.

## 6. Escalation: who, when, and exactly what information to include

| Owner | Escalate when | Include |
|---|---|---|
| Security / API credential owner | A secret or production credential may have been exposed, or credential scope appears wrong. | Restricted case ID; type of credential without its value; where it was exposed; exposure time; affected environment; containment action; whether rotation or revocation is requested. |
| Technical Support | A reproducible non-production request fails despite valid configuration or the event is not visible in delivery records. | Environment; endpoint/method; redacted payload; request/correlation ID; event ID; timestamp; response code; expected and actual behavior; reproduction steps; documentation section checked. |
| Engineering / Platform | Multiple accounts or an internal service appears affected, or a defect is confirmed by Technical Support. | Impact scope; test account references; safe reproduction; logs with secrets removed; first failing timestamp; service/component owner; existing incident link. |
| Customer engineering owner | The issue depends on the customer's receiver, deployment, firewall, event handler, or secret-management configuration. | Event ID; delivery timestamp; redacted receiver status; endpoint ownership; observed versus expected behavior; safe customer-side check. |
| Launch / Account owner | The test is complete and the customer wants to move to production. | Readiness checklist results; named customer technical owner; open risks; approval status; target launch window if authorized; support coverage plan. |

## 7. Customer response templates (ready to copy, in English)

**Confirming test environment**

> I’m checking this as a non-production integration issue. The request metadata available to me points to the staging environment, while the dashboard view in the screenshot appears to be set to production. Please confirm the configured API host and the environment label shown in your project settings. Do not send any API key, bearer token, or customer secret.

**Credential exposure**

> It looks like the log may contain a credential. I’m not going to repeat or use it. Please remove the credential from any shared message or attachment if your support portal allows it, and follow your team’s credential-rotation process. I’ve routed the exposure through the appropriate security path and will keep troubleshooting paused until the security owner confirms the credential is safe.

**Webhook investigation**

> I can see why the missing event is blocking your test. Please share the event ID, approximate delivery time, staging endpoint, and the redacted HTTP response from your receiver. I’ll compare those details with the test event record and confirm whether the next action belongs to your receiver configuration or the technical team.

**Production-readiness handoff**

> The test flow is now confirmed in the non-production environment. Before using production credentials or real customer data, please complete your production access and security review, validate the production endpoint and webhook handling, and confirm your internal launch owner. A successful test does not by itself verify production readiness. I can help coordinate any remaining integration questions.

## 8. How to track what is pending

Track environment; project or account reference; request ID; event ID; credential type and exposure status (never the value); redacted endpoint; status and timestamp; reproduction result; customer-side dependency; internal resolver; next safe action; security escalation ID; documentation version or date reviewed; and separate test-complete and production-ready states. Use an explicit “test only” label in the ticket and dashboard where available. Store logs in the approved restricted system, not a public repository.

## 9. Common mistakes to avoid

- Treating sandbox and production as interchangeable because their endpoints look similar.
- Reusing real customer data, addresses, credentials, or funds in a test environment.
- Asking a developer to post an API key, secret, seed phrase, or full authentication header.
- Testing against a production endpoint to “see if it works” without approved authorization.
- Assuming that a webhook was not sent because it is not visible in the customer's dashboard.
- Treating an automatically completed synthetic transaction as evidence of real settlement or production behavior.
- Advising the customer to suppress TLS validation, bypass authentication, disable access controls, or expose a receiver publicly without review.
- Claiming Support can inspect customer infrastructure, execute customer API calls, or approve a production launch when it cannot.

## 10. Metrics to watch

- Time to identify the correct environment and credential scope.
- First response time and time to safe credential containment.
- Time to reproducible diagnosis and time to correct resolver assignment.
- Sandbox issue reopen rate and repeat integration errors by category.
- Webhook delivery investigation time and customer-side versus platform-side distribution.
- Production readiness checklist completion and open-blocker age.
- Escalation packet completeness and percentage of cases missing request IDs or timestamps.
- Customer feedback after test completion and after launch, tracked separately.

## Connection to my background

This playbook reflects my customer-facing API and integration support, cross-functional escalation coordination, and experience helping institutional clients navigate onboarding and transaction workflows. It is a support-operations guide, not a claim of software engineering ownership. The integration, credentials, customer, and incident in this scenario are fictional.
