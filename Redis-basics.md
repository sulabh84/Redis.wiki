### Commands:

#### Keys:
```
Max limit is 512 MB
Set customer:1000 john  
NX - non exixtance and 
XX - existance of the key
PX - milliseconds TTL
EX - seconds TTL
Later want to set TTL:
Pexpire key second

To check the expiry on the key:
	ttl key   → return time in seconds
	pttl key → return time left in milliseconds

To remove the ttl on the key:
	persist <key>

Get customer:1000
Del customer:1000
Unlink customer:1000 -> this is an async delete
Scan  -> to scan all the keys
Set the value if key exists:
	Exists key 
```
#### Strings:
```
Max limit is 512MB

Can be of Text/number/float/binary data
Increment value:
	Incrby key increment
	Incrbyfloat   → float numbers
Decrement value:
	Decrby key decrement
	Decrbyfloat → for float number
To check the datatype of the key:
	Type key
To check Object encoding of the key
	Object encoding key
To check lenght of a key
	Strlen key

```

#### Hashes:
```
Save object and retrieve it
Saves one or more field-value for a single key like json
Stored extermiliy efficiently
Stores only Strings not other datatype like Hashes, linkedlist, arrraylist

Set a Hash:
	Hset key field value
Check existance of a field in hash
	Hexists key field
To get the field value
	Hget key field
To delete a field:
	Hdel key field
To increment a field value:
	Hincrby key field
	Hincrbyfloat key field
To set new field:
	Hset key field value
	Hsetnx key field value → only when not existes
To get value:
	Hget key field
	Hgetall key
	Hscan key cursor match
		Hscan hh 0 name
	Hmget key field
	Hkeys key
	Hvals key
```

#### List:
```
It is a doubly linked list.
It has laft and right pointers
Push:
	LPUSH key value
	RPUSH key value
POP
	LPOP key
	RPOP key
Traverse:
	LLEN key     ->length of the list
	LRANGE key start stop  ->  return the value of the range -1 is for end
Stack:
	If use LPUSH and LPOP then list become stack
Queue
	If addition is from RPUSH and deletion from LPOP the list become queue

Other operations:
	LINDEX key index
	LINSERT key BEFORE | AFTER pivot value
	LSET key index value
	LREM key count value
	LTRIM key start end
```

#### Sets:
```
Unordered collection of unique strings
Operations:
	Difference
	Intersect
	Union

To add element in a set:
	SADD key members
To retrive values:
	SMEMBERS key
	SSCAN key cursor MATCH pattern COUNT count
If member exists:
	SISMEMBER key member
To remoe a members
	SREM key members
	SPOP key count   → remove random count elements
Remove maching value from first set per sencond set
	SDIFF
Intersections of tow sets:
	SINTER
Union of two sets:
	SUNION
Ttl on the set:
	EXPIRE key millies
```

### Sorted Sets:
```
Floating point score
Manipulate by value, position, score and lexygraphically
It supports union and intersection operations
Are not netable

Adding a value to sorted set:
	ZADD key score members
Range based reterival:
	ZRANGE key start stop
	ZREVRANGE key start stop
Other operations:
	ZRANK key member
	ZREVRANK key member
	ZSCORE key member
	ZCOUNT key min max   → min/max inclusive
	ZRANGEBYSCORE key start end
Remove member from the sorted set:
	ZREM key mambers
	ZREMRANGEBYLEX
	ZREMRANGEBYRANK
	ZREMRANGEBYSCORE
To increment a score of a member
	ZINCRBY key score member
ZINTERSTORE destination count firstset secondset AGGREGATE SUM/AVG/MIN/MAX
ZUNIONSTORE
```

#### Time complexity:
```
SINTER → set intersect has O( n * m)
	N is the number of element in the smaller set
	M is the number of sets
LRANGE → O( s + n )
	S is the distance from start offset from HEAD for small lists, from nearest end from the large list
N number of elements specified in the specified range
```

#### Cardenality:	O (1)
```
LLEN key ⇒ for list
SCARD key ⇒  for set
ZCARD key ⇒ for sorted set

ZREMRANGEBYRANK → O( log(n) +m )
		N is the number of elemens in the set
		M is the number of elements removed from the set
LTRIM  → O(n)
```

#### Capped collection:
```
	ZADD + ZREMRANGEBYRANK
	L / RPUSH + LTRIM
Retain subset of members
	Ex: LTRIM key start end   → it maintain the element in the range
	      LRANGE key start end
	      ZREMRANGEBYRANK for sorted sets → it removes the element in the range
```

#### Secondary indexes:
```
	There is no concept of secondary index in redis
	You can create set with search value and use intersection command to find the common values
```

#### Transactions in redis:
```
	Bundle the set of command if one of then fails it will rollback the previous run command
	MULTI - indicates the start of the transaction
	EXEC  - executes the queued commands
	DISCARD  - throws away queued commands
Redis does not support nested transactions
```

#### Optimistic Locking:
```
	WATCH key - watch the key before the transaction start and if values is changed before the EXEC command run then transaction fails

Object storage using Hashes:
	HSET key field value [field value]
	HSETNX - only if vlaue is not set
	HGET key field O(1)
	HMGET key field [field]
	HGETALL key
	HSCAN key cursor [MATCH pattern] [COUNT count]
	HEXISTS key field
	HINCRBY key field increment
	HINCRBYFLOAT key field increment
	HDEL key field [field...]
	
No decrement command of value so use increment by negetive value
```

#### Publish / Subscribe:
```
Simple syndecation:	
        PUBLISH channel message
	SUBSCRIBE channel [channel...]
	UNSUBSCRIBE channel
Pattern syndecation:
	PSUBSCRIBE
	PUNSUBSCRIBE
admin:
	PUBSUB subcommand
		CHANNELS [patterns]
		NUMSUB channel
		NUMPAT 
````

#### GEO Spatials:
```
	GEOHash for encoding
	52 bit of lenght
	Sorted set of storage
	
	GEOADD key longitude latitude member 
	GEOHASH key member
	GEOPOS key member

	GEODIST key member1 member2
	GEORADIUS
	GEOREDIUSMEMBER
		
```

