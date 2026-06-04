# Online Store API Endpoint Design

## Base URL
```
https://api.onlinestore.com/api/v1
```

---

## Core Resources
- **Products** (Plural noun - items available for sale)
- **Orders** (Plural noun - customer purchases)
- **Users** (Plural noun - customer accounts)
- **Reviews** (Plural noun - product feedback)

---

## Endpoint Specifications

### 1. Retrieve Single Resource (GET with Path Parameters)
**Endpoint:** `GET /api/v1/products/:id`

**Description:** Fetch details of a specific product using its unique identifier.

**Example:** `GET /api/v1/products/101`

**Response (200 OK):**
```json
{
  "id": 101,
  "name": "Laptop Pro",
  "description": "High-performance laptop",
  "price": 1299.99,
  "category": "Electronics",
  "inventory": 25
}
```

**Error Response (404 Not Found):**
```json
{
  "error": "Product not found",
  "code": "PRODUCT_NOT_FOUND"
}
```

---

### 2. Retrieve Collection with Filtering, Sorting & Pagination (GET with Query Parameters)
**Endpoint:** `GET /api/v1/products`

**Description:** Allow clients to refine the result set without creating new endpoints.

**Query Parameters:**
- `category` (string) - Filter by category
- `sort` (string) - Sort by field (e.g., `price_asc`, `price_desc`)
- `limit` (integer, default=10) - Items per page
- `page` (integer, default=1) - Page number
- `minPrice` (number) - Minimum price filter
- `maxPrice` (number) - Maximum price filter

**Example:** `GET /api/v1/products?category=electronics&sort=price_asc&limit=10&page=1`

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 101,
      "name": "Laptop Pro",
      "price": 1299.99,
      "category": "Electronics"
    },
    {
      "id": 102,
      "name": "Wireless Mouse",
      "price": 49.99,
      "category": "Accessories"
    }
  ],
  "pagination": {
    "total": 45,
    "page": 1,
    "limit": 10,
    "pages": 5
  }
}
```

---

### 3. Create Resource (POST) - 12 Points
**Endpoint:** `POST /api/v1/orders`

**Description:** Design an endpoint for a client to submit a JSON payload to create a new order.

**Request Body:**
```json
{
  "userId": 5,
  "items": [
    {
      "productId": 101,
      "quantity": 1,
      "price": 1299.99
    },
    {
      "productId": 102,
      "quantity": 2,
      "price": 49.99
    }
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001"
  },
  "paymentMethod": "credit_card"
}
```

**Response (201 Created):**
```json
{
  "id": 5001,
  "userId": 5,
  "orderDate": "2026-06-04T14:30:00Z",
  "status": "pending",
  "items": [
    {
      "productId": 101,
      "quantity": 1,
      "price": 1299.99
    },
    {
      "productId": 102,
      "quantity": 2,
      "price": 49.99
    }
  ],
  "totalAmount": 1399.97,
  "shippingAddress": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001"
  }
}
```

**Response Headers:**
```
Location: /api/v1/orders/5001
```

**Error Response (400 Bad Request):**
```json
{
  "error": "Bad Syntax / Validation Error",
  "message": "Missing required field: userId",
  "code": "INVALID_INPUT"
}
```

---

### 4. Remove Resource (DELETE) - 10 Points
**Endpoint:** `DELETE /api/v1/orders/:id`

**Description:** An endpoint to remove a specific resource from the server.

**Example:** `DELETE /api/v1/orders/5001`

**Path Parameter:**
- `id` (required, integer) - The order ID to delete

**Response (204 No Content):**
```
[Empty body - successful deletion]
```

**Error Response (404 Not Found):**
```json
{
  "error": "Resource Not Found",
  "message": "Order with ID 5001 does not exist",
  "code": "ORDER_NOT_FOUND"
}
```

---

### 5. Fetch User Orders (GET Nested Resource) - 12 Points
**Endpoint:** `GET /api/v1/users/:userId/orders`

**Description:** An endpoint to fetch all orders belonging to a specific user.

**Example:** `GET /api/v1/users/5/orders`

**Query Parameters:**
- `status` (string) - Filter by order status (pending, shipped, delivered)
- `sort` (string) - Sort direction (date_desc, date_asc)
- `limit` (integer, default=10)
- `page` (integer, default=1)

**Examples:**
```
GET /api/v1/users/5/orders
GET /api/v1/users/5/orders?status=delivered&sort=date_desc
GET /api/v1/users/5/orders?limit=5&page=2
```

**Response (200 OK):**
```json
{
  "userId": 5,
  "data": [
    {
      "id": 5001,
      "orderDate": "2026-06-04T14:30:00Z",
      "status": "delivered",
      "totalAmount": 1399.97,
      "itemCount": 2
    },
    {
      "id": 5000,
      "orderDate": "2026-05-28T09:15:00Z",
      "status": "shipped",
      "totalAmount": 299.99,
      "itemCount": 1
    }
  ],
  "pagination": {
    "total": 12,
    "page": 1,
    "limit": 10
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "error": "Resource Not Found",
  "message": "User with ID 5 not found",
  "code": "USER_NOT_FOUND"
}
```

---

### 6. Retrieve Product Reviews (GET Nested Resource) - 12 Points
**Endpoint:** `GET /api/v1/products/:productId/reviews`

**Description:** An endpoint to retrieve reviews contextually linked to a product.

**Example:** `GET /api/v1/products/101/reviews`

**Query Parameters:**
- `rating` (integer) - Filter by specific rating (1-5)
- `sort` (string) - Sort direction (helpful_desc, date_desc, rating_high)
- `limit` (integer, default=10)
- `page` (integer, default=1)

**Examples:**
```
GET /api/v1/products/101/reviews
GET /api/v1/products/101/reviews?rating=5
GET /api/v1/products/101/reviews?sort=helpful_desc&limit=5
```

**Response (200 OK):**
```json
{
  "productId": 101,
  "productName": "Laptop Pro",
  "totalReviews": 234,
  "averageRating": 4.7,
  "data": [
    {
      "id": 1001,
      "userId": 10,
      "userName": "John Doe",
      "rating": 5,
      "comment": "Excellent laptop! Fast performance.",
      "helpful": 324,
      "createdAt": "2026-05-20T10:30:00Z"
    },
    {
      "id": 1002,
      "userId": 11,
      "userName": "Jane Smith",
      "rating": 4,
      "comment": "Good laptop but battery life could be better.",
      "helpful": 156,
      "createdAt": "2026-05-18T14:15:00Z"
    }
  ],
  "pagination": {
    "total": 234,
    "page": 1,
    "limit": 10
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "error": "Resource Not Found",
  "message": "Product with ID 101 not found",
  "code": "PRODUCT_NOT_FOUND"
}
```

---

## HTTP Status Codes Reference

| Status Code | Name | Scenario |
|-------------|------|----------|
| **200** | OK | Successful Request → Data returned (GET, PUT) |
| **201** | Created | Resource Created → New resource successfully created (POST) |
| **204** | No Content | Successful deletion with no response body (DELETE) |
| **400** | Bad Request | Bad Syntax / Validation Error → Invalid input or malformed request |
| **404** | Not Found | Resource Not Found → Requested resource does not exist |
| **500** | Internal Server Error | Server-Side Failure → Unexpected server error |

---

## Endpoint Summary Table

| Method | Endpoint | Description | Status Code |
|--------|----------|-------------|-------------|
| GET | `/api/v1/products/:id` | Retrieve single product | 200, 404 |
| GET | `/api/v1/products` | List products (with filters/sorting/pagination) | 200 |
| POST | `/api/v1/orders` | Create new order | 201, 400 |
| DELETE | `/api/v1/orders/:id` | Remove order | 204, 404 |
| GET | `/api/v1/users/:userId/orders` | Fetch user's orders | 200, 404 |
| GET | `/api/v1/products/:productId/reviews` | Retrieve product reviews | 200, 404 |

---

**Version:** 1.0  
**Last Updated:** June 4, 2026  
**Status:** Complete
