# Transition Diagram :

1. **Standby** -- Bootstrap
2. **Recovery** -- Optional
3. **Logging** -- Collect data and flush when commit
4. **Terminate** -- Collect any remaining data and flush
5. **Sleep** -- Disconnect backend loggers and frontend logger from manager

# Design

Peloton logging - 
+ Don't need a separate checkpoint
+ Lightweight logging for insert, update
+ All pending transaction log records are managed by log pool. Records are removed when transaction committed.
+ When recovery, only redo the log item with "committing" status. Other items are discarded.





