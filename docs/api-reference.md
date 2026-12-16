# DataStack API Reference

Base URL: `https://api.datastack.io` (local development: `http://localhost:8000`)

## Authentication

All API endpoints require a Bearer token passed in the `Authorization` header:

```
Authorization: Bearer <token>
```

> Query parameter API keys (`?api_key=...`) are deprecated and no longer supported.

---

## Users

### GET /users

Returns all users belonging to the specified organization.

**Authentication**

`Authorization: Bearer <token>`

**Request**

Query Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `organization_id` | `string` | Yes | ID of the organization to list users for. |

**Response**

Status: `200 OK`

Returns an array of user objects:

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier. |
| `email` | `string` | User email address. |
| `name` | `string` | User display name. |
| `role` | `string` | User role in the organization (`"admin"`, `"member"`, or `"viewer"`). |
| `organization_id` | `string` | ID of the organization the user belongs to. |
| `created_at` | `string` | ISO 8601 timestamp when the user was created. |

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

Creates a new user in the specified organization; requires the `admin` role on the organization.

**Authentication**

`Authorization: Bearer <token>`

**Request**

Request Body:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | `string` | Yes | Valid email address for the new user. |
| `name` | `string` | Yes | Display name for the new user. |
| `role` | `string` | No | Role assigned to the user (`"admin"`, `"member"`, or `"viewer"`). Defaults to `"member"`. |
| `organization_id` | `string` | Yes | ID of the organization to add the user to. |

```json
{
  "email": "bob@datastack.io",
  "name": "Bob",
  "role": "member",
  "organization_id": "org_xyz"
}
```

**Response**

Status: `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier. |
| `email` | `string` | User email address. |
| `name` | `string` | User display name. |
| `role` | `string` | User role in the organization (`"admin"`, `"member"`, or `"viewer"`). |
| `organization_id` | `string` | ID of the organization the user belongs to. |
| `created_at` | `string` | ISO 8601 timestamp when the user was created. |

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

**Request**

Path Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique identifier of the user to fetch. |

**Response**

Status: `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier. |
| `email` | `string` | User email address. |
| `name` | `string` | User display name. |
| `role` | `string` | User role in the organization (`"admin"`, `"member"`, or `"viewer"`). |
| `organization_id` | `string` | ID of the organization the user belongs to. |
| `created_at` | `string` | ISO 8601 timestamp when the user was created. |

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

**Request**

Path Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique identifier of the user to delete. |

**Response**

Status: `204 No Content`

Returns an empty response body.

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

Query Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag` | `string` | No | Filter products to those containing the specified tag. |

**Response**

Status: `200 OK`

Returns an array of product objects:

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier. |
| `name` | `string` | Product name. |
| `description` | `string` | Product description. |
| `price_cents` | `integer` | Product price in USD cents. |
| `sku` | `string` | Stock keeping unit identifier. |
| `inventory_count` | `integer` | Number of units currently in stock. |
| `tags` | `array<string>` | List of tags associated with the product. |
| `created_at` | `string` | ISO 8601 timestamp when the product was created. |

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

Request Body:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | Product name. |
| `description` | `string` | Yes | Product description. |
| `price_cents` | `integer` | Yes | Product price in USD cents. |
| `sku` | `string` | Yes | Stock keeping unit identifier. |
| `inventory_count` | `integer` | No | Initial number of units in stock. Defaults to `0`. |
| `tags` | `array<string>` | No | List of tags for the product. Defaults to `[]`. |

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

**Response**

Status: `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier. |
| `name` | `string` | Product name. |
| `description` | `string` | Product description. |
| `price_cents` | `integer` | Product price in USD cents. |
| `sku` | `string` | Stock keeping unit identifier. |
| `inventory_count` | `integer` | Number of units currently in stock. |
| `tags` | `array<string>` | List of tags associated with the product. |
| `created_at` | `string` | ISO 8601 timestamp when the product was created. |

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

**Request**

Path Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | `string` | Yes | Unique identifier of the product to fetch. |

**Response**

Status: `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier. |
| `name` | `string` | Product name. |
| `description` | `string` | Product description. |
| `price_cents` | `integer` | Product price in USD cents. |
| `sku` | `string` | Stock keeping unit identifier. |
| `inventory_count` | `integer` | Number of units currently in stock. |
| `tags` | `array<string>` | List of tags associated with the product. |
| `created_at` | `string` | ISO 8601 timestamp when the product was created. |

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

Places a new order, reserving inventory immediately, capturing payment asynchronously, and returning the order in `"pending"` status.

**Authentication**

`Authorization: Bearer <token>`

**Request**

Request Body:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | ID of the user placing the order. |
| `items` | `array<OrderItem>` | Yes | List of line items in the order. |
| `shipping_address` | `string` | Yes | Destination shipping address. |
| `promo_code` | `string \| null` | No | Optional promotional code. Defaults to `null`. |
| `priority_shipping` | `boolean` | No | Whether to enable priority shipping. Defaults to `false`. |
| `gift_message` | `string \| null` | No | Optional gift message to include with the order. Defaults to `null`. |

`OrderItem` object fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | `string` | Yes | Unique identifier of the product being ordered. |
| `quantity` | `integer` | Yes | Number of units ordered. |
| `unit_price_cents` | `integer` | Yes | Price per unit in USD cents. |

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
  "promo_code": "SPRING10",
  "priority_shipping": true,
  "gift_message": "Happy birthday!"
}
```

**Response**

Status: `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier. |
| `user_id` | `string` | ID of the user who placed the order. |
| `items` | `array<OrderItem>` | Line items included in the order (`product_id`, `quantity`, `unit_price_cents` in USD cents). |
| `shipping_address` | `string` | Destination shipping address. |
| `status` | `string` | Current order status (`"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`). Always `"pending"` on creation. |
| `total_cents` | `integer` | Total order amount in USD cents (`sum(quantity * unit_price_cents)`). |
| `promo_code` | `string \| null` | Applied promotional code, or `null` if none. |
| `tracking_number` | `string \| null` | Shipment tracking number (`null` on creation). |
| `created_at` | `string` | ISO 8601 timestamp when the order was created. |
| `updated_at` | `string` | ISO 8601 timestamp when the order was last updated. |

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
  "promo_code": "SPRING10",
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
    "promo_code": "SPRING10",
    "priority_shipping": true,
    "gift_message": "Happy birthday!"
  }'
```

---

### GET /orders/{order_id}

Fetches a single order by ID; users can only fetch their own orders.

**Authentication**

`Authorization: Bearer <token>`

**Request**

Path Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique identifier of the order to fetch. |

**Response**

Status: `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier. |
| `user_id` | `string` | ID of the user who placed the order. |
| `items` | `array<OrderItem>` | Line items included in the order (`product_id`, `quantity`, `unit_price_cents` in USD cents). |
| `shipping_address` | `string` | Destination shipping address. |
| `status` | `string` | Current order status (`"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`). |
| `total_cents` | `integer` | Total order amount in USD cents. |
| `promo_code` | `string \| null` | Applied promotional code, or `null` if none. |
| `tracking_number` | `string \| null` | Shipment tracking number, or `null` if not yet assigned. |
| `created_at` | `string` | ISO 8601 timestamp when the order was created. |
| `updated_at` | `string` | ISO 8601 timestamp when the order was last updated. |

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

Path Parameters:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique identifier of the order to update. |

Request Body:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | `string` | Yes | Target order status. Valid values: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, `"cancelled"`. |
| `tracking_number` | `string \| null` | No | Optional shipment tracking number. Defaults to `null`. |

```json
{
  "status": "shipped",
  "tracking_number": "1Z999AA10123456784"
}
```

**Response**

Status: `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier. |
| `user_id` | `string` | ID of the user who placed the order. |
| `items` | `array<OrderItem>` | Line items included in the order (`product_id`, `quantity`, `unit_price_cents` in USD cents). |
| `shipping_address` | `string` | Destination shipping address. |
| `status` | `string` | Updated order status (`"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, or `"cancelled"`). |
| `total_cents` | `integer` | Total order amount in USD cents. |
| `promo_code` | `string \| null` | Applied promotional code, or `null` if none. |
| `tracking_number` | `string \| null` | Shipment tracking number, or `null` if not provided. |
| `created_at` | `string` | ISO 8601 timestamp when the order was created. |
| `updated_at` | `string` | ISO 8601 timestamp when the order was last updated. |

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
| `403` | Forbidden — insufficient permissions |
| `404` | Resource not found |
| `422` | Validation error — invalid request parameters or body |
| `500` | Internal server error |
