## Introduction

Peloton is an in-memory DBMS designed for read-time analytics. It can handle both fast ACID transaction and complex analytical queries on the same database. This page describes the high level architecture of Peloton database for the purpose of development. Since Peloton is very closely integrated with PostgreSQL, please pay attention to the similar concepts or data structure in both sides. For example, there are both Postgres and Peloton query plan nodes exist in the system.

## Lift Cycle of a Query

A good way to get familiar with Peloton is to track down a query and see how a query is taken and executed. Peloton is able to take user's queries either through `psql` interactive command-line interface, which is exactly the same as PostgreSQL, or through connectivity API programmatically, such as JDBC. Peloton has a multi-threaded architecture. A `Backend` thread would be created by the `Postmaster` for echo connections constructed by users. A connection can be a `psql` session or API managed session. The concept of connection or `Backend` is important when it comes to query plan caching. After backend receives a query, Postgres query planner will take the query as plain string and perform rewriting, planning and optimization. The details of these steps are beyond the scope of this document and you can refer to relevant parts of Postgres documentation if you are interested in. After query planning, a tree of plan in terms of Postgres plan node would be generated. 

In PostgerSQL's architecture, there are four steps for the execution of a DML query. `ExecutorStart()` does some initializations that would initialize Postgres plan node tree into Postgres plan state tree. `ExecutorRun()` invokes the actual execution of the plan state tree. `ExecutorFinish()` and `ExecutorEnd()` clear up the query but are not interesting to us. Peloton takes over the execution path at the time when queries reach `ExecutorRun()` without invoking any Postgres executors. A good code entry point for this part is `sec/postgres/backend/executor/execMain.cpp`.

However, Peloton cannot execute Postgres plan state tree directly as Peloton executors can only understand Peloton query plan node. The Postgres query plan trees would be transformed to Peloton query plan trees before they can be executed. We call this process `Plan Mapping`, which will be talked about in detail in the next section. After plan mapping, Peloton executes the plan tree recursively. The results of execution would be Peloton tuples, which would be transformed into Postgres tuples and sent back to user.

## Plan Mapping

A query can be further classified into DDL queries and DML queries. The two categories of queries have two different processing paths both in PostgreSQL and in Peloton. After taking over from Postgres
## Plan Execution

## Plan Caching