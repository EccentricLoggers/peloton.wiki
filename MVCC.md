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

|                                  |                                                        |         |                   |          |          |                                    |
|----------------------------------|--------------------------------------------------------|---------|-------------------|----------|----------|------------------------------------|
|                                  | **vtid**                                                   | **vbeg**    | **vend**              | **visible?** | **mutable?** | **Constraint**                         |
| **Past Insert/Past Delete**          | INITIAL                                                | <= lcid | < lcid            | N        | N        |                                    |
| **Past Insert/Future Delete**        | INITIAL                                                | <= lcid | > lcid and <> INF | Y        | N        |                                    |
| **Past Insert/Alive**                | INITIAL                                                | <= lcid | INF               | Y        | Y        |                                    |
| **Future Insert/Futre Delete**      | INITIAL                                                | > lcid  | > lcid and <> INF | N        | N        |                                    |
| **Future Insert/Alive**              | INITIAL                                                | > lcid  | INF               | N        | N        | May conflict Insert key constraint |
| **Aborted Insert**                   | INVALID                                                | INF     | INF               | N        | N        |                                    |
| **Deleted own Insert**               | INVALID                                                | INF     | <> INF            | N        | N        |                                    |
| **Impossible**                       | tid                                                    | <= lcid | < lcid            |          |          |                                    |
| **Impossible**                       | tid                                                    | <= lcid | > lcid and <> INF |          |          |                                    |
| **Own Latched for Delete**           | tid                                                    | <= lcid | INF               | N        | N        |                                    |
| **Impossible**                       | tid                                                    | > lcid  | > lcid and <> INF |          |          |                                    |
| **Impossible**                       | tid                                                    | > lcid  | INF               |          |          |                                    |
| **Own Dirty Insert**                 | tid                                                    | INF     | INF               | Y        | Y        |                                    |
| **Past Insert/Other dirty delete**   | <> tid and <> INF                                      | <= lcid | INF               | Y        | N        |                                    |
| **Future Insert/Other dirty delete** | <> tid and <> INF                                      | > lcid  | INF               | N        | N        |                                    |
| **Other dirty Insert**               | <> tid and <> INF                                      | INF     | INF               | N        | N        |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
|                                  |                                                        |         |                   |          |          |                                    |
| Rule 0:                          | Visible = the tuple should be present in a SELECT      |         |                   |          |          |                                    |
| Rule 1:                          | Only try to latch a tuple's vtid when it's visible     |         |                   |          |          |                                    |
| Rule 2:                          | vbeg and vend are changed only in the committing phase |         |                   |          |          |                                    |
| Rule 3:                          | Only visible tuples are mutable (but not vice versa)   |         |                   |          |          |                                    |

Extended from : http://imdm.ws/2014/papers/schwalb.pdf :+1: 