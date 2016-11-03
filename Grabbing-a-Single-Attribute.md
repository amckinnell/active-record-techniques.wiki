### Original:

```ruby
Form.where(company_id: company.id, id: form.id).select(:state).first.state
```

```sql
SELECT  "forms"."state" FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."id" = $2  ORDER BY "forms"."id" ASC LIMIT 1 
```

```
allocated memory by gem
-----------------------------------
   6_525_440  activesupport-4.2.6
   2_687_315  2.2.3/lib
   1_018_240  activemodel-4.2.6
```

### Improved:

```ruby
Form.where(company_id: company.id, id: form.id).pluck(:state)
```

```sql
SELECT "forms"."state" FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."id" = $2
```

```
allocated memory by gem
-----------------------------------
    114_128  activerecord-4.2.6
     36_743  activesupport-4.2.6
     24_376  factory_girl-4.7.0
```