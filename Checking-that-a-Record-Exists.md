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
    175_076  activerecord-4.2.6
      1_765  arel-6.0.3
      1_423  activesupport-4.2.6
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
     28_105  activesupport-4.2.6
     17_274  activerecord-4.2.6
      2_097  arel-6.0.3
```