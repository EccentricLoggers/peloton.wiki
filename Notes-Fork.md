Fork
----

* Made a lot of hash tables and other variables `thread_local`
* Backend tid is no longer pid, it is a thread id [`postmaster.c`](https://github.com/cmu-db/peloton/blob/d19e0fff1ae45cfd08c4e98e101f12949e3d3334/src/postgres/backend/postmaster/postmaster.cpp#L5139)

* Working on `md.c` (pendingOpsTable thread_local and created in every backend now) in `mdinit`

* TODO:
1. FATAL error handling
2. YCSB benchmark
3. Move the code from on_proc_exit in ipc.c to proc_exit ?