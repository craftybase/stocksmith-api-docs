---
title: Getting Started
description: How to start using the Stocksmith API.
---

The Stocksmith API is a REST API that returns JSON. It gives you programmatic access
to your inventory — materials, products, components, recipes, manufactures, expenses,
orders, and inventory adjustments.

Every resource can be read with `GET`. Some can also be changed — see the table under
[Resources](#resources). Changing data needs an API key that is allowed to change data;
see [Authentication](/authentication/#keys-that-can-change-data).

## Base URL

```
https://api.stocksmith.io/api/v1
```

The previous base URL (`https://app.craftybase.com/api/v1`) returns a `302` redirect to
the new host. Update your clients rather than relying on it — many HTTP clients drop the
`Authorization` header when following cross-host redirects.

## Quick start

1. **Generate an API key** in Stocksmith under **Settings → API Keys** (Business and Growth plans). See [Authentication](/authentication/).
2. **Verify the key** with the ping endpoint, passing it as a Bearer token:

   ```bash
   curl https://api.stocksmith.io/api/v1/ping \
     -H "Authorization: Bearer live_your_key_here"
   ```

3. **Explore the endpoints** in the [API Reference](/reference/).

## Resources

| Resource | Endpoints |
|----------|-----------|
| Ping | `GET /ping` — health check, verifies the token |
| Account | `GET /account` |
| Materials | `GET /materials`, `GET /materials/{id}`, `POST /materials`, `PATCH /materials/{id}` |
| Products | `GET /products`, `GET /products/{id}` |
| Components | `GET /components`, `GET /components/{id}` |
| Recipes | `GET /recipes`, `GET /recipes/{id}`, `POST /recipes`, `PATCH /recipes/{id}` |
| Manufactures | `GET /manufactures`, `GET /manufactures/{id}`, `POST /manufactures`, `PATCH /manufactures/{id}`, `DELETE /manufactures/{id}` |
| Expenses | `GET /expenses`, `GET /expenses/{id}`, `POST /expenses` |
| Orders | `GET /orders`, `GET /orders/{id}` — newest first; filter by `costed`. `POST /orders`, `PATCH /orders/{id}` |
| Inventory adjustments | `GET /inventory_adjustments` (materials and components), `GET /materials/{material_id}/inventory_adjustments`, `GET /components/{component_id}/inventory_adjustments`, `GET /products/{product_id}/inventory_adjustments` |
| Manual inventory adjustments | `POST /materials/{material_id}/inventory_adjustments`, `DELETE /materials/{material_id}/inventory_adjustments/{id}`, `POST /components/{component_id}/inventory_adjustments`, `DELETE /components/{component_id}/inventory_adjustments/{id}`, `POST /products/{product_id}/inventory_adjustments`, `DELETE /products/{product_id}/inventory_adjustments/{id}` — only manual adjustments can be deleted |

## Filtering catalog lists

The catalog list endpoints (`/materials`, `/products`, `/components`) accept these
optional filters, combined with AND:

| Parameter | Behaviour |
|-----------|-----------|
| `state` | `active` (default), `archived`, or `all`. |
| `name` | Substring match on name. |
| `sku` | Exact SKU match. |
| `category_name` | Substring match on category name. |

## Conventions

- All responses are JSON.
- The API uses **customer-facing names**: `materials` and `products` (not the internal
  "items" / "projects").
- List endpoints are paginated — see [Pagination](/pagination/).
- Money values are objects with a decimal-string `amount` and a `currency_code` — never
  bare floats: `{ "amount": "8.75", "currency_code": "USD" }`.
- Timestamps are ISO 8601 strings.
