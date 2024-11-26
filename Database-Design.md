# Database Design Steps for POS Coffee Shop System

## 1. Requirements Gathering
- Identify the key entities and relationships involved in the coffee shop's operations (e.g., Customers, Products, Orders, Payments, etc.).
- Outline key processes like placing orders, managing inventory, processing payments, and tracking employee performance.

## 2. Conceptual Design
### Entities and Attributes:
- **Customers:** 
  - `customer_id`
  - `customer_name`
  
- **Products:** 
  - `product_id`
  - `name`
  - `description`
  - `price`
  - `stock_status`
  - `category_id`
  
- **Categories:** 
  - `category_id`
  - `category_name`
  - `description`
  
- **Orders:** 
  - `order_id`
  - `employee_id`
  - `customer_id`
  - `total_amount`
  - `timestamp`
  
- **Order_Items:** 
  - `order_item_id`
  - `order_id`
  - `product_id`
  - `quantity`
  - `price_per_unit`
  
- **Payments:** 
  - `payment_id`
  - `order_id`
  - `customer_id`
  - `payment_method`
  - `amount`

- **PaymentMethod:** 
  - `method_id`
  - `method_name`

- **Employees:** 
  - `employee_id`
  - `username`
  - `password`
  - `role`
  - `hiredate`

- **Receipt:** 
  - `receipt_id`
  - `order_id`
  - `customer_id`
  - `order_detail`
  - `amount`
  
- **Inventory:** 
  - `inventory_id`
  - `product_id`
  - `quantity`
  - `cost`
  - `last_restock`

### Relationships:
- Each order can include multiple products.
- Each payment is associated with a specific order.
- Employees handle orders.

## 3. Logical Design
### UML Diagram:
Convert the entities and relationships into a UML class diagram to visualize the structure and associations.
#### Example:
- Orders have a one-to-many relationship with Order_Items.
- Products belong to Categories.
- Payments are linked to PaymentMethods.

## 4. Normalization
Ensure the database structure adheres to normalization principles:
1. **1NF (First Normal Form):** Ensure all attributes contain atomic values and there are no repeating groups.
2. **2NF (Second Normal Form):** Ensure that all non-key attributes are fully dependent on the primary key.
3. **3NF (Third Normal Form):** Remove transitive dependencies so that non-key attributes depend only on the primary key.

#### Example:
- Split Products and Categories into separate tables to eliminate redundancy.
- Create a junction table for Order_Items to handle the many-to-many relationship between Orders and Products.

## 5. Physical Design
Define the database schema using SQL based on the normalized structure:
- Create tables for each entity with the appropriate primary and foreign keys.
- Add constraints (e.g., NOT NULL, UNIQUE, CHECK) and indexes to optimize queries.

## 6. Implementation
Implement the schema using a database management system (DBMS).
- Populate the database with sample data to validate the design.
