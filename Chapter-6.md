# Cap 6

## 6.1.1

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

## 6.1.2

### Ex1)
```
irb(main):009:0> x = User.new
=> #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>
irb(main):010:0> x.class
=> User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime)
```
### Ex2)
```
irb(main):003:0> c.class.superclass
=> ApplicationController
irb(main):004:0> c.class.superclass.superclass
=> ActionController::Base
```


