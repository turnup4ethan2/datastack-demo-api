# DataStack API Reference

Base URL: `https://api.datastack.io` (local development: `http://localhost:8000`)

API Version: `2.1.0`

## Authentication

All API endpoints (except `GET /health`) require a Bearer token passed in the `Authorization` header:

```
Authorization: Bearer <token>
```

> Query parameter API keys (`?api_key=...`) are deprecated and no longer accepted.

---

## Users

### GET /users

Returns all users in the given organization.

**Authentication**

`Authorization: Bearer <token>`

**Query Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `organization_id` | `string` | Yes | ID of the organization to list users for |

**Response (`200 OK`)**

Returns an array of user objects:

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user ID |
| `email` | `string` | User's email address |
| `name` | `string` | User's display name |
| `role` | `string` | User role (`"admin"`, `"member"`, or `"viewer"`) |
| `organization_id` | `string` | ID of the user's organization |
| `created_at` | `string` | Creation timestamp (ISO 8601) |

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

Creates a new user; requires the `admin` role on the organization.

**Authentication**

`Authorization: Bearer <token>`

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | `string` | Yes | Valid email address |
| `name` | `string` | Yes | User's display name |
| `role` | `string` | No | User role; defaults to `"member"`. Valid values: `"admin"`, `"member"`, `"viewer"` |
| `organization_id` | `string` | Yes | ID of the organization the user belongs to |

```json
{
  "email": "bob@datastack.io",
  "name": "Bob",
  "role": "member",
  "organization_id": "org_xyz"
}
```

**Response (`201 Created`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user ID |
| `email` | `string` | User's email address |
| `name` | `string` | User's display name |
| `role` | `string` | User role (`"admin"`, `"member"`, or `"viewer"`) |
| `organization_id` | `string` | ID of the user's organization |
| `created_at` | `string` | Creation timestamp (ISO 8601) |

```json
{
  "id": "usr_abc123",
  "email": "bob@datastack.io",
  "name": "Bob",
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
    "email": "bob@datastack.io",
    "name": "Bob",
    "role": "member",
    "organization_id": "org_xyz"
  }'
```

---

### GET /users/{user_id}

Fetches a single user by ID.

**Authentication**

`Authorization: Bearer <token>`

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique ID of the user to fetch |

**Response (`200 OK`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user ID |
| `email` | `string` | User's email address |
| `name` | `string` | User's display name |
| `role` | `string` | User role (`"admin"`, `"member"`, or `"viewer"`) |
| `organization_id` | `string` | ID of the user's organization |
| `created_at` | `string` | Creation timestamp (ISO 8601) |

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

Permanently deletes a user; callers cannot delete their own account.

**Authentication**

`Authorization: Bearer <token>`

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique ID of the user to delete |

**Response (`204 No Content`)**

Returns an empty response body on success.

**Curl Example**

```bash
curl -X DELETE "https://api.datastack.io/users/usr_abc123" \
  -H "Authorization: Bearer <token>"
```

---

## Products

### GET /products

Lists all products in the catalog, with optional filtering by tag.

**Authentication**

`Authorization: Bearer <token>`

**Query Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag` | `string` | No | Filter products by a single tag |

**Response (`200 OK`)**

Returns an array of product objects:

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product ID |
| `name` | `string` | Product name |
| `description` | `string` | Product description |
| `price_cents` | `integer` | Price in USD cents (e.g., `4999` = $49.99) |
| `sku` | `string` | Stock keeping unit identifier |
| `inventory_count` | `integer` | Available inventory count |
| `tags` | `array<string>` | Tags associated with the product |
| `created_at` | `string` | Creation timestamp (ISO 8601) |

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

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | Product name |
| `description` | `string` | Yes | Product description |
| `price_cents` | `integer` | Yes | Price in USD cents (e.g., `4999` = $49.99) |
| `sku` | `string` | Yes | Stock keeping unit identifier |
| `inventory_count` | `integer` | No | Initial inventory count; defaults to `0` |
| `tags` | `array<string>` | No | Product tags; defaults to `[]` |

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

**Response (`201 Created`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product ID |
| `name` | `string` | Product name |
| `description` | `string` | Product description |
| `price_cents` | `integer` | Price in USD cents |
| `sku` | `string` | Stock keeping unit identifier |
| `inventory_count` | `integer` | Available inventory count |
| `tags` | `array<string>` | Tags associated with the product |
| `created_at` | `string` | Creation timestamp (ISO 8601) |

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

Fetches a single product by ID.

**Authentication**

`Authorization: Bearer <token>`

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | `string` | Yes | Unique ID of the product to fetch |

**Response (`200 OK`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product ID |
| `name` | `string` | Product name |
| `description` | `string` | Product description |
| `price_cents` | `integer` | Price in USD cents |
| `sku` | `string` | Stock keeping unit identifier |
| `inventory_count` | `integer` | Available inventory count |
| `tags` | `array<string>` | Tags associated with the product |
| `created_at` | `string` | Creation timestamp (ISO 8601) |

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

Places a new order; inventory is reserved immediately, payment is captured asynchronously, and the order is created with status `"pending"`.

**Authentication**

`Authorization: Bearer <token>`

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | ID of the user placing the order |
| `items` | `array<OrderItem>` | Yes | Line items in the order (see `OrderItem` fields below) |
| `shipping_address` | `string` | Yes | Delivery address for the order |
| `promo_code` | `string \| null` | No | Optional promotional code; defaults to `null` |
| `priority_shipping` | `boolean` | No | Whether to expedite shipping; defaults to `false` |
| `gift_message` | `string \| null` | No | Optional gift message to include with the order; defaults to `null` |

`OrderItem` object fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | `string` | Yes | ID of the product being ordered |
| `quantity` | `integer` | Yes | Number of units |
| `unit_price_cents` | `integer` | Yes | Unit price in USD cents |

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
  "promo_code": null,
  "priority_shipping": false,
  "gift_message": "Happy birthday!"
}
```

**Response (`201 Created`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order ID |
| `user_id` | `string` | ID of the user who placed the order |
| `items` | `array<OrderItem>` | Ordered line items (`product_id`, `quantity`, `unit_price_cents` in USD cents) |
| `shipping_address` | `string` | Delivery address |
| `status` | `string` | Order status (`"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`); initially `"pending"` |
| `total_cents` | `integer` | Order total in USD cents (sum of `quantity * unit_price_cents`) |
| `promo_code` | `string \| null` | Applied promotional code, or `null` |
| `tracking_number` | `string \| null` | Carrier tracking number, or `null` |
| `created_at` | `string` | Creation timestamp (ISO 8601) |
| `updated_at` | `string` | Last update timestamp (ISO 8601) |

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
  "promo_code": null,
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
    "promo_code": null,
    "priority_shipping": false,
    "gift_message": "Happy birthday!"
  }'
```

---

### GET /orders/{order_id}

Fetches a single order by ID; users can only fetch their own orders.

**Authentication**

`Authorization: Bearer <token>`

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique ID of the order to fetch |

**Response (`200 OK`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order ID |
| `user_id` | `string` | ID of the user who placed the order |
| `items` | `array<OrderItem>` | Ordered line items (`product_id`, `quantity`, `unit_price_cents` in USD cents) |
| `shipping_address` | `string` | Delivery address |
| `status` | `string` | Order status (`"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`) |
| `total_cents` | `integer` | Order total in USD cents |
| `promo_code` | `string \| null` | Applied promotional code, or `null` |
| `tracking_number` | `string \| null` | Carrier tracking number, or `null` |
| `created_at` | `string` | Creation timestamp (ISO 8601) |
| `updated_at` | `string` | Last update timestamp (ISO 8601) |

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

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique ID of the order to update |

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | `string` | Yes | New order status. Valid values: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, `"cancelled"` |
| `tracking_number` | `string \| null` | No | Carrier tracking number; defaults to `null` |

```json
{
  "status": "shipped",
  "tracking_number": "1Z999AA10123456784"
}
```

**Response (`200 OK`)**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order ID |
| `user_id` | `string` | ID of the user who placed the order |
| `items` | `array<OrderItem>` | Ordered line items (`product_id`, `quantity`, `unit_price_cents` in USD cents) |
| `shipping_address` | `string` | Delivery address |
| `status` | `string` | Updated order status (`"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`) |
| `total_cents` | `integer` | Order total in USD cents |
| `promo_code` | `string \| null` | Applied promotional code, or `null` |
| `tracking_number` | `string \| null` | Carrier tracking number, or `null` |
| `created_at` | `string` | Creation timestamp (ISO 8601) |
| `updated_at` | `string` | Last update timestamp (ISO 8601) |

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

## Health

### GET /health

Returns the health status of the API service.

**Authentication**

None required.

**Response (`200 OK`)**

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | Service status (`"ok"`) |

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

## Error Codes

| Code | Meaning |
|------|---------|
| `400` | Bad request |
| `401` | Unauthorized — missing or invalid Bearer token |
| `403` | Forbidden — insufficient permissions for this action |
| `404` | Resource not found |
| `422` | Unprocessable entity — request validation error |
| `500` | Internal server error |
