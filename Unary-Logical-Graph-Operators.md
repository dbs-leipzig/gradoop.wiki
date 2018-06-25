This section provides an overview of unary graph to graph operators, which consume one graph as input.

| Unary Logical Graph Operators | 
|------------|
| [Aggregation](#Aggregation) |
| [Matching](#Matching) |
| [Transformation](#Transformation) |
| [Grouping](#Grouping) |
| [Subgraph](#Subgraph) |

***

## <a name="Aggregation"></a>Aggregation

In general, aggregation operators are used to combine *N* values into a single one.
In the case of Gradoop, they are used to reduce some kind of information that is contained in a graph down to a single value.
The aggregate operator is implemented as `aggregate()` function for the [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java) class.
It takes an aggregate function as an input and outputs the original graph with the result of the aggregate function as a new property. Most aggregate functions require a string denoting the name of the property or label they are being applied to. In the following, they shall be referred to as `[propertyName]` or `[labelName]`.
Gradoop provides the following aggregate functions:

Function | Description | Returns
---------|-------------|---------
[`MaxVertexProperty`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/max/MaxVertexProperty.java) | Aggregate function computing the maximum of a specified property over all vertices | `LogicalGraph` with the aggregated property `max_[propertyName]: [value]`
[`MinVertexProperty`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/min/MinVertexProperty.java) | Aggregate function computing the minimum of a specified property over all vertices. | `LogicalGraph` with the aggregated property `min_[propertyName]: [value]`
[`MaxEdgeProperty`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/max/MaxEdgeProperty.java) | Aggregate function computing the maximum of a specified property over all edges | `LogicalGraph` with the aggregated property `max_[propertyName]: [value]`
[`MinEdgeProperty`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/min/MinEdgeProperty.java) | Aggregate function computing the minimum of a specified property over all edges | `LogicalGraph` with the aggregated property `min_[propertyName]: [value]`
[`SumEdgeProperty`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/sum/SumEdgeProperty.java) | Aggregate function calculates the sum of a specified property over all edges | `LogicalGraph` with the aggregated property `sum_[propertyName]: [value]` 
[`SumVertexProperty`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/sum/SumVertexProperty.java) | Aggregate function calculates the sum of a specified property over all vertices | `LogicalGraph` with the aggregated property `sum_[propertyName]: [value]`
[`EdgeCount`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/count/EdgeCount.java) | Aggregate function computing the edge count of a graph | `LogicalGraph` with the aggregated property `edgeCount: [integer]`
[`VertexCount`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/count/VertexCount.java) | Aggregate function computing the vertex count of a graph | `LogicalGraph` with the aggregated property `vertexCount: [integer]`
[`HasEdgeLabel`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/containment/HasEdgeLabel.java) | Aggregate and filter function to check presence of an edge label in a graph | `LogicalGraph` with the aggregated property `hasEdgeLabel_[labelName]: [bool]`
[`HasVertexLabel`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/functions/containment/HasVertexLabel.java) | Aggregate and filter function to check presence of an vertex label in a graph | `LogicalGraph` with the aggregated property `hasVertexLabel_[labelName]: [bool]`

### Aggregate example

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
Now we could use the aggregate function to get some more insights into the information that is contained in that graph.  
For example, we could be interested in the mean age of all persons.  
To achieve that we would
1. extract a sub-graph containing only the vertices labeled "Person"
2. aggregate the sum of all the persons ages
3. perform a graph head transformation to add the quotient of the summed up ages and the total amount of persons to the graph head

```java
// Given the graph n1 from quickstart, we can aggregate the age values and output the result
SumVertexProperty sumPropertyAge = new SumVertexProperty("age");
LogicalGraph meanAgeAggregation =
  n1
    .subgraph(v -> v.getLabel().equals("Person"), e -> true)
    .aggregate(sumPropertyAge)
    .aggregate(new VertexCount())
    .transformGraphHead(new TransformationFunction<GraphHead>() {
      @Override
      public GraphHead apply(GraphHead graphHead, GraphHead el1) {
        int sumAge = graphHead.getPropertyValue("sum_age").getInt();
        Long numPerson = graphHead.getPropertyValue("vertexCount").getLong();
        graphHead.setProperty("meanAge", (double) sumAge / numPerson);
        return graphHead;
      }
    });
```
The resulting graph should have the following structure:
```java
n1:graph { meanAge: 30.8, vertexCount: 5, sum_age: 154, } [
  (p1:Person {name: \"Bob\", age: 24})-[:friendsWith]->(p2:Person{name: \"Alice\", age: 30})-[:friendsWith]->(p1)
  (p2)-[:friendsWith]->(p3:Person {name: \"Jacob\", age: 27})-[:friendsWith]->(p2)
  (p3)-[:friendsWith]->(p4:Person{name: \"Marc\", age: 40})-[:friendsWith]->(p3)
  (p4)-[:friendsWith]->(p5:Person{name: \"Sara\", age: 33})-[:friendsWith]->(p4)
]
```

***

## <a name="Matching"></a>Matching

tbd.

***

## <a name="Transformation"></a>Transformation

tbd.

***

## <a name="Grouping"></a>Grouping

tbd.

***

## <a name="Subgraph"></a>Subgraph

A subgraph is a logical graph which contains only vertices and edges that fulfill a given vertex and/or edge predicate. The associated operators are implemented as functions that can be called on a [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java) instance.

There are five different execution strategies that can be applied to the `.subgraph()` operator:

Strategy | Description 
---------|-------------
`Subgraph.Strategy.BOTH` | Applies both filter functions on the input vertex and edge data set. This is the standard strategy of the `.subgraph()` function. Note, that this operator does not verify the consistency of the resulting graph.
`Subgraph.Strategy.BOTH_VERIFIED` | Applies both filter functions on the input vertex and edge data set. In addition, this strategy verifies the consistency of the output graph.
`Subgraph.Strategy.VERTEX_INDUCED` | Only applies the vertex filter function and adds the incident edges connecting those vertices via a join. This strategy is applied by the `.vertexInducedSubgraph()` function.
`Subgraph.Strategy.EDGE_INDUCED` | Only applies the edge filter function and computes the connecting vertices. This strategy is applied by the `.edgeInducedSubgraph()` function.
`Subgraph.Strategy.EDGE_INDUCED_PROJECT_FIRST` | Only applies the edge filter function and computes the resulting vertices via: `DISTINCT((π_source(E) U π_target(E))) \|><\| V`

### Subgraph example

The following code shows examples of the different subgraph functions:

```java
// Apply vertex and edge filter to the given graph n1 from quickstart
LogicalGraph subgraph = n1
    .subgraph(
        v -> v.getLabel().equals("Person") || v.getLabel().equals("Company"), 
        e -> e.getLabel().equals("worksAt")
    );

// Apply vertex and edge filter with verifying the consistency (no "Company" vertices included)
LogicalGraph verifiedSubgraph = n1
    .subgraph(
        v -> v.getLabel().equals("Person") || v.getLabel().equals("Company"), 
        e -> e.getLabel().equals("friendsWith"),
        Subgraph.Strategy.BOTH_VERIFIED
    );

// Apply only a vertex filter function
LogicalGraph vertexInduced = n1
    .vertexInducedSubgraph(v -> v.hasProperty("age"));

// Apply only a edge filter function
LogicalGraph edgeInduced = n1
    .edgeInducedSubgraph(e -> e.getLabel().equals("worksAt"));
```