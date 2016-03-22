Peloton implements different kinds of multi-version concurrency-control (MVCC) protocols to serialize transactions. In this article, we describe in detail how each protocol can influence the performance of transaction processing.

The MVCC protocols implemented in Peloton include:

1. Multi-version optimistic concurrency control (MVOCC);
2. Multi-version two-phase locking (MV2PL);
3. Multi-version timestamp ordering (MVTO);
4. Serializable snapshot isolation (SSI).

