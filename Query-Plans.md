## What's the relation between a PlanState (tree) and a Plan (tree)?

10. They are called *paralleling trees* because they have the same shape.
20. The **planstate tree** is initialized from a **plan tree** via `ExecInitNode()` recursively. There is a one-to-one mapping from a plan node to a planstate node.
25. Each planstate node has a pointer to its underlying **plan** node, in addition to the pointers to its children planstate nodes.
30. The plan tree is **read only** during the execution of a query. It has a longer life time than a planstate tree. The intuition is that a plan tree can be cached and reused for several instances of the same query (template), reducing (re-)planning cost.
32. The planstate tree is handed to `ExecProcNode()` for execution. Each call to `ExecProcNode()` will receive one tuple from the executors.
35. The planstate (tree) stores intermediate information that should persist across calls to `ExecProcNode()`, within the execution of one query.