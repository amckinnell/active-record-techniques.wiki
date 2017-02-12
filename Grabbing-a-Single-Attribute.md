### Original:

```ruby
Form.where(company_id: company.id, id: form.id).select(:state).first.state
```

```sql
SELECT  "forms"."state" FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."id" = $2  ORDER BY "forms"."id" ASC LIMIT 1 
```

### Improved:

```ruby
Form.where(company_id: company.id, id: form.id).pluck(:state)
```

```sql
SELECT "forms"."state" FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."id" = $2
```
