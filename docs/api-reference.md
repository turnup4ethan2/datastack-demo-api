# DataStack API Reference

> Covers DataStack API `v2.1.0`. Generated from the route definitions in `app/routes/` and `app/main.py`.

## Authentication

All endpoints except `GET /health` require a bearer token in the `Authorization` header:

```
Authorization: Bearer <token>
```

The `api_key` query parameter is deprecated and no longer accepted. Requests that omit the `Authorization` header are rejected with `422 Unprocessable Entity`.

---

## Health

### GET /health

Returns the service liveness status. No authentication required.

**Response** — `200 OK`

| Field    | Type     | Description            |
|----------|----------|------------------------|
| `status` | `string` | Always `"ok"`.         |

```json
{
  "status": "ok"
}
```

**Curl example**

```bash
curl https://api.datastack.io/health
```

---

## Users

### GET /users

Returns all users in the given organization.

**Authentication** — `Authorization: Bearer <token>`

**Query parameters**

| Field             | Type     | Required | Description                          |
|-------------------|----------|----------|--------------------------------------|
| `organization_id` | `string` | Yes      | ID of the organization to list users for. |

**Response** — `200 OK`

Array of user objects:

| Field             | Type     | Description                                   |
|-------------------|----------|-----------------------------------------------|
| `id`              | `string` | User ID (e.g. `usr_abc123`).                  |
| `email`           | `string` | User email address.                           |
| `name`            | `string` | Display name.                                 |
| `role`            | `string` | One of `admin`, `member`, `viewer`.           |
| `organization_id` | `string` | Organization the user belongs to.             |
| `created_at`      | `string` | ISO 8601 creation timestamp (UTC).            |

```json
[
  {
    "id": "usr_abc123",
    "email": "alice@datastack.io",
    "name": "Alice",
    "role": "admin",
    "organization_id": "org_xyz",
    "created_at": "2026-01-01T00:00:00Z"
  }
]
```

**Curl example**

```bash
curl "https://api.datastack.io/users?organization_id=org_xyz" \
  -H "Authorization: Bearer $DATASTACK_TOKEN"
```

---

### POST /users

Creates a new user. Requires the `admin` role on the target organization.

**Authentication** — `Authorization: Bearer <token>`

**Request body**

| Field             | Type     | Required | Description                                                     |
|-------------------|----------|----------|-----------------------------------------------------------------|
| `email`           | `string` | Yes      | Valid email address (validated; invalid values return `422`).   |
| `name`            | `string` | Yes      | Display name.                                                   |
| `role`            | `string` | No       | One of `admin`, `member`, `viewer`. Default: `member`.          |
| `organization_id` | `string` | Yes      | Organization to create the user in.                             |

```json
{
  "email": "alice@datastack.io",
  "name": "Alice",
  "role": "member",
  "organization_id": "org_xyz"
}
```

**Response** — `201 Created`

Returns the created user object (same fields as `GET /users/{user_id}`).

```json
{
  "id": "usr_abc123",
  "email": "alice@datastack.io",
  "name": "Alice",
  "role": "member",
  "organization_id": "org_xyz",
  "created_at": "2026-03-20T00:00:00Z"
}
```

**Curl example**

```bash
curl -X POST https://api.datastack.io/users \
  -H "Authorization: Bearer $DATASTACK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "alice@datastack.io", "name": "Alice", "role": "member", "organization_id": "org_xyz"}'
```

---

### GET /users/{user_id}

Fetches a single user by ID.

**Authentication** — `Authorization: Bearer <token>`

**Path parameters**

| Field     | Type     | Required | Description |
|-----------|----------|----------|-------------|
| `user_id` | `string` | Yes      | User ID.    |

**Response** — `200 OK`

| Field             | Type     | Description                         |
|-------------------|----------|-------------------------------------|
| `id`              | `string` | User ID.                            |
| `email`           | `string` | User email address.                 |
| `name`            | `string` | Display name.                       |
| `role`            | `string` | One of `admin`, `member`, `viewer`. |
| `organization_id` | `string` | Organization the user belongs to.   |
| `created_at`      | `string` | ISO 8601 creation timestamp (UTC).  |

```json
{
  "id": "usr_abc123",
  "email": "alice@datastack.io",
  "name": "Alice",
  "role": "admin",
  "organization_id": "org_xyz",
  "created_at": "2026-01-01T00:00:00Z"
}
```

**Curl example**

```bash
curl https://api.datastack.io/users/usr_abc123 \
  -H "Authorization: Bearer $DATASTACK_TOKEN"
```

---

### DELETE /users/{user_id}

Permanently deletes a user. You cannot delete your own account.

**Authentication** — `Authorization: Bearer <token>`

**Path parameters**

| Field     | Type     | Required | Description          |
|-----------|----------|----------|----------------------|
| `user_id` | `string` | Yes      | ID of user to delete. |

**Response** — `204 No Content`

Empty body.

**Curl example**

```bash
curl -X DELETE https://api.datastack.io/users/usr_abc123 \
  -H "Authorization: Bearer $DATASTACK_TOKEN"
```

---

## Products

### GET /products

Lists all products in the catalog, optionally filtered by tag.

**Authentication** — `Authorization: Bearer <token>`

**Query parameters**

| Field | Type     | Required | Description                               |
|-------|----------|----------|-------------------------------------------|
| `tag` | `string` | No       | Return only products with this tag.       |

**Response** — `200 OK`

Array of product objects:

| Field             | Type       | Description                          |
|-------------------|------------|--------------------------------------|
| `id`              | `string`   | Product ID (e.g. `prod_001`).        |
| `name`            | `string`   | Product name.                        |
| `description`     | `string`   | Product description.                 |
| `price_cents`     | `integer`  | Price in USD cents (e.g. `4999` = $49.99). |
| `sku`             | `string`   | Stock-keeping unit.                  |
| `inventory_count` | `integer`  | Units in stock.                      |
| `tags`            | `string[]` | Product tags.                        |
| `created_at`      | `string`   | ISO 8601 creation timestamp (UTC).   |

```json
[
  {
    "id": "prod_001",
    "name": "Widget Pro",
    "description": "Our best-selling widget.",
    "price_cents": 4999,
    "sku": "WGT-PRO-001",
    "inventory_count": 142,
    "tags": ["hardware", "featured"],
    "created_at": "2026-01-15T00:00:00Z"
  }
]
```

**Curl example**

```bash
curl "https://api.datastack.io/products?tag=featured" \
  -H "Authorization: Bearer $DATASTACK_TOKEN"
```

---

### POST /products

Creates a new product in the catalog.

**Authentication** — `Authorization: Bearer <token>`

**Request body**

| Field             | Type       | Required | Description                                 |
|-------------------|------------|----------|---------------------------------------------|
| `name`            | `string`   | Yes      | Product name.                               |
| `description`     | `string`   | Yes      | Product description.                        |
| `price_cents`     | `integer`  | Yes      | Price in USD cents.                         |
| `sku`             | `string`   | Yes      | Stock-keeping unit.                         |
| `inventory_count` | `integer`  | No       | Units in stock. Default: `0`.               |
| `tags`            | `string[]` | No       | Product tags. Default: `[]`.                |

```json
{
  "name": "Widget Pro",
  "description": "Our best-selling widget.",
  "price_cents": 4999,
  "sku": "WGT-PRO-001",
  "inventory_count": 142,
  "tags": ["hardware", "featured"]
}
```

**Response** — `201 Created`

Returns the created product object (same fields as `GET /products/{product_id}`).

```json
{
  "id": "prod_001",
  "name": "Widget Pro",
  "description": "Our best-selling widget.",
  "price_cents": 4999,
  "sku": "WGT-PRO-001",
  "inventory_count": 142,
  "tags": ["hardware", "featured"],
  "created_at": "2026-03-20T00:00:00Z"
}
```

**Curl example**

```bash
curl -X POST https://api.datastack.io/products \
  -H "Authorization: Bearer $DATASTACK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Widget Pro", "description": "Our best-selling widget.", "price_cents": 4999, "sku": "WGT-PRO-001", "inventory_count": 142, "tags": ["hardware", "featured"]}'
```

---

### GET /products/{product_id}

Fetches a single product by ID.

**Authentication** — `Authorization: Bearer <token>`

**Path parameters**

| Field        | Type     | Required | Description |
|--------------|----------|----------|-------------|
| `product_id` | `string` | Yes      | Product ID. |

**Response** — `200 OK`

| Field             | Type       | Description                          |
|-------------------|------------|--------------------------------------|
| `id`              | `string`   | Product ID.                          |
| `name`            | `string`   | Product name.                        |
| `description`     | `string`   | Product description.                 |
| `price_cents`     | `integer`  | Price in USD cents.                  |
| `sku`             | `string`   | Stock-keeping unit.                  |
| `inventory_count` | `integer`  | Units in stock.                      |
| `tags`            | `string[]` | Product tags.                        |
| `created_at`      | `string`   | ISO 8601 creation timestamp (UTC).   |

```json
{
  "id": "prod_001",
  "name": "Widget Pro",
  "description": "Our best-selling widget.",
  "price_cents": 4999,
  "sku": "WGT-PRO-001",
  "inventory_count": 142,
  "tags": ["hardware", "featured"],
  "created_at": "2026-01-15T00:00:00Z"
}
```

**Curl example**

```bash
curl https://api.datastack.io/products/prod_001 \
  -H "Authorization: Bearer $DATASTACK_TOKEN"
```

---

## Orders

Order status is one of: `pending`, `confirmed`, `shipped`, `delivered`, `cancelled`.

**Order object**

| Field              | Type             | Description                                                  |
|--------------------|------------------|--------------------------------------------------------------|
| `id`               | `string`         | Order ID (e.g. `ord_001`).                                   |
| `user_id`          | `string`         | ID of the user who placed the order.                         |
| `items`            | `OrderItem[]`    | Line items (see below).                                      |
| `shipping_address` | `string`         | Shipping address.                                            |
| `status`           | `string`         | Order status (see enum above).                               |
| `total_cents`      | `integer`        | Order total in USD cents: sum of `quantity * unit_price_cents`. |
| `promo_code`       | `string \| null` | Promo code supplied at creation, or `null`.                  |
| `tracking_number`  | `string \| null` | Carrier tracking number, or `null`.                          |
| `created_at`       | `string`         | ISO 8601 creation timestamp (UTC).                           |
| `updated_at`       | `string`         | ISO 8601 last-update timestamp (UTC).                        |

**OrderItem object**

| Field              | Type      | Description                  |
|--------------------|-----------|------------------------------|
| `product_id`       | `string`  | Product ID.                  |
| `quantity`         | `integer` | Number of units.             |
| `unit_price_cents` | `integer` | Price per unit in USD cents. |

---

### POST /orders

Places a new order. Inventory is reserved immediately and payment is captured asynchronously; the order is returned in `pending` status.

**Authentication** — `Authorization: Bearer <token>`

**Request body**

| Field               | Type             | Required | Description                                          |
|---------------------|------------------|----------|------------------------------------------------------|
| `user_id`           | `string`         | Yes      | ID of the user placing the order.                    |
| `items`             | `OrderItem[]`    | Yes      | Line items; each requires `product_id`, `quantity`, `unit_price_cents`. |
| `shipping_address`  | `string`         | Yes      | Shipping address.                                    |
| `promo_code`        | `string`         | No       | Promo code. Default: `null`.                         |
| `priority_shipping` | `boolean`        | No       | Request priority shipping. Default: `false`. Not returned in the response. |
| `gift_message`      | `string`         | No       | Gift message to include. Default: `null`. Not returned in the response. |

```json
{
  "user_id": "usr_abc123",
  "items": [
    { "product_id": "prod_001", "quantity": 2, "unit_price_cents": 4999 }
  ],
  "shipping_address": "123 Main St, San Francisco, CA 94105",
  "promo_code": "SPRING10",
  "priority_shipping": true,
  "gift_message": "Happy birthday!"
}
```

**Response** — `201 Created`

Returns the order object.

```json
{
  "id": "ord_001",
  "user_id": "usr_abc123",
  "items": [
    { "product_id": "prod_001", "quantity": 2, "unit_price_cents": 4999 }
  ],
  "shipping_address": "123 Main St, San Francisco, CA 94105",
  "status": "pending",
  "total_cents": 9998,
  "promo_code": "SPRING10",
  "tracking_number": null,
  "created_at": "2026-03-20T00:00:00Z",
  "updated_at": "2026-03-20T00:00:00Z"
}
```

**Curl example**

```bash
curl -X POST https://api.datastack.io/orders \
  -H "Authorization: Bearer $DATASTACK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "usr_abc123", "items": [{"product_id": "prod_001", "quantity": 2, "unit_price_cents": 4999}], "shipping_address": "123 Main St, San Francisco, CA 94105", "promo_code": "SPRING10", "priority_shipping": true, "gift_message": "Happy birthday!"}'
```

---

### GET /orders/{order_id}

Fetches a single order by ID. Users can only fetch their own orders.

**Authentication** — `Authorization: Bearer <token>`

**Path parameters**

| Field      | Type     | Required | Description |
|------------|----------|----------|-------------|
| `order_id` | `string` | Yes      | Order ID.   |

**Response** — `200 OK`

Returns the order object.

```json
{
  "id": "ord_001",
  "user_id": "usr_abc123",
  "items": [
    { "product_id": "prod_001", "quantity": 2, "unit_price_cents": 4999 }
  ],
  "shipping_address": "123 Main St, San Francisco, CA 94105",
  "status": "shipped",
  "total_cents": 9998,
  "promo_code": null,
  "tracking_number": "1Z999AA10123456784",
  "created_at": "2026-03-18T10:00:00Z",
  "updated_at": "2026-03-19T08:30:00Z"
}
```

**Curl example**

```bash
curl https://api.datastack.io/orders/ord_001 \
  -H "Authorization: Bearer $DATASTACK_TOKEN"
```

---

### PATCH /orders/{order_id}/status

Updates an order's status. Only admins can transition to `confirmed`, `shipped`, or `delivered`; users may cancel their own `pending` orders.

**Authentication** — `Authorization: Bearer <token>`

**Path parameters**

| Field      | Type     | Required | Description |
|------------|----------|----------|-------------|
| `order_id` | `string` | Yes      | Order ID.   |

**Request body**

| Field             | Type     | Required | Description                                                          |
|-------------------|----------|----------|----------------------------------------------------------------------|
| `status`          | `string` | Yes      | One of `pending`, `confirmed`, `shipped`, `delivered`, `cancelled`.  |
| `tracking_number` | `string` | No       | Carrier tracking number. Default: `null`.                            |

```json
{
  "status": "shipped",
  "tracking_number": "1Z999AA10123456784"
}
```

**Response** — `200 OK`

Returns the updated order object.

```json
{
  "id": "ord_001",
  "user_id": "usr_abc123",
  "items": [
    { "product_id": "prod_001", "quantity": 2, "unit_price_cents": 4999 }
  ],
  "shipping_address": "123 Main St, San Francisco, CA 94105",
  "status": "shipped",
  "total_cents": 9998,
  "promo_code": null,
  "tracking_number": "1Z999AA10123456784",
  "created_at": "2026-03-18T10:00:00Z",
  "updated_at": "2026-03-20T00:00:00Z"
}
```

**Curl example**

```bash
curl -X PATCH https://api.datastack.io/orders/ord_001/status \
  -H "Authorization: Bearer $DATASTACK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "shipped", "tracking_number": "1Z999AA10123456784"}'
```

---

## Error Codes

| Code | Meaning                                                                 |
|------|-------------------------------------------------------------------------|
| 400  | Bad request                                                             |
| 401  | Invalid or expired bearer token                                         |
| 403  | Authenticated but not permitted (e.g. non-admin creating users or confirming orders) |
| 404  | Resource not found                                                      |
| 422  | Validation error (missing `Authorization` header, missing/invalid fields, invalid `status` value) |
| 500  | Internal server error                                                   |
