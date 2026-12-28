# Entity Relationship Diagram (ERD)
## Sabki Smart Basket

### 1. Introduction

The Entity Relationship Diagram represents the logical database structure of Sabki Smart Basket. It identifies the main entities, their attributes and the relationships between them.

The system will use PostgreSQL as its relational database and Prisma ORM for database access.

### 2. Main Entities

The initial database design consists of the following entities:

1. Users
2. User Preferences
3. Categories
4. Products
5. Shopping Lists
6. Basket Items
7. Orders
8. Order Items
9. Households
10. Household Members
11. Basket Activity
12. User Product Interactions
13. Recommendations
14. Purchase Predictions
15. Notifications

### 3. Entity Relationships

- A user can have multiple shopping lists.
- A shopping list can contain multiple basket items.
- Each basket item references a product.
- A user can place multiple orders.
- An order can contain multiple order items.
- Each order item references a product.
- A category can contain multiple products.
- A household can have multiple members.
- A user can belong to multiple households through the Household Members entity.
- Users can receive multiple recommendations, predictions and notifications.
- User product interactions connect users with products.
- Basket activity records actions performed on shopping lists.

### 4. Database Design Principles

- Each entity will have a primary key.
- Foreign keys will maintain referential integrity.
- Unique constraints will prevent duplicate user email addresses.
- UUIDs will be used as primary identifiers.
- DECIMAL will be used for monetary values.
- Timestamps will be stored consistently in UTC.
- Appropriate indexes will be created for frequently searched and related fields.

### 5. ER Diagram

The detailed ER diagram is maintained in Mermaid format in this document.

![alt text](image-2.png)

### 6. Conclusion

The proposed database structure provides a foundation for managing users, products, shopping lists, purchases, recommendations, predictions and collaborative shopping activities. The design will be refined during database schema implementation to ensure data consistency, integrity and efficient retrieval.