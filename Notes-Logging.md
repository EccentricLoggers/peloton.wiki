# Logging Module Design

![Logging dataflow](https://github.com/cmu-db/peloton/wiki/images/logging_dataflow.png)

Logging manager controls all backend loggers and frontend loggers. It provides interfaces to query and manage these loggers. During Peloton startup, logging manager reads configuration file for log settings. Such as which logging protocol should be used.

The backend loggers are thread-local instances. It is responsible of collecting all logs generated in the work thread.

The frontend logger is a global singleton instance. Logging manager ensures all newly created backend loggers are linked to the frontend loggers. Then the frontend logger continuously collects logs from all registered backend loggers and flush log records to log file or other persistent store.

# Logging Module workflow and important interfaces

![Logging workflow](https://github.com/cmu-db/peloton/wiki/images/logging_callmap.png)

# Logging State Diagram

0. **invalid**
1. **Standby** -- Bootstrap
2. **Recovery** -- Optional recovery
3. **Logging** -- Collect data and flush when commit
4. **Terminate** -- Collect any remaining data and flush
5. **Sleep** -- Disconnect backend loggers and frontend logger from manager

![Logging workflow](https://github.com/cmu-db/peloton/wiki/images/logging_sm.png)

# Peloton Logging Protocol

+ Separate checkpoint is not required for recovery.
+ Lightweight logging for insert, update. Lower logging overhead when execute transactions.
+ When recovery, only redo the log item with "committing" status. Other consistent items are discarded.
+ Minimize log file size.

## No tuple data in the log file

Only tuple header information is recorded in logs. We use database ID, table ID and tuple offset to refer tuple data in tuple data storage.

## Write Behind Log
