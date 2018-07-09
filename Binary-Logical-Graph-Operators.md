This section provides an overview of binary graph operators, which consume two graphs as input.

| Binary Logical Graph Operators | 
|------------|
| [Combination](#Combination) |
| [Overlap](#Overlap) |
| [Exclusion](#Exclusion) |
| [Equality](#Equality) |
| [VertexFusion](#VertexFusion) |
***

## <a name="Combination"></a>Combination

tbd.

***

## <a name="Overlap"></a>Overlap

Given two graphs, the overlap operator extracts their common vertices and edges resulting in a new [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java). 
It is implemented by the `overlap()` function of the `LogicalGraph`. The overlap function takes a `LogicalGraph` as its input and outputs a new 
`LogicalGraph` consisting of the common elements in both graphs. 

### Overlap example

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
We use the overlap function to retrieve the common elements in both graphs.

```java
    LogicalGraph n1 = loader.getLogicalGraphByVariable("g1");
    LogicalGraph n2 = loader.getLogicalGraphByVariable("g2");
    LogicalGraph overlap = n2.overlap(n1);
```
The resulting graph looks as follows: 

<img src="https://raw.githubusercontent.com/wiki/dbs-leipzig/gradoop/images/overlap-result.png" alt="overlap graph" height="125">


The overlap graph contains all the common elements of both graphs. There are no common vertices in g1 and g2, hence there are no vertices in the overlap graph.

***


## <a name="Exclusion"></a>Exclusion

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
We use the overlap function to retrieve the common elements in both graphs.

```java
    LogicalGraph n1 = loader.getLogicalGraphByVariable("g1");
    LogicalGraph n2 = loader.getLogicalGraphByVariable("g2");
    LogicalGraph overlap = n2.overlap(n1);
```
The resulting graph looks as follows: 

<img src="https://raw.githubusercontent.com/wiki/dbs-leipzig/gradoop/images/overlap-result.png" alt="overlap graph" height="125">


The overlap graph contains all the common elements of both graphs. There are no common vertices in g1 and g2, hence there are no vertices in the overlap graph.

***

## <a name="Equality"></a>Equality

tbd.

***

## <a name="VertexFusion"></a>VertexFusion

tbd.