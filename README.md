# Redis-data-structure


Task 1
127.0.0.1:6379> set name Animesh
OK
127.0.0.1:6379> get name
"Animesh"
127.0.0.1:6379> del name
(integer) 1
127.0.0.1:6379> get name
(nil)

Task 2: 
127.0.0.1:6379> set city Delhi NX
OK
127.0.0.1:6379> set city Pune NX
(nil)
127.0.0.1:6379> set city Pune XX
OK
127.0.0.1:6379> get city
"Pune"
127.0.0.1:6379> get country India XX
(error) ERR wrong number of arguments for 'get' command
127.0.0.1:6379> set country India XX
(nil)
127.0.0.1:6379> get country
(nil)

Task 3: 
127.0.0.1:6379> set message hello
OK
127.0.0.1:6379> append message ' world'
(integer) 11
127.0.0.1:6379> get message
"hello world"

Task 4: 
127.0.0.1:6379> set count 10
OK
127.0.0.1:6379> inc count
(error) ERR unknown command 'inc', with args beginning with: 'count' 
127.0.0.1:6379> incr count
(integer) 11
127.0.0.1:6379> incr count 5
(error) ERR wrong number of arguments for 'incr' command
127.0.0.1:6379> incrby count 5
(integer) 16
127.0.0.1:6379> decr count
(integer) 15

Task 5: 
127.0.0.1:6379> set otp 1234                                                                                       
OK
127.0.0.1:6379> ttl otp
(integer) -1
127.0.0.1:6379> expire otp 60
(integer) 1
127.0.0.1:6379> ttl otp
(integer) 54
127.0.0.1:6379> ttl otp
(integer) 38
127.0.0.1:6379> get otp
"1234"
127.0.0.1:6379> ttl otp
(integer) 28
127.0.0.1:6379> ttl otp
(integer) 0
127.0.0.1:6379> ttl otp
(integer) -2
127.0.0.1:6379> ttl otp
(integer) -2
127.0.0.1:6379> get otp
(nil)
127.0.0.1:6379> set otp 1234
OK
127.0.0.1:6379> expire otp 15
(integer) 1
127.0.0.1:6379> ttl otp
(integer) 9
127.0.0.1:6379> persist otp
(integer) 1
127.0.0.1:6379> ttl otp
(integer) -1
127.0.0.1:6379> get otp
"1234"

Task 6:
127.0.0.1:6379> rpush fruits apple banana mango
(integer) 3
127.0.0.1:6379> lpush fruits orange
(integer) 4
127.0.0.1:6379> lrange fruits 0 -1
1) "orange"
2) "apple"
3) "banana"
4) "mango"
127.0.0.1:6379> rrange fruits 0 -1
(error) ERR unknown command 'rrange', with args beginning with: 'fruits' '0' '-1' 
127.0.0.1:6379> llen fruits
(integer) 4
127.0.0.1:6379>

Task 7:
127.0.0.1:6379> lpop fruits
"orange"
127.0.0.1:6379> rpop fruits
"mango"
127.0.0.1:6379> lset fruits 0 grapes
OK
127.0.0.1:6379> lrange fruits 0 -1
1) "grapes"
2) "banana"

Task 8:
127.0.0.1:6379> blpop jobs 10
(nil)
(10.03s)
127.0.0.1:6379> blpop jobs 10
(nil)
(10.06s)
127.0.0.1:6379> blpop jobs 10                                 
1) "jobs"
2) "job1"
(8.63s)
127.0.0.1:6379> lpush jobs job1
(integer) 1
127.0.0.1:6379>

Task 9:
127.0.0.1:6379> expire fruits 100
(integer) 1
127.0.0.1:6379> ttl fruits
(integer) 95
127.0.0.1:6379> persist fruits
(integer) 1
127.0.0.1:6379> ttl fruits
(integer) -1
127.0.0.1:6379> lrange fruits 0 -1
1) "grapes"
2) "banana"
127.0.0.1:6379>

Task 10:
127.0.0.1:6379> hset student:1 name Anish age 23 city Mumbai
(integer) 3
127.0.0.1:6379> hget name
(error) ERR wrong number of arguments for 'hget' command
127.0.0.1:6379> hget student:1 name
"Anish"
127.0.0.1:6379> hgetall student:1
1) "name"
2) "Anish"
3) "age"
4) "23"
5) "city"
6) "Mumbai"
127.0.0.1:6379>

Task 11:
127.0.0.1:6379> hset student:1 city Pune
(integer) 0
127.0.0.1:6379> hincrby student:1 age 1
(integer) 24
127.0.0.1:6379> hset student:1 course Computer Science
(error) ERR wrong number of arguments for 'hset' command
127.0.0.1:6379> hset student:1 course Computer-Science
(integer) 1
127.0.0.1:6379> hdel student:1 age
(integer) 1
127.0.0.1:6379> hexists student:1 age
(integer) 0
127.0.0.1:6379> hgetall student:1
1) "name"
2) "Anish"
3) "city"
4) "Pune"
5) "course"
6) "Computer-Science"

Task 12:
127.0.0.1:6379> expire student:1 120
(integer) 1
127.0.0.1:6379> ttl student:1
(integer) 111
127.0.0.1:6379> persist student:1
(integer) 1
127.0.0.1:6379> ttl student:1
(integer) -1
127.0.0.1:6379> hgetall student:1
1) "name"
2) "Anish"
3) "city"
4) "Pune"
5) "course"
6) "Computer-Science"
127.0.0.1:6379> del student:1
(integer) 1
127.0.0.1:6379> exists student:1
(integer) 0


