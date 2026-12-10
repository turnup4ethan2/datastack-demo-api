# DataStack API Reference

**API Version:** `2.1.0`

**Base URL:** `https://api.datastack.io` (or `http://localhost:8000` when running locally)

## Authentication

All resource endpoints require Bearer token authentication via the `Authorization` header:

```
Authorization: Bearer <token>
```

> Query-parameter API keys (`?api_key=...`) are deprecated and no longer accepted.

---

## Users

### GET /users

Returns all users in the specified organization.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Query Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `organization_id` | `string` | Yes | ID of the organization whose users to list. |

#### Response

**Status:** `200 OK`

Returns a JSON array of user objects.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier. |
| `email` | `string` | User email address. |
| `name` | `string` | User full name. |
| `role` | `string` | Organization role: `"admin"`, `"member"`, or `"viewer"`. |
| `organization_id` | `string` | ID of the organization the user belongs to. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the user was created. |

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

#### Curl Example

```bash
curl -X GET "https://api.datastack.io/users?organization_id=org_xyz" \
  -H "Authorization: Bearer <token>"
```

---

### POST /users

Creates a new user in an organization; requires the `admin` role on the target organization.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | `string` | Yes | Valid email address for the user. |
| `name` | `string` | Yes | Full name of the user. |
| `role` | `string` | No | Role assigned to the user. Valid values: `"admin"`, `"member"`, `"viewer"`. Defaults to `"member"`. |
| `organization_id` | `string` | Yes | ID of the organization the user belongs to. |

```json
{
  "email": "alice@datastack.io",
  "name": "Alice",
  "role": "member",
  "organization_id": "org_xyz"
}
```

#### Response

**Status:** `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier. |
| `email` | `string` | User email address. |
| `name` | `string` | User full name. |
| `role` | `string` | Organization role: `"admin"`, `"member"`, or `"viewer"`. |
| `organization_id` | `string` | ID of the organization the user belongs to. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the user was created. |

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

#### Curl Example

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

Fetches a single user by ID.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique identifier of the user. |

#### Response

**Status:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique user identifier. |
| `email` | `string` | User email address. |
| `name` | `string` | User full name. |
| `role` | `string` | Organization role: `"admin"`, `"member"`, or `"viewer"`. |
| `organization_id` | `string` | ID of the organization the user belongs to. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the user was created. |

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

#### Curl Example

```bash
curl -X GET "https://api.datastack.io/users/usr_abc123" \
  -H "Authorization: Bearer <token>"
```

---

### DELETE /users/{user_id}

Permanently deletes a user; callers cannot delete their own account.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | Unique identifier of the user to delete. |

#### Response

**Status:** `204 No Content`

Returns an empty response body.

#### Curl Example

```bash
curl -X DELETE "https://api.datastack.io/users/usr_abc123" \
  -H "Authorization: Bearer <token>"
```

---

## Products

### GET /products

Lists all products in the catalog, with optional filtering by tag.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Query Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag` | `string` | No | Filter returned products to those containing this tag. |

#### Response

**Status:** `200 OK`

Returns a JSON array of product objects.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier. |
| `name` | `string` | Product display name. |
| `description` | `string` | Product description. |
| `price_cents` | `integer` | Product price in USD cents (e.g., `4999` = $49.99). |
| `sku` | `string` | Stock keeping unit identifier. |
| `inventory_count` | `integer` | Current available units in inventory. |
| `tags` | `array[string]` | List of tags associated with the product. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the product was created. |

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

#### Curl Example

```bash
curl -X GET "https://api.datastack.io/products?tag=featured" \
  -H "Authorization: Bearer <token>"
```

---

### POST /products

Creates a new product in the catalog.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | Product display name. |
| `description` | `string` | Yes | Product description. |
| `price_cents` | `integer` | Yes | Product price in USD cents (e.g., `4999` = $49.99). |
| `sku` | `string` | Yes | Stock keeping unit identifier. |
| `inventory_count` | `integer` | No | Initial available units in inventory. Defaults to `0`. |
| `tags` | `array[string]` | No | List of tags for categorization and filtering. Defaults to `[]`. |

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

#### Response

**Status:** `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier. |
| `name` | `string` | Product display name. |
| `description` | `string` | Product description. |
| `price_cents` | `integer` | Product price in USD cents. |
| `sku` | `string` | Stock keeping unit identifier. |
| `inventory_count` | `integer` | Current available units in inventory. |
| `tags` | `array[string]` | List of tags associated with the product. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the product was created. |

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

#### Curl Example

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

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `product_id` | `string` | Yes | Unique identifier of the product. |

#### Response

**Status:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique product identifier. |
| `name` | `string` | Product display name. |
| `description` | `string` | Product description. |
| `price_cents` | `integer` | Product price in USD cents. |
| `sku` | `string` | Stock keeping unit identifier. |
| `inventory_count` | `integer` | Current available units in inventory. |
| `tags` | `array[string]` | List of tags associated with the product. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the product was created. |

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

#### Curl Example

```bash
curl -X GET "https://api.datastack.io/products/prod_001" \
  -H "Authorization: Bearer <token>"
```

---

## Orders

### POST /orders

Places a new order, reserving inventory immediately, capturing payment asynchronously, and returning the order in `"pending"` status.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | `string` | Yes | ID of the user placing the order. |
| `items` | `array[object]` | Yes | Line items included in the order. |
| `items[].product_id` | `string` | Yes | ID of the product being ordered. |
| `items[].quantity` | `integer` | Yes | Number of units ordered. |
| `items[].unit_price_cents` | `integer` | Yes | Unit price in USD cents. |
| `shipping_address` | `string` | Yes | Destination shipping address. |
| `promo_code` | `string \| null` | No | Optional promotional code. Defaults to `null`. |
| `priority_shipping` | `boolean` | No | Whether to expedite shipping. Defaults to `false`. |
| `gift_message` | `string \| null` | No | Optional gift message included with the order. Defaults to `null`. |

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
  "priority_shipping": false,
  "gift_message": "Happy birthday!"
}
```

#### Response

**Status:** `201 Created`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier. |
| `user_id` | `string` | ID of the user who placed the order. |
| `items` | `array[object]` | Ordered line items (`product_id`: `string`, `quantity`: `integer`, `unit_price_cents`: `integer` in USD cents). |
| `shipping_address` | `string` | Destination shipping address. |
| `status` | `string` | Current order status (`"pending"` on creation). Valid values: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, `"cancelled"`. |
| `total_cents` | `integer` | Computed order total in USD cents (sum of `quantity * unit_price_cents`). |
| `promo_code` | `string \| null` | Applied promotional code, or `null` if none. |
| `tracking_number` | `string \| null` | Shipment tracking number (`null` on creation). |
| `created_at` | `string` | ISO 8601 UTC timestamp when the order was created. |
| `updated_at` | `string` | ISO 8601 UTC timestamp when the order was last updated. |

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

#### Curl Example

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
    "priority_shipping": false,
    "gift_message": "Happy birthday!"
  }'
```

---

### GET /orders/{order_id}

Fetches a single order by ID; users can only fetch their own orders.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique identifier of the order. |

#### Response

**Status:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier. |
| `user_id` | `string` | ID of the user who placed the order. |
| `items` | `array[object]` | Ordered line items (`product_id`: `string`, `quantity`: `integer`, `unit_price_cents`: `integer` in USD cents). |
| `shipping_address` | `string` | Destination shipping address. |
| `status` | `string` | Current order status. Valid values: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, `"cancelled"`. |
| `total_cents` | `integer` | Order total in USD cents. |
| `promo_code` | `string \| null` | Applied promotional code, or `null` if none. |
| `tracking_number` | `string \| null` | Shipment tracking number, or `null` if not yet assigned. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the order was created. |
| `updated_at` | `string` | ISO 8601 UTC timestamp when the order was last updated. |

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

#### Curl Example

```bash
curl -X GET "https://api.datastack.io/orders/ord_001" \
  -H "Authorization: Bearer <token>"
```

---

### PATCH /orders/{order_id}/status

Updates the status of an order; only admins can transition to `"confirmed"`, `"shipped"`, or `"delivered"`, while users may cancel their own `"pending"` orders.

#### Authentication

`Authorization: Bearer <token>`

#### Request

**Path Parameters**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `order_id` | `string` | Yes | Unique identifier of the order. |

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | `string` | Yes | Target order status. Valid values: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, `"cancelled"`. |
| `tracking_number` | `string \| null` | No | Shipment tracking number. Defaults to `null`. |

```json
{
  "status": "shipped",
  "tracking_number": "1Z999AA10123456784"
}
```

#### Response

**Status:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique order identifier. |
| `user_id` | `string` | ID of the user who placed the order. |
| `items` | `array[object]` | Ordered line items (`product_id`: `string`, `quantity`: `integer`, `unit_price_cents`: `integer` in USD cents). |
| `shipping_address` | `string` | Destination shipping address. |
| `status` | `string` | Updated order status. Valid values: `"pending"`, `"confirmed"`, `"shipped"`, `"delivered"`, `"cancelled"`. |
| `total_cents` | `integer` | Order total in USD cents. |
| `promo_code` | `string \| null` | Applied promotional code, or `null` if none. |
| `tracking_number` | `string \| null` | Shipment tracking number, or `null` if not set. |
| `created_at` | `string` | ISO 8601 UTC timestamp when the order was created. |
| `updated_at` | `string` | ISO 8601 UTC timestamp when the order was last updated. |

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

#### Curl Example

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

Returns the service health status.

#### Authentication

None required.

#### Request

No parameters or request body.

#### Response

**Status:** `200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | Service health indicator (`"ok"`). |

```json
{
  "status": "ok"
}
```

#### Curl Example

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
| `422` | Unprocessable entity — request validation failed |
| `500` | Internal server error |
