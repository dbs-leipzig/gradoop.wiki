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

In General, aggregation operators are used to combine *N* values into a single one.  
In the case of Gradoop, they are used to reduce some kind of information that is contained in a graph down to a single value.  
The aggregate operator is implemented as `aggregation()` function for the `LogicalGraph` class.  
It takes an aggregate function as an input and outputs the original graph with the result of the aggregate function as a new property.  
Gradoop provides the following aggregate functions:

Function | Description
---------|------------
`MaxVertexProperty` | Aggregate function returning the maximum of a specified property over all vertices
`MinVertexProperty` | Aggregate function returning the minimum of a specified property over all vertices
`SumEdgeProperty` | Aggregate function returning the sum of a specified property over all edges
`SumVertexProperty` | Aggregate function returning the sum of a specified property over all vertices
`EdgeCount` | Aggregate function returning the edge count of a graph
`VertexCount` | Aggregate function returning the vertex count of a graph
`HasEdgeLabel` | Aggregate and filter function to check presence of an edge label in a graph
`HasVertexLabel` | Aggregate and filter function to check presence of an vertex label in a graph

### Aggregate example

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
Now we could use the aggregate function to get some more insights into the information that is contained in that Graph.  
For example, we could be interested in the sum of all the persons ages:

```java
// Given the graph g1 from quickstart, we can aggregate the age values and output the result
SumVertexProperty sumPropertyAge = new SumVertexProperty("age");
LogicalGraph sumOfPropertyAge = g1.aggregate(sumPropertyAge);

sumOfPropertyAge.writeTo(sink);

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

tbd.