# Chapter 13

## 13.1.1

### Ex 1)
```
 created_at: nil, updated_at: nil> 
```

### Ex 2)
```
2.3.1 :008 > micro.user
 => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-24 13:50:10", updated_at: "2017-10-24 13:50:10", password_digest: "$2a$10$m5O2qM51qiY1Hx4ZAiE6WOGo2ST9Jplkcz7K1fO9VJh...", remember_digest: nil, admin: true, activation_digest: "$2a$10$mq9XH2aKQNUzUzfPFotlbOYqYCkgUk9BL.DerHzXEA6...", activated: true, activated_at: "2017-10-24 13:50:10", reset_digest: nil, reset_sent_at: nil> 
```

```
2.3.1 :009 > micro.user.name
 => "Example User" 
```

### Ex 3)
```
["created_at", "2017-11-07 11:43:02.135353"], ["updated_at", "2017-11-07 11:43:02.135353"]]
```.

## 13.1.2)

### Ex 1) It's not valid.

## 13.1.3

### Ex 1)
```
2.3.1 :002 > micropost = user.microposts.create(content: "Lorem ipsum")
   (0.1ms)  begin transaction
  SQL (0.8ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2017-11-07 12:20:05.909382"], ["updated_at", "2017-11-07 12:20:05.909382"]]
   (101.5ms)  commit transaction
 => #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-07 12:20:05", updated_at: "2017-11-07 12:20:05"> 
```

### Ex 2)
```
2.3.1 :004 > user.microposts.find(micropost)
ArgumentError: You are passing an instance of ActiveRecord::Base to `find`. Please pass the id of the object by calling `.id`.
	from (irb):4
```

### Ex 3) True. False.

