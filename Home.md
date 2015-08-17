
|<ol><li><a href="#what">What Is Peloton?</a></li><li><a href="#purpose">What Is Peloton For?</a></li><li><a href="#problem">What Problem Does Peloton Solve?</a></li><li><a href="#principles">What Design Principles Underlie Peloton?</a></li><li><a href="#how">How Does Peloton Accomplish Its Goals?</a></li></ol>|[[images/peloton-logo.jpg|width=200px]]|
|:-----------|-----------:|

**Welcome to the Peloton wiki. Please choose your topic from the sidebar on the right.**

<a name="what" />
## What Is Peloton?

Peloton is a distributed in-memory DBMS designed for hybrid transaction/analytical processing (HTAP) workloads and next-generation storage technologies.

<a name="purpose" />
## What Is Peloton For?

Peloton is designed to do the following:
* Give protection from and control over latency and failure from dependencies accessed (typically over the network) via third-party client libraries.


<a name="problem" />
## What Problem Does Peloton Solve?

Small description.

Example:
For example, for an application that depends on 30 services where each service has 99.99% uptime, here is what you can expect:

>99.99<sup>30</sup>  =  99.7% uptime  
>0.3% of 1 billion requests = 3,000,000 failures  
>2+ hours downtime/month even if all dependencies have excellent uptime.  

Reality is generally worse.

***


<a name="principles" />
## What Design Principles Underlie Peloton?

Peloton works by:
* Preventing any single dependency from using up all container (such as Tomcat) user threads.

<a name="how" />
## How Does Peloton Accomplish Its Goals?

Peloton does this by:
* Wrapping all calls to external systems (or &ldquo;dependencies&rdquo;) in a `PelotonCommand` or `PelotonObservableCommand` object which typically executes within a separate thread (this is an example of the [command pattern](http://en.wikipedia.org/wiki/Command_pattern)).

Learn more about [[How It Works]] and [[How To Use]].
