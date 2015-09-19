### Updated tuples being updated again

This may happen with an `UpdateExecutor` on top of a `SeqScanExecutor`.

Since we now treat an UPDATE simply as DELETE+INSERT, the inserted new version is appended at the end of the base table. And because the tile-at-a-time of Peloton, SeqScan tries to scan the next tile from base table on each call to `Execute()` and returns all **visible** tuples, including those tuples inserted by the `UpdateExecutor` (yes, *dirty insert* is visible). As a result, the `UpdateExecutor` may see these tuples as visible and tries to update them **again**! You may think we could avoid updating dirty inserted tuples. But how can you tell it is not inserted by a previous INSERT statement in a multi-statement transaction?

IndexScan seems not to have this issue because it retrieves all qualified tuples upfront.

*Note: you will probably fail to produce this issue with a small test case. It is because the new versions are inserted into the same tile as which the `UpdateExecutor` is processing. These newly-inserted tuples are not visible because the visibility information is constructed earlier (by SeqScan).*

*Viable solution: let SeqScan determine the last tile group and last tuple during initialization. So it will never set visible tuples past this point. However, this solution relies on the assumption that inserted tuples are only appended at the end.*

### Can't guarantee serializability with unique index

Now we use a **multi-map** even for a primary key/unique index, in order to keep track of all tuples having that key at some point of time in history. When we try to insert a new entry in the index, we first traverse the existing entries and check if there's any visible one (to the current txn). If no, then we insert a new one. However, the above steps are **not** put in a critical section. A concurrent insert might happen between your checking visibility and blind insert.

In fact, even if we put the checking and inserting in a critical section, it is still incorrect. Because a dirty insert done by another concurrent txn is **invisible** to the current txn, so the txn will see itself eligible to insert one. To address this, we may have to lock that index entry until a transaction is finished, which sounds very undesirable.

Note: Supporting only **Snapshot Isolation** (SI) with MVCC is actually the norm. Achieving **serialization** with MVCC is **not** a well-solved problem yet in the community. But there are some works on it. For example: http://dl.acm.org/citation.cfm?id=2749436 