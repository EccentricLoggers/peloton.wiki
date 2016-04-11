Peloton implements different kinds of multi-version concurrency-control (MVCC) protocols to serialize transactions. In this article, we describe in detail how each protocol can influence the performance of transaction processing.

The MVCC protocols implemented in Peloton include:

1. Multi-version optimistic concurrency control (`OPTIMISTIC`);
2. Multi-version optimistic concurrency control with speculative read (`SPECULATIVE_READ`);
3. Multi-version two-phase locking (`PESSIMISTIC`);
4. Multi-version two-phase locking with eager write (`EAGER_WRITE`);
5. Multi-version timestamp ordering (`TS_ORDER`);
6. Serializable snapshot isolation (`SSI`).

