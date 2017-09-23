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

## 6.1.3

### Ex1)
``` 
irb(main):011:0> user.name.class
=> String
irb(main):012:0> user.email.class
=> String
```

### Ex2)
```
irb(main):013:0> user.created_at.class
=> ActiveSupport::TimeWithZone
irb(main):014:0> user.updated_at.class
=> ActiveSupport::TimeWithZone
```
## 6.1.4

### Ex1)
```
irb(main):017:0>  User.find_by(name: "Norton")
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "Norton"], ["LIMIT", 1]]
=> #<User id: 1, name: "Norton", email: "abc@c.d", created_at: "2017-09-23 16:05:48", updated_at: "2017-09-23 16:05:48">
``` 
### Ex2)
```
irb(main):018:0> User.all.class
=> User::ActiveRecord_Relation
```

### Ex3)
```
irb(main):020:0> User.all.length
  User Load (0.4ms)  SELECT "users".* FROM "users"
=> 2
```

