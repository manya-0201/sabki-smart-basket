
# API Architecture and Endpoint Planning

## 1. Introduction

The API layer acts as the communication bridge between the frontend, backend, database, and Machine Learning service.

Sabki Smart Basket will use RESTful APIs to support user authentication, product discovery, smart basket management, personalized recommendations, purchase predictions, and analytics.

## 2. API Design Principles

- RESTful architecture.
- JSON-based request and response format.
- Versioned API endpoints.
- JWT-based authentication.
- Role-based authorization.
- Input validation and error handling.
- Secure communication between services.
- Separation of frontend, backend, and ML responsibilities.

## 3. Base URL

Development Base URL:

`http://localhost:5000/api/v1`

All API endpoints will use the `/api/v1` prefix.

## 4. Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /auth/register | Register a new user |
| POST | /auth/login | Authenticate user |
| POST | /auth/logout | Logout user |
| GET | /auth/profile | Retrieve user profile |
| PUT | /auth/profile | Update user profile |

Authentication will use JWT tokens to protect authorized endpoints.

## 5. Product APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /products | Retrieve all products |
| GET | /products/:id | Retrieve product details |
| GET | /products/search | Search products |
| GET | /categories | Retrieve product categories |
| GET | /products/category/:id | Retrieve products by category |

Product APIs will support searching, filtering, and pagination.

## 6. Smart Basket APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /baskets | Create a basket |
| GET | /baskets | Retrieve user's baskets |
| GET | /baskets/:id | Retrieve basket details |
| PUT | /baskets/:id | Update basket |
| DELETE | /baskets/:id | Delete basket |
| POST | /baskets/:id/items | Add product to basket |
| PUT | /baskets/:id/items/:itemId | Update item quantity |
| DELETE | /baskets/:id/items/:itemId | Remove basket item |

The basket module will manage products, quantities, and basket-related operations.

## 7. Recommendation APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /recommendations | Retrieve personalized recommendations |
| GET | /recommendations/frequently-bought | Retrieve frequently bought products |
| GET | /recommendations/similar/:productId | Retrieve similar products |

The recommendation engine will analyze available product and user interaction data to generate relevant suggestions.

## 8. Purchase Prediction APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /predictions/reorder | Retrieve predicted reorder items |
| GET | /predictions/reorder/:productId | Retrieve prediction for a specific product |

The ML service will analyze historical purchase patterns and estimate when a user may need to purchase a product again.

## 9. Collaborative Basket APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /baskets/:id/invitations | Invite a collaborator |
| GET | /baskets/:id/members | Retrieve basket members |
| DELETE | /baskets/:id/members/:userId | Remove a collaborator |

Real-time basket synchronization will be handled through Socket.IO rather than ordinary REST requests alone.

## 10. Analytics APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /analytics/overview | Retrieve analytics overview |
| GET | /analytics/purchases | Retrieve purchase statistics |
| GET | /analytics/products | Retrieve product performance |

Analytics access will be restricted according to user roles and permissions.

## 11. Product Availability and Notification APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /products/:id/availability | Check product availability |
| GET | /notifications | Retrieve user notifications |
| PUT | /notifications/:id/read | Mark notification as read |

Availability information will depend on the product data accessible to the application.

## 12. ML Service Communication

The backend will communicate with a separate ML service.

Proposed internal ML endpoints:

| Method | Endpoint | Description |
|---|---|---|
| POST | /ml/recommendations | Generate product recommendations |
| POST | /ml/purchase-prediction | Generate purchase predictions |

The frontend will communicate with the backend, while the backend will handle communication with the ML service.

## 13. Standard API Response Format

Successful response:

```json
{
  "success": true,
  "message": "Request completed successfully",
  "data": {}
}
```

Error response:

```json
{
  "success": false,
  "message": "Invalid request",
  "error": {
    "code": "VALIDATION_ERROR"
  }
}
```

## 14. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

## 15. Security Considerations

- Passwords must be securely hashed.
- JWT tokens must be validated.
- Protected endpoints must require authentication.
- Role-based authorization must be enforced.
- User input must be validated.
- Sensitive information must not be exposed in API responses.
- Rate limiting should be implemented for sensitive endpoints.
- ML service endpoints should not be directly exposed to public clients.

## 16. Integration Strategy

The application will initially operate as an independent prototype using sample or synthetic data.

A dedicated integration adapter will be designed for possible future integration with Sabki Shop.

No existing Sabki Shop APIs, database structures, or backend capabilities will be assumed without authorization and technical verification.

## 17. Future Enhancements

- API documentation using Swagger/OpenAPI.
- API request logging and monitoring.
- Improved caching strategies.
- Automated API testing.
- Integration with authorized external commerce services.

---

**Document Status:** Proposed API Design

**Project:** Sabki Smart Basket
