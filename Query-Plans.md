# Demystifying Postgres's Query Plans

## What's the relation between a PlanState (tree) and a Plan (tree)?

10. They are sometimes called *paralleling trees* by the devs because they have the same shape.

20. The **planstate tree** is initialized from a **plan tree** via `ExecInitNode()` recursively. There is a **one-to-one mapping** from a plan node to a planstate node.
25. Each planstate node has a pointer `PlanState.plan` to its underlying **plan** node, in addition to the pointers to its children planstate nodes.

30. The plan tree is **read only** during the execution of a query. It has a longer life time than a planstate tree. The intuition is that a plan tree can be cached and reused for several instances of the same query (template), reducing (re-)planning cost.

32. The planstate tree is handed to `ExecProcNode()` for execution. Each call to `ExecProcNode()` will receive one tuple from the executors.
35. The planstate (tree) stores intermediate information that should persist across multiple calls to `ExecProcNode()`, within the execution of one query. For example, the `SortState` will retrieve all tuples from underlying nodes, sort them and store them in a buffer on the first call. It then simply returns one tuple at a time on subsequent calls.



## What's the relation between PlanState.targetlist and PlanState.ps_ProjInfo?

10. `PlanState.ps_ProjInfo` is initialized from `PlanState.targetlist`
15. When doing this, `PlanState.targetlist` is separated into two parts:
  + Non-trivial projections are put in `PlanState.ps_ProjInfo.pi_targetlist`.
  + Reordering of input attributes (simple `Var` expressions) are put in `PlanState.ps_ProjInfo.pi_directMap` and a couple of related attributes.

20. `PlanState.targetlist` is used to:
  + Mark **junk attributes**.
  + Initialize each planstate's output tuple descriptor --- with junk attributes.
  + Initialize the whole query's output tuple descriptor --- from its root node's `PlanState.targetlist` --- with junk attributes **removed**.

30. `PlanState.ps_ProjInfo` is used to:
  + Perform efficient projection with `ExecProject()`, which uses a shortcut for simpleVars.

35. Junk information is incomplete in `PlanState.ps_ProjInfo`.

## How does Postgres handle this aggregate query?

Consider this query:

```sql
Select sum(a+b), min(b), c from table GROUP BY c HAVING min(b) > 10 and max(b) < 100
```

Below is the *oversimplified* work flow:

Planning:

1. targetlist:
```
--- AggRef[sum, NIL] --- AggRef[min, NIL] --- Var[c] 
       |                    |
    (a + b)               Var[b] 
```

2. qual:
```
-------------------------  >  --------------------------   <
                         /   \                            /  \
                        /     \                          /    \
          AggRef[min,NIL]    Const[10]      Aggref[max,NIL]  Const[100]
             |                                  |
            Var[b]                            Var[b]
```