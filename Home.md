
|<ol><li><a href="#what">What Is Peloton?</a></li><li><a href="#purpose">What Is Peloton For?</a></li><li><a href="#problem">What Problem Does Peloton Solve?</a></li><li><a href="#principles">What Design Principles Underlie Peloton?</a></li><li><a href="#how">How Does Peloton Accomplish Its Goals?</a></li></ol>|[[images/peloton-logo.jpg|width=200px]]|
|:-----------|-----------:|


<a name="what" />
## What Is Peloton?

Short description about Peloton.

#### History of Peloton

Short history

The following links provide more context around Peloton and the challenges that it attempts to address:

* [&ldquo;Making Netflix API More Resilient&rdquo;](http://techblog.netflix.com/2011/12/making-netflix-api-more-resilient.html)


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

Even when all dependencies perform well the aggregate impact of even 0.01% downtime on each of dozens of services equates to potentially hours a month of downtime __if you do not engineer the whole system for resilience__. 

***

When everything is healthy the request flow can look like this:

[[images/soa-1-640.png]]

These issues are exacerbated when network access is performed through a third-party client &mdash; a &ldquo;black box&rdquo; where implementation details are hidden and can change at any time, and network or resource configurations are different for each client library and often difficult to monitor and change. 


<a name="principles" />
## What Design Principles Underlie Peloton?

Peloton works by:
* Preventing any single dependency from using up all container (such as Tomcat) user threads.


<a name="how" />
## How Does Peloton Accomplish Its Goals?

Peloton does this by:
* Wrapping all calls to external systems (or &ldquo;dependencies&rdquo;) in a `PelotonCommand` or `PelotonObservableCommand` object which typically executes within a separate thread (this is an example of the [command pattern](http://en.wikipedia.org/wiki/Command_pattern)).


When you use Peloton to wrap each underlying dependency, the architecture as shown in diagrams above changes to resemble the following diagram. Each dependency is isolated from one other, restricted in the resources it can saturate when latency occurs, and covered in fallback logic that decides what response to make when any type of failure occurs in the dependency:

[[images/soa-4-isolation-640.png]]

Learn more about [[How It Works]] and [[How To Use]].
