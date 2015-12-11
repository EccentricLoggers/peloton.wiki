## Introduction

Peloton is an in-memory DBMS designed for read-time analytics. It can handle both fast ACID transaction and complex analytical queries on the same database. This page describes the high level architecture of Peloton database for the purpose of development.

## Lift Cycle of a Query

A good way to get familiar with Peloton is to track down a query and see how a query is taken and executed. Peloton is able to take user's queries either through `psql` interactive command-line interface, which is exactly the same as PostgreSQL, or through connectivity API programmatically, such as JDBC. Peloton has a multi-threaded architecture. A `Backend` thread would be created by the `Postmaster` for echo connections constructed by users. A connection can be a `psql` session or API managed session. 

## Plan Mapping

## Plan Execution

## Plan Caching