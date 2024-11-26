# 1. Product and Inventory Management

## Retrieve All Products in Stock
**Need:** Ensure product availability for sales.  
**Data Operations:**
- **Insert:** Add new products to the inventory.
- **Update:** Modify stock status when stock is replenished or sold out.
- **Query:** Identify which products are available for sale.

## Get Products by Category
**Need:** Simplify product navigation for staff and customers.  
**Data Operations:**
- **Insert:** Add category details for new products.
- **Update:** Reassign products to a different category if needed.
- **Query:** Filter and display products for a specific category.

## Get Inventory Details for a Specific Product
**Need:** Track inventory levels to avoid stockouts.  
**Data Operations:**
- **Insert:** Record inventory levels during product restocking.
- **Update:** Adjust inventory levels after sales or wastage.
- **Query:** Retrieve inventory details for better stock planning.

## Products Never Sold
**Need:** Identify slow-moving or obsolete products.  
**Data Operations:**
- **Query:** Exclude products that have been sold from the list of all products.

## Revenue by Product Category
**Need:** Analyze profitability of product categories for decision-making.  
**Data Operations:**
- **Query:** Calculate revenue by aggregating sales data.

## Top-Selling Products
**Need:** Optimize inventory by focusing on popular products.  
**Data Operations:**
- **Query:** Summarize and rank products based on sales performance.
---
# 2. Customer and Order Management

## Get All Orders Made by a Specific Customer
**Need:** Facilitate customer service, such as refunds or order history requests.  
**Data Operations:**
- **Insert:** Record customer orders in the database.
- **Query:** Retrieve all orders associated with a specific customer.

## Customer Lifetime Value
**Need:** Reward loyal customers and target high-value clients.  
**Data Operations:**
- **Query:** Aggregate spending data for each customer.

## Get All Orders Within a Date Range
**Need:** Analyze recent sales trends and performance.  
**Data Operations:**
- **Query:** Filter orders by a specific time period.

## Retrieve All Payments for an Order
**Need:** Manage financial reconciliation and customer disputes.  
**Data Operations:**
- **Insert:** Record payments for orders.
- **Query:** Retrieve payment details for a specific order.
---
# 3. Employee Performance and Insights

## Total Sales Amount for a Specific Employee
**Need:** Assess employee performance and reward top performers.  
**Data Operations:**
- **Insert:** Assign orders to employees when processed.
- **Query:** Aggregate sales handled by an individual employee.

## Orders by Payment Method
**Need:** Track payment trends and improve operational efficiency.  
**Data Operations:**
- **Insert:** Record the payment method for each order.
- **Query:** Count orders by payment method.
---
# 4. Sales Analysis and Trends

## Average Order Value
**Need:** Measure business performance and customer spending patterns.  
**Data Operations:**
- **Query:** Calculate the average value of all orders.

## Most Recent Orders
**Need:** Monitor real-time sales and resolve issues quickly.  
**Data Operations:**
- **Insert:** Add new orders as they are placed.
- **Query:** Retrieve the latest orders.
---
# Overall Need for Collecting, Managing, and Using Data
### Insert:
Necessary to record new products, orders, payments, inventory levels, and employee activities. Without it, the system can't capture new business transactions.
### Update:
Critical to modify data when inventory levels change, orders are updated, or customer/employee information needs adjustment.
### Delete:
Required for removing obsolete or incorrect data, such as discontinued products or voided orders, to maintain data integrity.
### Query:
Essential for accessing and using stored data to generate reports, track performance, manage stock, and provide insights into business trends.