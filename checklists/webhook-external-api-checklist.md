# Webhook & External API Failure-Proofing Checklist (15 min)

A free checklist for solo developers who build with AI coding tools. AI assistants often produce webhook handlers that work in the happy path and break in production. Use this to review any handler or outbound API integration before you ship it.

How to use: open your webhook handler and your outbound API client code, then go through the boxes below. Mark a box only if you can point to the exact line of code that does it. "I think the AI did that" does not count.

This list is generic. Check your provider's own docs for exact header names, signing schemes, and retry rules.

---

## 1. Signature Verification

- [ ] **Verify against the raw body.** The signature is computed over the exact bytes received. Do not parse and re-serialize the JSON first. Make sure your framework gives you the raw request body for this route.
- [ ] **Use a constant-time comparison.** Compare the expected and received signatures with your language's constant-time compare function, not `==`.
- [ ] **Enforce a timestamp tolerance.** If the provider sends a timestamp, reject events outside a short window (for example, a few minutes) to limit replay of captured requests.
- [ ] **Reject failures before any processing.** A bad or missing signature returns a 4xx immediately. No database writes, no side effects, no parsing of untrusted fields first.

## 2. Idempotency

- [ ] **Deduplicate by event ID.** Store the provider's unique event ID and skip events you have already handled. Delivery is commonly "at least once," so duplicates will happen.
- [ ] **Make the dedupe atomic.** Use a unique constraint or an atomic insert so two simultaneous deliveries of the same event cannot both pass the check.

## 3. Respond Fast, Process Async

- [ ] **Return 2xx quickly.** Acknowledge after verifying the signature and recording the event. Do not do slow work (emails, third-party calls, heavy queries) before responding.
- [ ] **Move the real work to a queue or background job.** If processing fails, you can retry it on your side without depending on the provider to resend.

## 4. Retries and Backoff

- [ ] **Use exponential backoff with jitter and a cap.** Add random jitter so many clients do not retry in lockstep. Set a maximum delay and a maximum number of attempts.
- [ ] **Retry only transient failures.** Network errors, timeouts, and 5xx responses may be worth retrying. Most 4xx responses (bad request, auth failure) will not succeed on retry, so do not loop on them.

## 5. Timeouts on Outbound Calls

- [ ] **Set an explicit timeout on every outbound HTTP call.** Many HTTP clients have no timeout or a very long default. Set connect and read timeouts yourself.
- [ ] **Use idempotency keys on outbound writes where the API supports them.** This makes it safer to retry a request that timed out when you do not know if it succeeded.

## 6. Out-of-Order Events

- [ ] **Do not assume events arrive in order.** An "updated" event can arrive before "created," or an old event can arrive after a newer one. Compare version numbers or timestamps before overwriting state, or re-fetch the current object from the provider's API when order matters.

## 7. Secrets and Logging

- [ ] **Keep secrets in environment variables or a secret manager, never in code.** Use placeholders in examples (such as `YOUR_WEBHOOK_SECRET`), keep `.env` out of version control, and use separate secrets per environment.
- [ ] **Log without secrets.** Log event ID, event type, and outcome. Do not log signing secrets, API keys, authorization headers, or full payloads that may contain personal data.

## 8. Failure-Mode Tests

- [ ] **Test the bad-signature and duplicate-event cases.** Write tests that send (a) a tampered body or wrong signature and (b) the same event twice. Confirm the first is rejected with no side effects and the second does not repeat the action.
- [ ] **Test provider-down and slow-provider cases.** Simulate timeouts, 5xx responses, and a dropped connection for your outbound calls. Confirm your code times out, retries within limits, and fails in a way you can see in logs.

---

## Scoring

There are 17 checkboxes in total. Count the ones you checked.

| Score | What it means |
|-------|---------------|
| 15-17 | Solid. Spot-check the tests once more, then ship. |
| 11-14 | Good base. Fix the unchecked items before relying on this in production. |
| 6-10 | Gaps that can cause duplicate actions or silent failures. Prioritize sections 1, 2, and 3. |
| 0-5 | Treat this integration as a prototype. Do not trust it with payments, accounts, or user data yet. |

Priority order if you are short on time: signature verification, idempotency, then timeouts.

---

## Prompt Block: Paste Into Your AI Assistant

```
Review the webhook handler and outbound API client code below.
Check each of these and report PASS or FAIL with the exact line or
function, plus a minimal fix for each FAIL:

1. Signature verified over the raw request body (not re-serialized JSON)
2. Constant-time signature comparison
3. Timestamp tolerance check to limit replay
4. Invalid signature rejected before any side effects
5. Event ID stored and deduplicated atomically
6. 2xx returned quickly; slow work moved to async processing
7. Retries use exponential backoff with jitter, a cap, and only for
   transient errors
8. Every outbound call has explicit connect and read timeouts
9. Out-of-order events handled (version/timestamp check or re-fetch)
10. Secrets read from environment variables (use placeholders like
    YOUR_WEBHOOK_SECRET); none hardcoded
11. Logs contain no secrets, auth headers, or full sensitive payloads
12. Tests exist for bad signature, duplicate event, and provider
    down/timeout

Do not invent provider-specific behavior. If something depends on the
provider's docs, say so and tell me what to look up.

[PASTE YOUR CODE HERE]
```

Always read the AI's review critically and run the failure-mode tests yourself. A review is a second pair of eyes, not a guarantee.

---

More free security rules for AI-assisted coding: https://github.com/veraminthq-cmd/ai-coding-security-rules

Veramint Team
