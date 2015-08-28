## How Postgres executes a query plan --- an overview from one million miles high

As the starting point of this question, we have a **Plan tree** consisting of **Plan node**s. 
The plan nodes carries essential constant information of a query (template).
For example:
```sql
SELECT x FROM table WHERE y > $1
```
 the attribute ID `y` and the comparator `>` is constant for this query, but the value of `$1` is not.

Next step, for each execution instance of the query (template), Postgres will create a **PlanState tree** consisting of **PlanState ndoe**s.
This is done by calling `ExecInitNode()` on the **Plan tree** recursively.
The two trees basically have the same shape.

During executor, the root of the plan state tree is passed to `ExecProcNode()`, which returns one tuple from the underlying query per call. Each node in the tree will call `ExecProcNode()` on its children resursively.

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
  + Initialize each planstate's output tuple descriptor --- with junk attributes. See `ExecAssignResultTypeFromTL()`.
  + Initialize the whole query's output tuple descriptor --- from its root node's `PlanState.targetlist` --- with junk attributes **removed**. See `ExecCleanTypeFromTL()`.

30. `PlanState.ps_ProjInfo` is used to:
  + Perform efficient projection with `ExecProject()`, which uses a shortcut for simpleVars.

35. Junk information is incomplete in `PlanState.ps_ProjInfo`.

## How does Postgres handle this aggregate query?

Consider this query:

```sql
SELECT sum(a+b), min(b), c from table GROUP BY c HAVING min(b) > 10 and max(b) < 100
```

Below is the *oversimplified* work flow when creating an `AggState`:

Planning:

+ Step 1. `targetlist` handles the `SELECT` clause:

targetlist:
```
--- AggRef[sum, NIL] --- AggRef[min, NIL] --- Var[c] 
       |                    |
    (a + b)               Var[b] 
```

+ Step 2. `qual` handles the `HAVING` clause:

qual:
```
-------------------------  >  --------------------------   <
                         /   \                            /  \
                        /     \                          /    \
          AggRef[min,NIL]    Const[10]      Aggref[max,NIL]  Const[100]
             |                                  |
            Var[b]                            Var[b]
```

+ Step 3. Scan the above two lists and identify all **AggRef(State)**s, put them in `AggState.aggs`
```
---- max(b) --- min(b) --- min(b) --- sum(a+b)
```
Note:

1. Order is reversed (for no reason)

2. There can be duplicates (e.g., `min(b)`)

+ Step 4. **Eliminate duplicates** from the above list, put them in `AggState.peragg[]` and **assign the aggno to corresponding nodes in `targetlist` and `qual`**.

AggState.peragg[ ]:
```
---- max(b) --- min(b) --- sum(a+b)
```

targetlist:
```
--- AggRef[sum, 2] --- AggRef[min, 1] --- Var[c] 
       |                    |
    (a + b)               Var[b] 
```

qual:
```
-------------------------  >  --------------------------   <
                         /   \                            /  \
                        /     \                          /    \
               AggRef[min,1]    Const[10]      Aggref[max,0]  Const[100]
                  |                                  |
                Var[b]                            Var[b]
```

+ During execution, when an aggregated tuple is to be output, the aggregate values are store in `exct_aggvalues[ ]`, which is defined by `AggState.peragg[ ]`

exct_aggvalues[ ]:
```
------------------------------
| max(b) | min(b) | sum(a+b) |
------------------------------
```

+ When evaluating the targetlist or the qual, if an `AggRef` is encountered, the returned value is simply extracted from `exct_aggvalues[aggno]`