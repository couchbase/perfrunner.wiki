### Defaults

Parameter                                     | Values
----------------------------------------------|-------------------------------
number of max  concurrent reps per bucket     | 32
checkpoint interval in secs                   | 1800
limit of replication batch size               | 500 docs, 2048 kilobytes
connection timeout                            | 180 secs
number of worker process per vb replicator    | 4
max number HTTP connections per vb replicator | 20
max number retries per connection             | 2
vb replicator waiting time before restart     | 30 

### REST API

    curl -XPOST -u Administrator:password http://127.0.0.1:8091/internalSettings -d xdcrMaxConcurrentReps=256
    curl -XPOST -u Administrator:password http://127.0.0.1:8091/internalSettings -d xdcrWorkerBatchSize=5000
    curl -XPOST -u Administrator:password http://127.0.0.1:8091/internalSettings -d xdcrDocBatchSizeKb=20480
    curl -XGET -u Administrator:password http://127.0.0.1:8091/internalSettings | python -mjson.tool

### Meta/doc ops latency

First, please note both stats are latency for a batch of keys/docs,  not single key/doc latency.  "meta ops latency " means the latency we send multiple getMeta (500 at most) for a batch of keys, and "doc ops latency" means the latency we send a batch of docs (500 at most) to destination node. 

Both stats are computed as the weighted average of the stats from all vb replicator worker processes. In particular, each vb replicator worker process will monitor two latency stats and use the batch size as weight, and pass the pair (meta ops latency, weight), (docs ops latency, weight) to upper stats collector, which will aggregate them separately and pass the aggregated results all the way up to vb replicator, bucket replicator, node,  and finally cluster-wise stats collector.  The final stats you see on UI is computed as the weighted average (the total aggregated latency divided by total weights).

The reason we compute it this way is because we cannot simply average the latency directly for different batch size, e.g.,  one vb replicator has latency 1s with just 1 doc and another vb replicator has latency 999 sec with 500 docs, the latency should not be computed as (1+999)/2 = 500 secs

Such stats are called "per replication lazy computed stats",  other than two latency stats, the "precent of complete" also falls into this category for the same reason. 

Here is a simplified example,  we have two nodes (N1, N2).   N1 sends 500 docs to remote with latency 60 seconds,  N2 sends 100 docs to remote with latency 12 seconds, the weighted average is  (500*60 + 100*12)/(500+100) = 52 seconds.