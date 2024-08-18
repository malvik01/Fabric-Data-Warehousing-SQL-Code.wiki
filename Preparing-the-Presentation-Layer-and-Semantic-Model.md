### SQL Code

```sql
EXEC sp_rename 'tutorial_schema.orders' 'stg_orders';
EXEC sp_rename 'tutorial_schema.products' 'stg_products';
EXEC sp_rename 'tutorial_schema.reviews' 'stg_reviews';
EXEC sp_rename 'tutorial_schema.users' 'stg_users';
```