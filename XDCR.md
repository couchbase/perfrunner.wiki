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
