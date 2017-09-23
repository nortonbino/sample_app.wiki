# Cap 6

## 6.1

### Ex1)
``` 
The schema file contains infos of the migration file, and also exists fields created_at and update_at.
```
### Ex2)
``` 
The schema file became empty after the command db:rollback
```
### Ex3)
``` 
ActiveRecord::Schema.define(version: 20170923154412) do

  create_table "users", force: :cascade do |t|
    t.string "name"
    t.string "email"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

end
```

