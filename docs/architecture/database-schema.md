Sabki Smart Basket – Database Design Documentation
1. Final Database Structure

We'll organise the database into six logical groups, with an additional table for external integrations.

Group	Tables
User Management	users, user_preferences
Product Catalogue	categories, products
Shopping Management	shopping_lists, basket_items
Purchase Management	orders, order_items
Collaboration	households, household_members, basket_activity
AI/ML and Analytics	user_product_interactions, recommendations, purchase_predictions, notifications
External Integrations	external_integrations

Total Tables: 16

2. Detailed Table Structure

The following schema defines the proposed database structure. These columns will serve as the starting point and will be refined during Prisma model implementation.

A. User Management
2.1 users

Stores registered user account information.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
name	VARCHAR(100)	NOT NULL
email	VARCHAR(255)	UNIQUE, NOT NULL
password_hash	TEXT	NOT NULL
created_at	TIMESTAMPTZ	NOT NULL
updated_at	TIMESTAMPTZ	NOT NULL
2.2 user_preferences

Stores individual user preferences and shopping settings.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY, UNIQUE
preferred_categories	JSONB	NULLABLE
monthly_budget	DECIMAL(10,2)	NULLABLE
notifications_enabled	BOOLEAN	DEFAULT TRUE

Relationship: One user can have at most one preference record (1:1 relationship).

B. Product Catalogue
2.3 categories

Stores product categories and supports hierarchical category structures.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
parent_category_id	UUID	SELF-REFERENCING FOREIGN KEY, NULLABLE
name	VARCHAR(100)	NOT NULL
2.4 products

Stores product catalogue information.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
category_id	UUID	FOREIGN KEY
name	VARCHAR(200)	NOT NULL
description	TEXT	NULLABLE
brand	VARCHAR(100)	NULLABLE
price	DECIMAL(10,2)	NOT NULL
image_url	TEXT	NULLABLE
availability_status	VARCHAR(30)	NOT NULL
created_at	TIMESTAMPTZ	NOT NULL
C. Shopping Management
2.5 shopping_lists

Stores personal and household shopping lists.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY – OWNER
household_id	UUID	FOREIGN KEY, NULLABLE
list_name	VARCHAR(150)	NOT NULL
list_type	VARCHAR(30)	NOT NULL
created_at	TIMESTAMPTZ	NOT NULL
updated_at	TIMESTAMPTZ	NOT NULL

Important Design Decision:

The household_id allows a shopping list to be associated with a household.

A personal shopping list has household_id = NULL.
A shared shopping list is associated with a household through household_id.
The user_id identifies the list owner.
2.6 basket_items

Stores individual products added to shopping lists.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
shopping_list_id	UUID	FOREIGN KEY
product_id	UUID	FOREIGN KEY
quantity	INTEGER	NOT NULL, CHECK (quantity > 0)
estimated_price	DECIMAL(10,2)	NOT NULL
is_purchased	BOOLEAN	DEFAULT FALSE
added_at	TIMESTAMPTZ	NOT NULL

Important Constraints:

UNIQUE (shopping_list_id, product_id)
CHECK (quantity > 0)
CHECK (estimated_price >= 0)

The unique constraint ensures that the same product is represented by only one basket item per shopping list. Its quantity can be updated instead of creating duplicate records.

D. Purchase Management
2.7 orders

Stores user purchase and order information.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY
external_order_id	VARCHAR(150)	NULLABLE
total_amount	DECIMAL(10,2)	NOT NULL
order_status	VARCHAR(30)	NOT NULL
order_date	TIMESTAMPTZ	NOT NULL
source	VARCHAR(50)	NOT NULL
2.8 order_items

Stores individual products belonging to an order.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
order_id	UUID	FOREIGN KEY
product_id	UUID	FOREIGN KEY
quantity	INTEGER	NOT NULL, CHECK (quantity > 0)
unit_price	DECIMAL(10,2)	NOT NULL

Important Design Decision:

The unit_price field preserves the actual purchase-time price. Changes to the current product price must not affect historical order records.

E. Collaboration
2.9 households

Stores household information for shared shopping functionality.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
household_name	VARCHAR(150)	NOT NULL
created_by	UUID	FOREIGN KEY REFERENCES users(id)
created_at	TIMESTAMPTZ	NOT NULL
2.10 household_members

Stores users associated with individual households.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
household_id	UUID	FOREIGN KEY
user_id	UUID	FOREIGN KEY
role	VARCHAR(30)	NOT NULL
joined_at	TIMESTAMPTZ	NOT NULL

Important Constraint:

UNIQUE (household_id, user_id)
Prevents duplicate membership within the same household.
2.11 basket_activity

Tracks user activity within shopping lists.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
shopping_list_id	UUID	FOREIGN KEY
user_id	UUID	FOREIGN KEY
product_id	UUID	FOREIGN KEY, NULLABLE
action	VARCHAR(50)	NOT NULL
created_at	TIMESTAMPTZ	NOT NULL

This table supports collaboration by recording actions such as adding, updating, removing and purchasing products.

F. AI/ML and Notifications
2.12 user_product_interactions

Stores user interactions with products for recommendation and machine learning purposes.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY
product_id	UUID	FOREIGN KEY
interaction_type	VARCHAR(50)	NOT NULL
interaction_timestamp	TIMESTAMPTZ	NOT NULL
2.13 recommendations

Stores AI-generated product recommendations.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY
product_id	UUID	FOREIGN KEY
recommendation_score	DECIMAL(8,5)	NULLABLE
recommendation_reason	TEXT	NULLABLE
model_version	VARCHAR(50)	NULLABLE
generated_at	TIMESTAMPTZ	NOT NULL
2.14 purchase_predictions

Stores AI-generated predictions about future product purchases.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY
product_id	UUID	FOREIGN KEY
predicted_days	INTEGER	NULLABLE
predicted_date	TIMESTAMPTZ	NULLABLE
model_version	VARCHAR(50)	NULLABLE
generated_at	TIMESTAMPTZ	NOT NULL
2.15 notifications

Stores notifications generated for users.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
user_id	UUID	FOREIGN KEY
notification_type	VARCHAR(50)	NULLABLE
message	TEXT	NULLABLE
is_read	BOOLEAN	DEFAULT FALSE
created_at	TIMESTAMPTZ	NOT NULL
G. External Integrations
2.16 external_integrations

Maps external platform identifiers to internal database records.

Column	Data Type	Constraints
id	UUID	PRIMARY KEY
provider	VARCHAR(100)	NOT NULL
external_entity_id	VARCHAR(150)	NOT NULL
internal_entity_id	UUID	NOT NULL
entity_type	VARCHAR(50)	NOT NULL
last_synced_at	TIMESTAMPTZ	NULLABLE

This table will help map external Sabki Shop product or order identifiers to their corresponding internal records.

Important Constraint:

A composite uniqueness constraint will be applied:

UNIQUE (provider, entity_type, external_entity_id)

This ensures that external identifiers are unique within their respective providers and entity types.

3. Database Normalisation

Normalisation is the process of organising database tables to reduce duplicate data and prevent data inconsistencies.

We'll use three normalisation levels.

3.1 First Normal Form (1NF)

A table satisfies First Normal Form when:

Rule	Description
Atomic Values	Each column contains a single, atomic value
No Repeating Groups	There are no repeating groups or multiple values in one column
Unique Records	Each row can be uniquely identified

Incorrect Example:

user_id	name	products
1	Aman	Milk, Bread, Rice

The products column contains multiple values, violating 1NF.

Correct Example:

user_id	name	product
1	Aman	Milk
1	Aman	Bread
1	Aman	Rice

Application in Our Project:

Individual basket items will be stored as separate records in the basket_items table.

3.2 Second Normal Form (2NF)

A table satisfies Second Normal Form when:

Rule	Description
1NF Compliance	The table must already satisfy 1NF
No Partial Dependency	There must be no partial dependency of non-key attributes on a composite candidate key

Example:

Suppose an order-item table uses (order_id, product_id) as its composite candidate key.

Attribute	Dependency
order_id	Identifies the order
product_id	Identifies the product
product_name	Depends only on product_id
quantity	Depends on the order and product combination

If product_name depends only on product_id, it should be stored in the products table rather than repeatedly in the order-item table.

Application in Our Project:

Product information is stored separately in products, while order-specific information is maintained in order_items.

3.3 Third Normal Form (3NF)

A table satisfies Third Normal Form when:

Rule	Description
2NF Compliance	The table must already satisfy 2NF
No Transitive Dependency	There must be no transitive dependency of non-key attributes on a candidate key

Example:

Storing category_name repeatedly in every product record is unnecessary when category_id can reference a separate categories table.

Correct Structure:

Table	Attributes
categories	id, name, parent_category_id
products	id, category_id, name, price

This keeps category information in one place and reduces unnecessary duplication.

Application in Our Project:

Category information is maintained separately in the categories table and referenced through category_id.

4. Database Constraints and Indexes

We'll apply the following important database rules to maintain data integrity and improve query performance.

4.1 Database Constraints
Rule	Application
PRIMARY KEY	Every table has a unique identifier
FOREIGN KEY	Maintains relationships between tables
UNIQUE	Prevents duplicate emails, preferences and household memberships
NOT NULL	Ensures required information is present
CHECK	Ensures quantity is greater than zero and prices are non-negative
DEFAULT	Provides predefined values for selected columns
4.2 Important Database Indexes

The following indexes will support frequently executed queries.

Table	Column(s)	Purpose
users	email	Faster user login and lookup
products	category_id	Product filtering by category
products	name	Product name searches
shopping_lists	user_id	Retrieve lists belonging to a user
basket_items	shopping_list_id	Retrieve items in a shopping list
orders	user_id	Retrieve user purchase history
user_product_interactions	user_id, product_id	Analyse user-product interactions

Additional indexes will be introduced based on actual application query patterns and performance testing.

5. Conclusion

The proposed database schema provides a structured foundation for Sabki Smart Basket.

The use of relational tables, primary keys, foreign keys, constraints and normalisation helps maintain data integrity, reduce unnecessary duplication and support efficient data retrieval.

The database will be implemented using PostgreSQL with Prisma ORM.

6. Important Design Decisions

The following design decisions must be considered during database implementation.

No.	Design Decision	Implementation
1	Shared Shopping Lists	A shared list needs a household_id relationship, not just a list owner.
2	User Preferences	A user's preferences should be unique per user using a UNIQUE constraint on user_id.
3	Historical Purchase Prices	An order item should retain its purchase-time unit_price, even if the product price changes later.
4	Historical Record Preservation	Deleting a user or product must not accidentally erase historical purchase records. Suitable deletion policies will be defined during implementation.
5	External Identifiers	External product identifiers should be managed through the integration mapping table rather than assumed to be globally unique.

Final Technology Stack

Component	Technology
Database	PostgreSQL
ORM	Prisma ORM
Primary Key Strategy	UUID
Flexible Data Storage	JSONB
Monetary Data	DECIMAL
Timestamp Management	TIMESTAMPTZ
Database Normalisation	1NF, 2NF and 3NF
Total Tables	16