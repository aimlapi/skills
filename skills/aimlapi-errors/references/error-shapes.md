# Error body shapes

Every error from `api.aimlapi.com` carries one envelope (contract since 2026-12-28). Source: https://docs.aimlapi.com/errors-and-messages/general-info.md

```json
{
  "error": {
    "message": "This request requires a valid API key. You can create a new API key on the API keys page: https://aimlapi.com/app/keys",
    "type": "authentication_error",
    "code": "auth.invalid_api_key",
    "request_id": "OQtn2ADiWhg5KEqO5pryE",
    "next_step": "Create or copy an API key on the API keys page: https://aimlapi.com/app/keys and send it as \"Authorization: Bearer <key>\"."
  },
  "code": "auth.invalid_api_key",
  "next_step": "Create or copy an API key on the API keys page: https://aimlapi.com/app/keys and send it as \"Authorization: Bearer <key>\".",
  "title": "Unauthorized",
  "status": 401,
  "message": "This request requires a valid API key. You can create a new API key on the API keys page: https://aimlapi.com/app/keys",
  "instance": "/v1/chat/completions",
  "requestId": "OQtn2ADiWhg5KEqO5pryE",
  "timestamp": "2026-12-28T00:00:00.000Z"
}
```

Read `code` (top-level, the same as `error.code`), `error.message`, `error.type`, and `error.next_step` when present.

A request that fails validation lists every bad field in `error.details` (gateway body validation puts its issues in `error.data`):

```json
{
  "error": {
    "message": "Validation failed. Please check your request fields and values (including required params, allowed formats, and incompatible options) and try again.",
    "type": "invalid_request_error",
    "code": "request.validation_failed",
    "param": "lyrics",
    "request_id": "OQtn2ADiWhg5KEqO5pryE",
    "next_step": "Fix the fields named in error.details and retry.",
    "details": [{ "path": "lyrics", "reason": "String must contain at least 10 character(s)", "code": "too_small" }]
  },
  "code": "request.validation_failed"
}
```

Fix each `path` with its `reason`; the top-level `message` alone does not say which field is wrong.

A `429` carries `Retry-After` in seconds and tells a speed limit from a spending cap by its code and `type`:

```json
{
  "error": {
    "message": "Too many requests for this user. Retry after 12s",
    "type": "rate_limit_error",
    "code": "rate_limit.too_many_requests",
    "request_id": "OQtn2ADiWhg5KEqO5pryE",
    "next_step": "Wait for the number of seconds in Retry-After before sending another request."
  },
  "code": "rate_limit.too_many_requests"
}
```

```json
{
  "error": {
    "message": "Account spending limit reached. To raise it, contact sales@aimlapi.com or wait 3 hours.",
    "type": "insufficient_quota",
    "code": "billing.spending_limit_reached",
    "request_id": "OQtn2ADiWhg5KEqO5pryE",
    "next_step": "Raise the spending limit or wait for the period to reset."
  },
  "code": "billing.spending_limit_reached"
}
```

An async job that failed answers `200` with `status: "error"` and `error: {code, message}`; the webhook event's `data.error` has the same shape:

```json
{ "id": "60ac7c34-3224-4b14-8e7d-0aa0db708325", "status": "error",
  "error": { "code": "deadline_exceeded", "message": "The generation did not finish before its deadline and was stopped. Submit a new request to try again." } }
```

## Parse defensively

One helper for every shape above:

```python
def error_text(body: dict) -> str:
    err = body.get("error") if isinstance(body.get("error"), dict) else {}
    details = "; ".join(f"{d.get('path')}: {d.get('reason')}" for d in err.get("details") or [] if isinstance(d, dict))
    text = err.get("message") or body.get("message") or str(body)
    return f"{text} ({details})" if details else text

def error_code(body: dict) -> str | None:
    err = body.get("error") if isinstance(body.get("error"), dict) else {}
    return body.get("code") or err.get("code")

def next_step(body: dict) -> str | None:
    err = body.get("error") if isinstance(body.get("error"), dict) else {}
    return err.get("next_step") or body.get("next_step")
```
