### Links and Resources
https://learn.microsoft.com/en-us/fabric/data-warehouse/clone-table

https://learn.microsoft.com/en-us/fabric/data-warehouse/time-travel

### SQL Code
```sql
CREATE TABLE tutorial_schema.users_clone AS CLONE OF tutorial_schema.users;
```