### Original:

```ruby
Sheet.where(company_id: company_id, id: sheet_id).count >= 1
```

```sql
SELECT COUNT(*) FROM "sheets" WHERE "sheets"."company_id" = $1 AND "sheets"."id" = $2
```

### Improved:

```ruby
Sheet.exists?(company_id: company_id, id: sheet_id)
```

```sql
SELECT 1 AS one FROM "sheets" WHERE "sheets"."company_id" = $1 AND "sheets"."id" = $2 LIMIT 1
```
