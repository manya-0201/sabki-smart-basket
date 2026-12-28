# Functional Requirements
## Sabki Smart Basket: AI-Powered Smart Shopping and Purchase Management System

### 1. Introduction

Functional requirements describe the features and operations that the Sabki Smart Basket system must provide to its users. They define how users interact with the application and how the system processes their requests.

The system will support customer authentication, product browsing, smart basket management, AI-based recommendations, purchase prediction, collaborative shopping, expenditure analytics and notifications.

### 2. User Roles

The system will support the following user roles:

- **Customer:** Can manage personal shopping lists, browse products, receive recommendations, view purchase predictions and analyse shopping expenditure.
- **Household Member:** A registered customer who can access and manage shared shopping lists according to assigned permissions.
- **Administrator:** Can manage application-level users, product information, categories and system data.

### 3. Functional Requirements

| ID | Functional Requirement | Description | Priority |
|---|---|---|---|
| FR-01 | User Registration | The system shall allow new users to create an account by providing details such as name, email address and password. | Must Have |
| FR-02 | User Login and Authentication | The system shall allow registered users to log in securely using their credentials. | Must Have |
| FR-03 | User Profile Management | The system shall allow users to view and update their profile information and shopping preferences. | Must Have |
| FR-04 | Product Catalogue | The system shall display available products with details such as product name, category, brand, price, description and availability status. | Must Have |
| FR-05 | Product Search and Filtering | The system shall allow users to search for products and filter them by category, brand, price and availability. | Must Have |
| FR-06 | Shopping List Creation | The system shall allow users to create and manage multiple shopping lists for different shopping requirements. | Must Have |
| FR-07 | Basket Item Management | The system shall allow users to add products to a shopping list, update quantities and remove products. | Must Have |
| FR-08 | Basket Expenditure Estimation | The system shall calculate and display the estimated total expenditure of products in a shopping list based on their prices and quantities. | Must Have |
| FR-09 | Saved Shopping Lists | The system shall allow users to save, rename, access and reuse previously created shopping lists. | Must Have |
| FR-10 | Product Recommendations | The system shall generate personalised product recommendations using product information and available user interaction or purchase history. | Must Have |
| FR-11 | Purchase Prediction | The system shall analyse available purchase history to estimate when a user may need to purchase a product again. | Must Have |
| FR-12 | Collaborative Shopping Lists | The system shall allow users to create shared shopping lists and invite other registered users to collaborate. | Must Have |
| FR-13 | Real-Time List Synchronisation | The system shall synchronise changes made to shared shopping lists so that authorised members can view updates without manually refreshing the application. | Advanced |
| FR-14 | Shopping Analytics | The system shall provide a dashboard showing shopping expenditure, frequently purchased products, category-wise spending and purchase trends. | Must Have |
| FR-15 | Reorder Reminders | The system shall generate reminders based on estimated product replenishment dates and available purchase history. | Advanced |
| FR-16 | Product Availability Tracking | The system shall display product availability information and identify unavailable products in saved shopping lists. | Advanced |
| FR-17 | Notifications | The system shall notify users about relevant events such as shared-list updates, reorder reminders and product availability changes. | Advanced |
| FR-18 | Alternative Product Suggestions | The system shall suggest alternative products when a selected product is unavailable, where suitable alternatives can be identified. | Advanced |
| FR-19 | Recommendation Explanation | The system shall provide a brief explanation for recommendations, such as similar product preferences or previous purchase patterns, wherever supporting data