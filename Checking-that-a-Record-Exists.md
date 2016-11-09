### Original:

```ruby
Form.where(company_id: company_id, name: name).present?
```

```sql
SELECT "forms".* FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2
```

### Improved:

```ruby
Form.exists?(company_id: company_id, name: name)
```

```sql
SELECT 1 AS one FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2 LIMIT 1
```
