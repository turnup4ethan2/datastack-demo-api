# DataStack API Reference

API version: `2.1.0`

## Authentication

All resource endpoints require Bearer token authentication passed via the `Authorization` HTTP header:

```
Authorization: Bearer <token>
```

The legacy `api_key` query parameter is no longer supported. The `GET /health` endpoint does not require authentication.

---

## Health

### GET /health

Returns the health status of the API service.

**Authentication**

None required.

**Request**

No path parameters, query parameters, or request body.

**Response** — `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | Service health status (e.g., `"ok"`) |

```json
{
  "status": "ok"
}
```

**Curl Example**

```bash
curl -X GET "https://api.datastack.io/health"
```

---

## Users

### GET /users

Returns all users in the specified organization.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Query Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `organization_id` | `string` | Yes | ID of the organization whose users to list |

**Response** — `200 OK`

Returns a JSON array of user objects.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier |
| `email` | `string` | User's email address |
| `name` | `string` | User's display name |
| `role` | `string` | User role: `"admin"`, `"member"`, or `"viewer"` |
| `organization_id` | `string` | ID of the organization the user belongs to |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |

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

**Curl Example**

```bash
curl -X GET "https://api.datastack.io/users?organization_id=org_xyz" \
  -H "Authorization: Bearer <token>"
```

---

### POST /users

Creates a new user in an organization; requires the `admin` role on the organization.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Request Body*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | `string` | Yes | Valid email address (`EmailStr`) |
| `name` | `string` | Yes | User's display name |
| `role` | `string` | No | User role: `"admin"`, `"member"`, or `"viewer"`. Defaults to `"member"` |
| `organization_id` | `string` | Yes | ID of the organization the user belongs to |

```json
{
  "email": "alice@datastack.io",
  "name": "Alice",
  "role": "member",
  "organization_id": "org_xyz"
}
```

**Response** — `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier |
| `email` | `string` | User's email address |
| `name` | `string` | User's display name |
| `role` | `string` | User role: `"admin"`, `"member"`, or `"viewer"` |
| `organization_id` | `string` | ID of the organization the user belongs to |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |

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

**Curl Example**

```bash
curl -X POST "https://api.datastack.io/users" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@datastack.io",
    "name": "Alice",
    "role": "member",
    "organization_id": "org_xyz"
  }'
```

---

### GET /users/{user_id}

Fetches a single user by their ID.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Path Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique identifier of the user |

**Response** — `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier |
| `email` | `string` | User's email address |
| `name` | `string` | User's display name |
| `role` | `string` | User role: `"admin"`, `"member"`, or `"viewer"` |
| `organization_id` | `string` | ID of the organization the user belongs to |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |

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

**Curl Example**

```bash
curl -X GET "https://api.datastack.io/users/usr_abc123" \
  -H "Authorization: Bearer <token>"
```

---

### DELETE /users/{user_id}

Permanently deletes a user by ID; users cannot delete their own account.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Path Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique identifier of the user to delete |

**Response** — `204 No Content`

Returns an empty response body on success.

**Curl Example**

```bash
curl -X DELETE "https://api.datastack.io/users/usr_abc123" \
  -H "Authorization: Bearer <token>"
```

---

## Products

### GET /products

Lists all products in the catalog, optionally filtered by tag.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Query Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag` | `string` | No | Filter products by tag |

**Response** — `200 OK`

Returns a JSON array of product objects.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier |
| `name` | `string` | Product name |
| `description` | `string` | Product description |
| `price_cents` | `integer` | Product price in USD cents |
| `sku` | `string` | Stock keeping unit code |
| `inventory_count` | `integer` | Number of units currently in stock |
| `tags` | `array[string]` | List of product tags |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |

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

**Curl Example**

```bash
curl -X GET "https://api.datastack.io/products?tag=featured" \
  -H "Authorization: Bearer <token>"
```

---

### POST /products

Creates a new product in the catalog.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Request Body*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | Product name |
| `description` | `string` | Yes | Product description |
| `price_cents` | `integer` | Yes | Product price in USD cents |
| `sku` | `string` | Yes | Stock keeping unit code |
| `inventory_count` | `integer` | No | Initial inventory count. Defaults to `0` |
| `tags` | `array[string]` | No | List of product tags. Defaults to `[]` |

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

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier |
| `name` | `string` | Product name |
| `description` | `string` | Product description |
| `price_cents` | `integer` | Product price in USD cents |
| `sku` | `string` | Stock keeping unit code |
| `inventory_count` | `integer` | Number of units currently in stock |
| `tags` | `array[string]` | List of product tags |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |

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

**Curl Example**

```bash
curl -X POST "https://api.datastack.io/products" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Widget Pro",
    "description": "Our best-selling widget.",
    "price_cents": 4999,
    "sku": "WGT-PRO-001",
    "inventory_count": 142,
    "tags": ["hardware", "featured"]
  }'
```

---

### GET /products/{product_id}

Fetches a single product by its ID.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Path Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | `string` | Yes | Unique identifier of the product |

**Response** — `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier |
| `name` | `string` | Product name |
| `description` | `string` | Product description |
| `price_cents` | `integer` | Product price in USD cents |
| `sku` | `string` | Stock keeping unit code |
| `inventory_count` | `integer` | Number of units currently in stock |
| `tags` | `array[string]` | List of product tags |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |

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

**Curl Example**

```bash
curl -X GET "https://api.datastack.io/products/prod_001" \
  -H "Authorization: Bearer <token>"
```

---

## Orders

### POST /orders

Places a new order in `"pending"` status; inventory is reserved immediately and payment is captured asynchronously.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Request Body*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | ID of the user placing the order |
| `items` | `array[object]` | Yes | List of line items in the order |
| `items[].product_id` | `string` | Yes | ID of the product |
| `items[].quantity` | `integer` | Yes | Quantity of the product ordered |
| `items[].unit_price_cents` | `integer` | Yes | Unit price in USD cents |
| `shipping_address` | `string` | Yes | Destination shipping address |
| `promo_code` | `string` | No | Promotional code to apply. Defaults to `null` |
| `priority_shipping` | `boolean` | No | Whether to enable priority shipping. Defaults to `false` |
| `gift_message` | `string` | No | Gift message to include with the order. Defaults to `null` |

```json
{
  "user_id": "usr_abc123",
  "items": [
    {
      "product_id": "prod_001",
      "quantity": 2,
      "unit_price_cents": 4999
    }
  ],
  "shipping_address": "123 Main St, San Francisco, CA 94105",
  "promo_code": "SAVE10",
  "priority_shipping": false,
  "gift_message": "Happy birthday!"
}
```

**Response** — `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier |
| `user_id` | `string` | ID of the user who placed the order |
| `items` | `array[object]` | Ordered line items (`product_id`: `string`, `quantity`: `integer`, `unit_price_cents`: `integer` in USD cents) |
| `shipping_address` | `string` | Destination shipping address |
| `status` | `string` | Order status: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`. Newly created orders start as `"pending"` |
| `total_cents` | `integer` | Total order amount in USD cents (sum of `quantity * unit_price_cents` across `items`) |
| `promo_code` | `string \| null` | Applied promotional code, or `null` |
| `tracking_number` | `string \| null` | Carrier tracking number, or `null` |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |
| `updated_at` | `string` | ISO 8601 UTC last-updated timestamp |

```json
{
  "id": "ord_001",
  "user_id": "usr_abc123",
  "items": [
    {
      "product_id": "prod_001",
      "quantity": 2,
      "unit_price_cents": 4999
    }
  ],
  "shipping_address": "123 Main St, San Francisco, CA 94105",
  "status": "pending",
  "total_cents": 9998,
  "promo_code": "SAVE10",
  "tracking_number": null,
  "created_at": "2026-03-20T00:00:00Z",
  "updated_at": "2026-03-20T00:00:00Z"
}
```

**Curl Example**

```bash
curl -X POST "https://api.datastack.io/orders" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "usr_abc123",
    "items": [
      {
        "product_id": "prod_001",
        "quantity": 2,
        "unit_price_cents": 4999
      }
    ],
    "shipping_address": "123 Main St, San Francisco, CA 94105",
    "promo_code": "SAVE10",
    "priority_shipping": false,
    "gift_message": "Happy birthday!"
  }'
```

---

### GET /orders/{order_id}

Fetches a single order by its ID; users can only fetch their own orders.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Path Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique identifier of the order |

**Response** — `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier |
| `user_id` | `string` | ID of the user who placed the order |
| `items` | `array[object]` | Ordered line items (`product_id`: `string`, `quantity`: `integer`, `unit_price_cents`: `integer` in USD cents) |
| `shipping_address` | `string` | Destination shipping address |
| `status` | `string` | Order status: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"` |
| `total_cents` | `integer` | Total order amount in USD cents |
| `promo_code` | `string \| null` | Applied promotional code, or `null` |
| `tracking_number` | `string \| null` | Carrier tracking number, or `null` |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |
| `updated_at` | `string` | ISO 8601 UTC last-updated timestamp |

```json
{
  "id": "ord_001",
  "user_id": "usr_abc123",
  "items": [
    {
      "product_id": "prod_001",
      "quantity": 2,
      "unit_price_cents": 4999
    }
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

**Curl Example**

```bash
curl -X GET "https://api.datastack.io/orders/ord_001" \
  -H "Authorization: Bearer <token>"
```

---

### PATCH /orders/{order_id}/status

Updates the status of an order; only admins can transition to `"confirmed"`, `"shipped"`, or `"delivered"`, while users may cancel their own `"pending"` orders.

**Authentication**

`Authorization: Bearer <token>`

**Request**

*Path Parameters*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique identifier of the order |

*Request Body*

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | `string` | Yes | New order status: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"` |
| `tracking_number` | `string` | No | Carrier tracking number. Defaults to `null` |

```json
{
  "status": "shipped",
  "tracking_number": "1Z999AA10123456784"
}
```

**Response** — `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier |
| `user_id` | `string` | ID of the user who placed the order |
| `items` | `array[object]` | Ordered line items (`product_id`: `string`, `quantity`: `integer`, `unit_price_cents`: `integer` in USD cents) |
| `shipping_address` | `string` | Destination shipping address |
| `status` | `string` | Order status: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"` |
| `total_cents` | `integer` | Total order amount in USD cents |
| `promo_code` | `string \| null` | Applied promotional code, or `null` |
| `tracking_number` | `string \| null` | Carrier tracking number, or `null` |
| `created_at` | `string` | ISO 8601 UTC creation timestamp |
| `updated_at` | `string` | ISO 8601 UTC last-updated timestamp |

```json
{
  "id": "ord_001",
  "user_id": "usr_abc123",
  "items": [
    {
      "product_id": "prod_001",
      "quantity": 2,
      "unit_price_cents": 4999
    }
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

**Curl Example**

```bash
curl -X PATCH "https://api.datastack.io/orders/ord_001/status" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "shipped",
    "tracking_number": "1Z999AA10123456784"
  }'
```

---

## Error Codes

| Code | Meaning |
|------|---------|
| `400` | Bad request |
| `401` | Unauthorized — missing or invalid Bearer token |
| `403` | Forbidden — insufficient permissions for this action |
| `404` | Resource not found |
| `422` | Unprocessable entity — request validation failed |
| `500` | Internal server error |
