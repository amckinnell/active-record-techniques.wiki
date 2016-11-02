### Original:

```ruby
Form.where(company_id: company_id, name: name).present?
```

```sql
SELECT "forms".* FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2
```

```
allocated memory by gem
-----------------------------------
    175076  activerecord-4.2.6
      1765  arel-6.0.3
      1423  activesupport-4.2.6
```

### Improved:

```ruby
Form.exists?(company_id: company_id, name: name)
```

```sql
SELECT 1 AS one FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2 LIMIT 1
```

```
allocated memory by gem
-----------------------------------
     28105  activesupport-4.2.6
     17274  activerecord-4.2.6
      2097  arel-6.0.3
```