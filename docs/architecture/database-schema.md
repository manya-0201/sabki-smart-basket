# 1. Final database structure
We'll organise the database into six logical groups.
Group	Tables
User management	users, user_preferences
Product catalogue	categories, products
Shopping management	shopping_lists, basket_items
Purchase management	orders, order_items
Collaboration	households, household_members, basket_activity
AI/ML and analytics	user_product_interactions, recommendations, purchase_predictions, notifications
We will also add external_integrations for future Sabki Shop data mapping.
# 2. Detailed table structure
Here is the proposed schema. These are the columns we'll use as our starting point; we'll refine them when implementing Prisma models.
## A. User management
### 1. users
| Column  |	Data type  |	Constraint |
|---|---|---|
| id  |	UUID  |	Primary Key |
| name  |	VARCHAR(100)  |	NOT NULL |
| email  |	VARCHAR(255)  |	UNIQUE, NOT NULL |
| password_hash  |	TEXT  |	NOT NULL |
| created_at  |	TIMESTAMPTZ  |	NOT NULL |
| updated_at  |	TIMESTAMPTZ  |	NOT NULL |
### 2. user_preferences
| Column  |	Data type  |	Constraint |
|---|---|---|
| id  |	UUID  |	Primary Key |
| user_id  | UUID  |	Foreign Key, UNIQUE | 
| preferred_categories  |	JSONB  |	Optional |
| monthly_budget  |	DECIMAL(10,2)  |	Optional |
| notifications_enabled |	BOOLEAN	Default | TRUE |

One user has at most one preference record.
## B. Product catalogue
### 3. categories
| Column  |	Data type  |	Constraint  |
|---|---|---|
| id  |	UUID  |	Primary Key  |
| parent_category_id  |	UUID  |	Self-referencing Foreign Key, nullable |
| name  |	VARCHAR(100)  |	NOT NULL  |
### 4. products
| Column  |	Data type  |	Constraint  |
|---|---|---|
| id  |	UUID  |	Primary Key  |
| category_id  |	UUID  |	Foreign Key  |
| name  |	VARCHAR(200)  |	NOT NULL  |
| description  |	TEXT  |	Optional  |
| brand  |	VARCHAR(100)  |	Optional  |
| price  |	DECIMAL(10,2)  |	NOT NULL  |
| image_url  |	TEXT  |	Optional  |
| availability_status  |	VARCHAR(30)  |	NOT NULL  |
| created_at  |	TIMESTAMPTZ  |	NOT NULL  |

## C. Shopping management
### 5. shopping_lists
| Column  |	Data type  |	Constraint |
|---|---|---|
| id  |	UUID  |	Primary Key |
| user_id  |	UUID  |	Foreign Key – owner |
| household_id  |	UUID  |	Foreign Key, nullable |
| list_name  |	VARCHAR(150)  |	NOT NULL |
| list_type  |	VARCHAR(30)  |	NOT NULL |
| created_at  |	TIMESTAMPTZ  |	NOT NULL |
| updated_at  |	TIMESTAMPTZ  |	NOT NULL |

The household_id allows a shopping list to be associated with a household. A null value means it is a personal list.

### 6. basket_items
| Column	| Data type |	Constraint | 
|---|---|---|
| id  |	UUID |	Primary Key |
| shopping_list_id |	UUID |	Foreign Key |
| product_id |	UUID |	Foreign Key |
| quantity |	INTEGER  |	NOT NULL, greater than 0 |
| estimated_price |	DECIMAL(10,2) |	NOT NULL |
| is_purchased |	BOOLEAN  |	Default FALSE |
| added_at |	TIMESTAMPTZ  |	NOT NULL |

We'll add a unique constraint on (shopping_list_id, product_id) so the same product is represented by one basket item per list. Its quantity can be updated.
## D. Purchase management
### 7. orders
| Column  |	Data type |	Constraint |
|---|---|---|
| id  |	UUID  |	Primary Key |
| user_id  |	UUID  |	Foreign Key |
| external_order_id	| VARCHAR(150) |	Nullable |
| total_amount | DECIMAL(10,2) |	NOT NULL |
| order_status |	VARCHAR(30)	| NOT NULL |
| order_date | TIMESTAMPTZ |	NOT NULL |
| source |	VARCHAR(50) |	NOT NULL |
### 8. order_items
| Column |	Data type |	Constraint |
|---|---|---|
| id |	UUID |	Primary Key |
| order_id |	UUID |	Foreign Key |
| product_id	UUID |	Foreign Key |
| quantity |	INTEGER |	NOT NULL, greater than 0 |
| unit_price |	DECIMAL(10,2) |	NOT NULL |
## E. Collaboration
### 9. households
- id – UUID, Primary Key
- household_name – VARCHAR(150), NOT NULL
- created_by – UUID, Foreign Key referencing users
- created_at – TIMESTAMPTZ
### 10. household_members
- id – UUID, Primary Key
- household_id – UUID, Foreign Key
- user_id – UUID, Foreign Key
- role – VARCHAR(30), NOT NULL
- joined_at – TIMESTAMPTZ
Add a unique constraint on (household_id, user_id) to prevent duplicate membership.

### 11. basket_activity
- id – UUID, Primary Key
- shopping_list_id – UUID, Foreign Key
- user_id – UUID, Foreign Key
- product_id – UUID, nullable Foreign Key
- action – VARCHAR(50), NOT NULL
- created_at – TIMESTAMPTZ
## F. AI/ML and notifications
### 12. user_product_interactions
- id – UUID, Primary Key
- user_id – UUID, Foreign Key
- product_id – UUID, Foreign Key
- interaction_type – VARCHAR(50), NOT NULL
- interaction_timestamp – TIMESTAMPTZ
### 13. recommendations
- id – UUID, Primary Key
- user_id – UUID, Foreign Key
- product_id – UUID, Foreign Key
- recommendation_score – DECIMAL(8,5)
- recommendation_reason – TEXT
- model_version – VARCHAR(50)
- generated_at – TIMESTAMPTZ
### 14. purchase_predictions
- id – UUID, Primary Key
- user_id – UUID, Foreign Key
- product_id – UUID, Foreign Key
- predicted_days – INTEGER
- predicted_date – TIMESTAMPTZ
- model_version – VARCHAR(50)
- generated_at – TIMESTAMPTZ
### 15. notifications
- id – UUID, Primary Key
- user_id – UUID, Foreign Key
- notification_type – VARCHAR(50)
- message – TEXT
- is_read – BOOLEAN, default FALSE
- created_at – TIMESTAMPTZ
### 16. external_integrations
- id – UUID, Primary Key
- provider – VARCHAR(100)
- external_entity_id – VARCHAR(150)
- internal_entity_id – UUID
- entity_type – VARCHAR(50)
- last_synced_at – TIMESTAMPTZ, nullable
This will help map external Sabki Shop product or order identifiers to our internal records. We'll enforce appropriate uniqueness rules for each provider and entity type.
# 3. Database normalisation
Normalisation is the process of organising database tables to reduce duplicate data and prevent data inconsistencies.

We'll use three normalisation levels.
First Normal Form (1NF)
A table is in 1NF when:
- Each column contains a single, atomic value.
- There are no repeating groups.
- Each row can be uniquely identified.
Incorrect example:
user_id	name	products
1	Aman	Milk, Bread, Rice
The products column contains multiple values.

Correct example:
user_id	name	product
1	Aman	Milk
1	Aman	Bread
1	Aman	Rice
In our project, individual basket items will be stored as separate records in basket_items.
Second Normal Form (2NF)
A table must:
- Already satisfy 1NF.
- Have no partial dependency on a composite candidate key.
For example, suppose an order-item table uses (order_id, product_id) as its composite key.

If product_name depends only on product_id, it should be stored in products, not repeatedly in the order-item table.
Third Normal Form (3NF)
A table must:
- Already satisfy 2NF.
- Have no transitive dependency of non-key attributes on a candidate key.
For example, storing category_name repeatedly in every product record is unnecessary when category_id can reference a separate categories table.

This keeps category information in one place.
# 4. Database constraints and indexes
We'll apply these important rules:
Rule	Application
Primary Key	Every table has a unique identifier
Foreign Key	Maintains relationships between tables
UNIQUE	Prevents duplicate emails and household memberships
NOT NULL	Ensures required information is present
CHECK	Ensures quantity is greater than zero and prices are non-negative
INDEX	Speeds up frequent searches and joins
Important indexes will include:
- users.email
- products.category_id
- products.name
- shopping_lists.user_id
- basket_items.shopping_list_id
- orders.user_id
- user_product_interactions.user_id, product_id
We'll choose additional indexes based on actual query patterns.
# 5. Conclusion
The proposed database schema provides a structured foundation for Sabki Smart Basket. The use of relational tables, primary keys, foreign keys, constraints and normalisation helps maintain data integrity and reduce unnecessary duplication.

The database will be implemented using PostgreSQL with Prisma ORM.
# 6. Important design decisions
Before saving this documentation, keep these corrections in mind:
1. A shared list needs a household_id relationship, not just a list owner.
2. A user's preferences should be unique per user.
3. An order item should retain its purchase-time unit_price, even if the product price changes later.
4. Deleting a user or product must not accidentally erase historical purchase records. We'll define suitable deletion policies when implementing the schema.
5. External product identifiers should be managed through the integration mapping table rather than assumed to be globally unique.