#Current TPC-H Status#
This page lists the current status of TPC-H support in Peloton.  For each of the 22 TPC-H queries, we list whether it works, and if not, what the cause of the issue is.

| Query         | Supported     | Cause of error  |
| ------------- |:-------------:|:---------------:|
| Query #1      | &#x2714;      | |
| Query #2      | &#x2714;      | |
| Query #3      | &#x2714;      | |
| Query #4      | &#x2715;      | Lacking support for SEMI joins.|
| Query #5      | &#x2714;      | |
| Query #6      | &#x2714;      | |
| Query #7      | &#x2715;      | Lacking support for subplans as expressions.|
| Query #8      | &#x2715;      | |
| Query #9      | &#x2715;      | |
| Query #10     | &#x2714;      | |
| Query #11     | &#x2714;      | |
| Query #12     | &#x2714;      | |
| Query #13     | &#x2714;      | |
| Query #14     | &#x2715;      | |
| Query #15     | &#x2715;      | Relies on materialized view.|
| Query #16     | &#x2714;      | |
| Query #17     | &#x2715;      | Lacking support for subplans as expressions.|
| Query #18     | &#x2714;      | |
| Query #19     | &#x2715;      | Unknown.|
| Query #20     | &#x2715;      | Lacking support for subplans as expressions.|
| Query #21     | &#x2715;      | Incorrect mapping from Postgres plan to Peloton plan.|
| Query #22     | &#x2715;      | Incorrect mapping from Postgres plan to Peloton plan.|