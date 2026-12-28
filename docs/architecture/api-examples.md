
# API Request and Response Examples

## 1. Introduction

This document defines sample API requests and responses for the Sabki Smart Basket application.

It establishes a consistent communication format between the frontend, backend, database, and Machine Learning service.

Base URL:

http://localhost:5000/api/v1

Content-Type: application/json

## 2. User Registration

**Endpoint:** POST /auth/register

Request:

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "password": "SecurePassword123"
}
```

Response:

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "userId": "USR001",
    "name": "Rahul Sharma",
    "email": "rahul@example.com"
  }
}
```

## 3. User Login

**Endpoint:** POST /auth/login

Request:

```json
{
  "email": "rahul@example.com",
  "password": "SecurePassword123"
}
```

Response:

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "accessToken": "<jwt_access_token>",
    "user": {
      "userId": "USR001",
      "name": "Rahul Sharma",
      "email": "rahul@example.com"
    }
  }
}
```

## 4. Retrieve Products

**Endpoint:** GET /products

Query Parameters:

- categoryId (optional)
- search (optional)
- page (optional)
- limit (optional)

Example:

GET /products?categoryId=CAT001&page=1&limit=10

Response:

```json
{
  "success": true,
  "message": "Products retrieved successfully",
  "data": {
    "products": [
      {
        "productId": "PROD001",
        "name": "Organic Rice",
        "price": 120,
        "category": "Groceries",
        "availability": true
      },
      {
        "productId": "PROD002",
        "name": "Wheat Flour",
        "price": 65,
        "category": "Groceries",
        "availability": true
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 2
    }
  }
}
```

## 5. Create Smart Basket

**Endpoint:** POST /baskets

Request:

```json
{
  "name": "Monthly Grocery Basket"
}
```

Response:

```json
{
  "success": true,
  "message": "Basket created successfully",
  "data": {
    "basketId": "BASK001",
    "name": "Monthly Grocery Basket",
    "status": "active"
  }
}
```

## 6. Add Product to Basket

**Endpoint:** POST /baskets/:id/items

Request:

```json
{
  "productId": "PROD001",
  "quantity": 2
}
```

Response:

```json
{
  "success": true,
  "message": "Product added to basket successfully",
  "data": {
    "basketId": "BASK001",
    "item": {
      "productId": "PROD001",
      "quantity": 2,
      "unitPrice": 120,
      "subtotal": 240
    }
  }
}
```

## 7. Retrieve Smart Recommendations

**Endpoint:** GET /recommendations

Response:

```json
{
  "success": true,
  "message": "Recommendations generated successfully",
  "data": {
    "recommendations": [
      {
        "productId": "PROD003",
        "name": "Cooking Oil",
        "reason": "Frequently purchased with existing basket items"
      },
      {
        "productId": "PROD004",
        "name": "Sugar",
        "reason": "Based on previous purchase patterns"
      }
    ]
  }
}
```

## 8. Purchase Prediction

**Endpoint:** GET /predictions/reorder

Response:

```json
{
  "success": true,
  "message": "Purchase predictions retrieved successfully",
  "data": {
    "predictions": [
      {
        "productId": "PROD001",
        "productName": "Organic Rice",
        "predictedReorderDate": "2027-01-05",
        "confidence": 0.87
      }
    ]
  }
}
```

Note: Prediction dates and confidence values are illustrative. Actual predictions will depend on the trained ML model and available purchase history.

## 9. Collaborative Basket Invitation

**Endpoint:** POST /baskets/:id/invitations

Request:

```json
{
  "email": "friend@example.com",
  "role": "editor"
}
```

Response:

```json
{
  "success": true,
  "message": "Basket invitation created successfully",
  "data": {
    "basketId": "BASK001",
    "invitationStatus": "pending"
  }
}
```

## 10. Standard Error Response

Example: Invalid product ID.

```json
{
  "success": false,
  "message": "Product not found",
  "error": {
    "code": "PRODUCT_NOT_FOUND"
  }
}
```

## 11. Validation Error Response

Example: Invalid quantity.

```json
{
  "success": false,
  "message": "Validation failed",
  "error": {
    "code": "VALIDATION_ERROR",
    "details": [
      {
        "field": "quantity",
        "message": "Quantity must be greater than zero"
      }
    ]
  }
}
```

## 12. API Design Considerations

- All request and response bodies will use JSON.
- Authentication tokens will be required for protected endpoints.
- Passwords will never be returned in API responses.
- Input validation will be performed on the backend.
- Appropriate HTTP status codes will be returned.
- Error responses will follow a consistent structure.
- Product prices will be obtained from trusted product data rather than client-submitted values.
- ML predictions will include confidence information where supported.
- Sample IDs and user data in this document are illustrative.

## 13. Document Status

Status: Proposed API Examples

Project: Sabki Smart Basket
