## Introduction

Peloton is an in-memory DBMS designed for real-time analytics. It can handle both fast ACID transaction and complex analytical queries on the same database. 

This page describes the high level architecture of Peloton. As Peloton's frontend is based on the Postgres DBMS, please pay attention to similar concepts and data structures in the two systems. For instance, we use both Postgres and our own Peloton query plan nodes in our system.

## Life Cycle of a Query

A nice way to get familiar with Peloton's architecture is to track down the life cycle of a query, and see how a it is parsed, planned, and executed. Look at the architecture diagram below.

![Architecture FlowChart](https://www.postgresql.org/media/img/developer/backend/flow.gif)

Peloton has a multi-threaded architecture. There is a `postmaster` module that takes care of the server startup/termination. When a connection request arrives, it starts off a `backend` (also referred to as `postgres backend`) thread, and hands off the connection to the `backend`. 

Peloton can handle user's queries given either through the `psql` interactive command-line interface, which has the same API as the one in Postgres, or given through a programming language middleware API, such as the Java-oriented `JDBC`. A client connection can be, for instance, a `psql` session or a `JDBC` session.

After receiving the query, the `backend` thread parses it, performs query rewriting, and query planning. Finally, it emits a `plan tree` comprising of Postgres plan nodes. More information on this can be found [http://www.postgresql.org/docs/current/static/query-path.html](here).

A query can be further classified into DDL queries and DML queries. The two categories of queries have two different processing paths both in PostgreSQL and in Peloton. In PostgerSQL's architecture, there are four steps for the execution of a DML query. `ExecutorStart()` does some initializations that would initialize Postgres plan node tree into Postgres plan state tree. `ExecutorRun()` invokes the actual execution of the plan state tree. `ExecutorFinish()` and `ExecutorEnd()` clear up the query but are not interesting to us. Peloton takes over the execution path at the time when queries reach `ExecutorRun()` without invoking any Postgres executors. A good code entry point for this part is `sec/postgres/backend/executor/execMain.cpp`. DDL queries would be taken over by Peloton at `ProcessUtility` function in `src/posgres/backend/tcop/utility.cpp`.

However, Peloton cannot execute Postgres plan state tree directly as Peloton executors can only understand Peloton query plan node. The Postgres query plan trees would be transformed to Peloton query plan trees before they can be executed. We call this process `Plan Mapping`, which will be talked about in detail in the next section. After plan mapping, Peloton executes the plan tree recursively. The results of execution would be Peloton tuples, which would be transformed into Postgres tuples and sent back to user.

## Plan Mapping

After taking over from Postgres, DDL queries would be processed by `peloton_ddl()` whereas DML queries would be processed by `peloton_dml()`. Only DML query plans need to be mapped to Peloton plan trees. The general idea to map plans is to transform echo plan nodes in the plan tree recursively. However Peloton plan mapper does not transform directly from Postgres plan tree, instead it first preprocesses the tree by only extracting needed information from Postgres each plan node. This preprocess is performed by functions in `peloton::bridge::DMLUtils`. And then the main `PlanTransformer` would transform the preprocessed plan by recursively invoking sub-transformers based on the type of node in the tree. The result of plan mapping is a pointer of type `AbstractPlan` that points to the root of a Peloton query plan tree. A good code entry point of this part is `peloton::bridge::PlanTransformer::TransformPlan()`.

## Plan Execution

Peloton is able to build a executor tree based on a Peloton query plan tree. And then the executor tree would be executed recursively. There are several concepts worthy mentioning with regard to plan execution. Execution context is a set of states associated with certain instance of plan execution, such as parameters and transaction information. One of the advantages of separating execution context from query plan is to implement prepared statement. A planned, mapped query plan can be reused with different parameters so that the time spent for planning and mapping is saved. Besides, the execution consists of two steps. The execution tree has to be initialized and then executed. The code entry point for this part is at `src/backend/bridge/dml/executor/plan_executor.cpp`.

## Plan Caching

Peloton supports prepared statement through plan caching. Currently, user can only make use of prepared statement via connectivity API. `PREPARE` and `EXECUTE` keywords have not been supported yet. To describe how Peloton caches plan, it is necessary to talk about how Postgres implements plan caching. 

There are generally two major paths for Postgres. One-shot query such as a query typed in `psql` without using `PREPARE` command, is called a `simple query`. Such queries are never cached and would be handled by `exec_simple_query()`. However, if the user uses prepared statement feature via, say, JDBC driver, 3 steps need to be done for one instance of a query to be execute completely. 

The first step is `parse`. A prepared statement that leaves parameters blank would first need to be parsed and planned. Whether the plan would be cached is determined by several things. Database connectivity driver implementations have an idea called `client side prepared statement`. A prepared statement would not become a `server side prepared statement` until certain configurable number of invocation is reached. After then, Postgres would start to consider caching the plan. By "start to consider", I mean that even if your database driver is on `server side prepared statement` mode, Postgres will use some heuristics to decide whether or not to cache, such as not caching until 5 invocations. Once a plan is cached, it would be called a `named statement` and be given a name, if the user does not give one. The name is meaningful on a per connection basis. 

The second step is `bind`. In this step, let it be a `named statement` or a `unnamed statement`, Postgres binds parameters to their corresponding plan. To be specific, as users specify parameters in their client code, the database driver stores the parameters at client side first. Once all parameters are given, the database driver would send one message to Postgres with all parameters. And the `bind` step would triggered at server side.

The third step is `execute`. This is triggered by client code and a prepared statement with parameters would be executed.

Peloton make use of the name of the plan as key for plan caching. The value is a shared pointer of type `AbstractPlan`. Least Recently Used or LRU replacement policy is used. Since a cached plan is only meaningful within a connection, no synchronization is needed to manipulate the per-connection plan cache.

Here are a bunch of useful pointers to relevant locations of the code base:

Postgres main loop: `PostgreMain()`: `src/postgres/backend/tcop/postgres.cpp`;

Simple query entry: `exec_simple_query()`: `src/postgres/backend/tcop/postgres.cpp`;

Peloton plan cache: `src/backend/common/cache.h`.