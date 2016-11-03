### Original:

```ruby
form_names = ['Form Name 1', 'Form Name 2', 'Form Name 5']

form_names.map do |form_name|
  Form.where(company_id: company.id, name: form_name).first.try(:id)
end
```

```sql
SELECT  "forms".* FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2  ORDER BY "forms"."id" ASC LIMIT 1 
SELECT  "forms".* FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2  ORDER BY "forms"."id" ASC LIMIT 1 
SELECT  "forms".* FROM "forms" WHERE "forms"."company_id" = $1 AND "forms"."name" = $2  ORDER BY "forms"."id" ASC LIMIT 1 
```

```
allocated memory by gem
-----------------------------------
    238_142  activerecord-4.2.6
      7_347  arel-6.0.3
      3_518  activesupport-4.2.6
```

### Improved:

```ruby
form_names = ['Form Name 1', 'Form Name 2', 'Form Name 5']

Form.where(company_id: company.id, name: form_names).ids
```

```sql
SELECT "forms"."id" FROM "forms" WHERE "forms"."company_id" = $1 AND 
  "forms"."name" IN ('Form Name 1', 'Form Name 2', 'Form Name 5')
```

```
allocated memory by gem
-----------------------------------
allocated memory by gem
-----------------------------------
    138_965  activerecord-4.2.6
      2_786  arel-6.0.3
       728  activesupport-4.2.6
```
