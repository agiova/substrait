# Code samples and examples

It's very useful to have examples of how APIs are used; both to get information on the best practices for using APIs and ideas of how they can be used.

Each language binding is intended to contain examples that are relevant to that language. New contributions are always welcome.

## Java

- [Substrait-Spark](https://github.com/substrait-io/substrait-java/tree/main/examples/substrait-spark) this demonstrates how Substrait plans can be created and consumed within Apache Spark. The examples run within a simple Spark cluster, composed by a couple of Docker containers.

## Python

- [LOTUS](https://github.com/stanford-futuredata/lotus) is a query engine for LLM-powered data processing with a Pandas-like API. LOTUS implements semantic operators (sem_filter, sem_join, sem_agg) that are the reference for the proposed Substrait semantic relations. See the [semantic operators tutorial](./semantic_operators_tutorial.md) for details on how these operators map to Substrait plans.



