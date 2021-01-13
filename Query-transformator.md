# Query transformator

The query transformation process that executed before performing used to solve two problems.  
  1. Creating query context
  2. Amment item type name to table name and attribute names to column names, adjust inheritance.

During transformation process system collect information about query like what types are used.
This information will be used for cache segment calculation.

Transformation process looking for points for data injection as an example of these points are table name and attributes name :

Example:
```sql
SELECT * FROM <'table | item' name> as alias
```

If you use asterisc instead of explicit columns names it will b amended columns that are present in corresponded table:

Query transformation example:

Source:
```sql
SELECT * FROM <'table | item' name> as alias
```
↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓

Result:
```sql

```