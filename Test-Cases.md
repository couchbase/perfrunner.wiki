Bucket compaction
-----------------
Steps:

0. Disable auto-compaction.
1. Create initial dataset, wait for persistence and TAP replication.
2. Mutate all items in dataset. Wait for persistence and TAP replication.
3. Trigger bucket compaction, report total compaction time.

Variations:

1. Environment.
2. Number of items.

Index compaction
----------------
Steps:

0. Disable auto-compaction, disable automatic index updates.
1. Create initial dataset, wait for persistence and TAP replication.
2. Define design documents.
3. Trigger index build, wait for indexing to finish.
4. Mutate all items in dataset. Wait for persistence and TAP replication.
5. Trigger index build, wait for indexing to finish.
6. Trigger index compaction, report total compaction time.

Variations:

1. Environment.
2. Number of items.
3. Index size.

Initial indexing
----------------
Steps:

0. Disable auto-compaction.
1. Create initial dataset, wait for persistence and TAP replication.
2. Compact bucket.
3. Define design documents.
4. Trigger index build, report total indexing time.

Variations:

1. Environment.
2. Number of items/resident ratio.
3. Index size.
4. Number of buckets.

Incremental indexing
--------------------
Steps:

0. Disable auto-compaction, disable automatic index updates.
1. Create initial dataset, wait for persistence and TAP replication.
2. Compact bucket.
3. Define design documents.
4. Trigger index build, wait for indexing to finish.
5. Mutate all items in dataset. Wait for persistence and TAP replication.
6. Compact bucket.
7. Trigger index build, report total indexing time.

Variations:

1. Environment.
2. Number of items/resident ratio.
3. Index size.
4. Number of buckets.

Static Rebalance
----------------
Steps:

0. Disable auto-compaction.
1. Create initial dataset, wait for persistence and TAP replication.
2. Compact bucket.
3. Trigger cluster rebalance (IN/OUT), report total rebalance time.

Variations:

1. Environment.
2. Number of items/resident ratio.

Static Rebalance with Index
----------------
Steps:

0. Disable auto-compaction.
1. Create initial dataset, wait for persistence and TAP replication.
2. Compact bucket.
3. Define design documents.
4. Trigger index build, wait for indexing to finish.
5. Trigger cluster rebalance (IN/OUT), report total rebalance time.

Variations:

1. Environment.
2. Number of items/resident ratio.
3. Index size.

Initial XDC replication
-----------------------
Steps:

0. Disable auto-compaction.
1. Create initial dataset (source cluster), wait for persistence and TAP replication.
2. Compact bucket.
3. Initialize remote replication, report average replication rate.

Variations:

1. Environment.
2. Number of items/resident ratio.
3. Number of buckets.
4. Replication type (bidir/unidir).