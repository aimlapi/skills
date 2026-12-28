---
name: aimlapi-errors
description: "Use when an AI/ML API (aimlapi) request fails with a 4xx or 5xx status, times out, is refused for content policy, or gets a Cloudflare 403, and when adding retries, backoff or error handling to an AI/ML API integration."
license: Apache-2.0
compatibility: Applies to any language. Examples in Python and TypeScript.
metadata:
  version: "1.0.12"
  docs: https://docs.aimlapi.com/errors-and-messages/general-info.md
---

# Handle errors and retries

## When to use

- A call to `api.aimlapi.com` fails and you need to know why and what to do
- Adding retries, timeouts or error handling to an integration

## Steps

### 1. Read the error body

Every API error uses one envelope: an OpenAI-compatible `error` object (`message`, `type`, `code`, `request_id`, and `next_step` when there is an action) plus the same machine code at the top level (`code`). Legacy fields (`title`, `status`, `message`, `requestId`) may also be present.

- Branch on `code` (top-level or `error.code`, same value), not on message text.
- Validation errors list every bad field in `error.details[]` (`path`, `reason`, `code`); gateway body validation may put its issues in `error.data[]`.
- `x-request-id` matches `error.request_id` on every error, batch and edge 429s included. Log it; support needs it.


### 2. Look up the status and code in § Errors

A speed limit (`rate_limit.too_many_requests`) is retried after `Retry-After`; a spending cap (`billing.spending_limit_reached`) only after a reset or raise; `rate_limit.quota_exceeded` needs the key quota changed.

### 3. Retry safely

Retry `429` and `500`, `502`, `503` with `Retry-After` (every 429 carries it, in integer seconds) or exponential backoff with jitter, three or four times at most. Helpers: [references/retry.md](references/retry.md).

A `200` can still carry `{"error": {...}}` in the body after 60 seconds (space keep-alive sealed the status); the helpers check the body too.

The OpenAI and Anthropic SDKs already retry `429` and `5xx` (`max_retries`, default 2): raise `max_retries` rather than wrapping them in another loop, and set `timeout` high.

### Do not pay twice

A timeout on your side does not cancel the request: it may still finish and be charged.

- **Async jobs (video, music, speech-to-text, background Responses):** the submit answers at once with an id. Store it and poll (`aimlapi-async-jobs`, `aimlapi-speech`). A failed job answers `status: "error"` with `error: {code, message}` in the poll body and in the webhook `data.error`: `deadline_exceeded` means it ran out of time (submit again), `cancelled` means cancelled, `generation_failed` means failed. A `504` on a poll is safe to retry; resubmitting is not.
- **Synchronous calls (chat, images):** do not retry automatically after your timeout or a `504`. A `GET /v2/logs` row appears only once the request ended: send `X-Client-Request-Id` and match it with explicit `start`/`end` (`aimlapi-costs`). Retry only when its row says `failed`, or none appeared long after an answer could have come.
- **Batches:** `Idempotency-Key` on create (`aimlapi-batch`).

### Content policy

A `content_policy_violation` is the provider refusing the content; refusals count toward restrictions on the end user, models or account:

- Do not resend the same content, or fall back to another model with it.
- Send `safety_identifier` (a stable, anonymous hash of your end user's id).
- A `403` `auth.usage_policy_restriction` names what is restricted and until when.

Details: https://docs.aimlapi.com/capabilities/safety-guidance.md

## Rules

- [ ] Never retry `400`, `401`, `403`, `404`; they fail the same way and some count against you.
- [ ] Always honour `Retry-After`; every `429` has it.
- [ ] Branch on `code`, not on the message.
- [ ] Cap retries (3 to 4) and total time. Log the `x-request-id` of the last attempt.
- [ ] Show `message` verbatim when you cannot fix the cause; `next_step` says what to do.
- [ ] Debugging auth, check the key is set (`[ -n "$AIMLAPI_API_KEY" ]`), never print it.

## Errors

| Response / `code` | Retry? | Do |
| ----------------- | ------ | -- |
| `400` `request.validation_failed` / `request.invalid_json` / `request.invalid_request` | no | fix each `path` in `error.details[]` (model's `docsJson`, `aimlapi-models`) or the JSON body |
| `400` `content_policy_violation`, `403` `auth.usage_policy_restriction` | no | § Content policy |
| `401` `auth.invalid_api_key` / `api_key_disabled` / `api_key_expired` | no | key missing, disabled, expired or mistyped in the caller |
| `403` `billing.insufficient_funds`, `billing.minimum_balance_required` | no | top up at https://aimlapi.com/app/billing/ |
| `403` `rate_limit.quota_exceeded`, `model_not_allowed`, `auth.endpoint_not_allowed` | no | fix the key's limits, model list or endpoint scope (https://aimlapi.com/app/keys) |
| `403` `auth.email_not_verified`, `auth.access_denied` | no | verify the email; or the account is blocked (help@aimlapi.com) |
| `403` Cloudflare `error_code: 1010` | no | send your own `User-Agent`; contact support with `ray_id` |
| `404` `model_not_found`, `model_retired`, `route_not_found` | no | check the model id (`GET /v1/models`) or the URL and method |
| `429` `rate_limit.too_many_requests`, `server_overloaded` | yes | wait `Retry-After` seconds, then retry |
| `429` `billing.spending_limit_reached` | after reset | honour `Retry-After`; raise the spending limit to go sooner |
| `500`, `502`, `503` | yes, a few times | backoff; a lasting "model is under maintenance" goes to support with the request id |
| `504` | carefully | § Do not pay twice |

## Check before done

- [ ] Passes scripted sandbox errors (`[sandbox:error=429]`, `…=503`, `…=403`; `aimlapi-sandbox`).
- [ ] A `400` is not retried; a `429` waits for `Retry-After`; a spending cap waits for its reset.

## Reference

- https://docs.aimlapi.com/errors-and-messages/errors-with-status-code-4xx.md
- https://docs.aimlapi.com/errors-and-messages/errors-with-status-code-5xx.md
- [references/error-shapes.md](references/error-shapes.md): body shapes and a defensive parser
- [references/retry.md](references/retry.md): retry helpers in Python and TypeScript
