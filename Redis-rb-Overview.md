**Ruby client library for redis**

_Start:_
<pre><code>require "redis"
redis = Redis.new</code></pre>

_Keys:_
<pre><code>redis.set("redis_db", "great k / v storage") # => OK
redis.get("redis_db")                        # => "great k / v storage"</code></pre>

_Counters:_
<pre><code>redis.incr("redis_db")                       # => 1
redis.decr("couch_db")                       # => -1
redis.incrby("redis_db", 99)                 # => 100
redis.decrby("couch_db", -101)               # => 100</code></pre>

_Expiration:_
<pre><code>redis.expire("redis_db", 100)                # => true</code></pre>
