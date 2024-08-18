### SQL Code

```sql
EXEC sp_rename 'tutorial_schema.orders' 'stg_orders';
EXEC sp_rename 'tutorial_schema.products' 'stg_products';
EXEC sp_rename 'tutorial_schema.reviews' 'stg_reviews';
EXEC sp_rename 'tutorial_schema.users' 'stg_users';
```

```sql
CREATE TABLE tutorial_schema.fact_orders
AS
SELECT 
id,
created_at,
format(created_at, 'yyyy-MM') as year_month,
user_id,
product_id,
quantity,
unit_price,
quantity*unit_price as total_order_amount
FROM
tutorial_schema.stg_orders; 
```