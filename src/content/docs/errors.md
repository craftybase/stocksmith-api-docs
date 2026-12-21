---
title: Errors & Validation
description: HTTP status codes and error response shapes.
---

The API uses conventional HTTP status codes.

| Status | Meaning |
|--------|---------|
| `200` | Success. |
| `201` | Created. |
| `204` | Deleted; the response has no body. |
| `401` | Missing or malformed `Authorization` header, or an invalid/revoked API key. |
| `403` | Authenticated, but API access is not enabled for the account, or the key is not allowed to change data. |
| `404` | Not found, or not visible to your account. |
| `409` | A manual inventory adjustment's `Idempotency-Key` can't be replayed: the adjustment it added has since been deleted, or a request with the same key is still being saved. |
| `422` | A field is missing or invalid, or the change isn't allowed. Nothing was saved. |
| `429` | Rate limited — see [Rate Limiting](/rate-limiting/). |
| `500` | Server error. |

## Error body

Errors return a single-key JSON object:

```json
{ "error": "Invalid or revoked API key" }
```

A `422` for invalid fields also carries `errors`, keyed by field name, with `error`
spelling the same messages out in one line:

```json
{
  "error": "name can't be blank",
  "errors": { "name": ["can't be blank"] }
}
```

Error messages use the customer-facing vocabulary (`material`, not `item`).
