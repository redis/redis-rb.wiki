**Ruby client library for redis**

_Start:_
<pre><code>require "redis"
r = Redis.new</code></pre>

_Keys:_
<pre><code>r.set("redis_db", "great k / v storage")             # => OK
r.get("redis_db")                                    # => "great k / v storage"
r.keys                                               # => ["redis_db"] 
</code></pre>

_Counters:_
<pre><code>r.incr("redis_db")                                   # => 1
r.decr("couch_db")                                   # => -1
r.incrby("redis_db", 99)                             # => 100
r.decrby("couch_db", -101)                           # => 100</code></pre>

_Expiration:_
<pre><code>r.expire("redis_db", 100)                            # => true
r.expireat("redis_db", Time.now.to_i + 30)           # expire in 30 seconds</code></pre>

_Delete:_
<pre><code>r.del("redis_db")                         # => 1</code></pre>

_Hashes:_
<pre><code>r.hset("hash_dt", "key1", true)                      # => true
r.hget("hash_dt", "key1")                            # => "true"
r.hmset("hash_dt", :key2, "value2", :key3, "value3") # => OK
r.hvals("hash_dt")                                   # => ["true", "value2", "value3"]
r.hlen("hash_dt")                                    # => 3</code></pre>

_Limit & Offset:_
<pre><code>r.zrangebyscore("key", "-inf", "+inf", :limit => [0, 1])</code></pre>

_WITHSCORES:_
<pre><code>r.zrangebyscore("key", "-inf", "+inf", :with_scores => true)</code></pre>