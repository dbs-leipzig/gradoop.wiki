This section provides an overview of unary graph collection operators, which operate on a single [`GraphCollection`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java) and return a subset or transformation of the input collection.

| Unary Graph Collection Operators |
| --- |
| [Selection](#Selection) |
| [Matching](#Matching) |
| [Limit](#Limit) |
| [Distinct](#Distinct) |
***

## <a name="Selection"></a>Selection

Given a collection, the select operator filters all contained graphs based on their associated graph head and return a collection
with logical graphs that fulfill the predicate.

Method | Expects | Returns
---|---|---
select | Predicate function (`FilterFunction<GraphHead>`) for a graph head | [`GraphCollection`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java) which contains all logical graphs that fulfill the predicate.

Frequently used [filter expressions](https://github.com/dbs-leipzig/gradoop/wiki/Filter-Expressions) are predefined in Gradoop. Make sure to check, if the filter is applicable for graph heads (G).

### Selection example

Consider the [Social Network example graph](https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-common/src/test/resources/data/gdl/social_network.gdl), which contains multiple logical graphs with different relations.
This example takes a single graph collection and selects a subset of logical graphs that fulfill the predicate function.  
In order to select all graphs that contain edges labeled 'hasMember', we would do the following:

1. aggregate the property `hasEdgeLabel_hasMember` for each graph in the collection
1. use the select method to retrieve graphs for which the newly set property is `true`

```java
FlinkAsciiGraphLoader loader = getSocialNetworkLoader();
GraphCollection collection = loader.getGraphCollectionByVariables("g0", "g1", "g2", "g3");

// create aggregation and filter function
HasEdgeLabel hasLabelHasMember = new HasEdgeLabel("hasMember");

// apply aggregation with aggregation function
collection = collection.apply(new ApplyAggregation<>(hasLabelHasMember));

// select graphs with filter function
GraphCollection result = collection.select(hasLabelHasMember);

```

The graph collection `result` now contains the logical graph `g3:Forum`, since it is the only one which contains edges labeled 'hasMember'. Or to be more precise: it is the only one with a property 'hasEdgeLabel_hasMember' that is set to true after we applied the aggregation.


## <a name="Matching"></a>Matching

The `match` operator matches a given pattern on the [`GraphCollection`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java). The method can behave in two different ways:

1. Return the input `GraphCollection` with a new property `contains pattern` set in the graph heads
2. Return a new collection consistent of the constructed embeddings

Method | Expects | Returns
---|---|---
match | <ul><li>GDL conformant construction pattern</li><li> Pattern matching algorithm (such as [DepthSearchMatching](https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/matching/transactional/algorithm/DepthSearchMatching.java))</li><li>Boolean `returnEmbeddings` to indicate whether embeddings should be returned as new collection (`true`) or collection should be returned with new properties (`false`)</li></ul> | A graph collection containing either the embeddings or the input graphs with a new property `contains pattern`.

### Matching example

In this example we will explain both ways the `match` method can behave when applied to a [`GraphCollection`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java). The question, which pattern matching algorithm to apply to a given graph cannot be discussed here. For this example, we are going to use the [DepthSearchMatching](https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/matching/transactional/algorithm/DepthSearchMatching.java) algorithm. Consider the [Social Network example graph](https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-common/src/test/resources/data/gdl/social_network.gdl). If we wanted to know, which of the graphs contained in the collection embed a pattern such as `(v0)-[:hasModerator]->(v1)`, we would do the following:

```java
FlinkAsciiGraphLoader loader = getSocialNetworkLoader();
GraphCollection collection = loader.getGraphCollectionByVariables("g0", "g1", "g2", "g3");

// define match pattern
String pattern = "(v0)-[:hasModerator]->(v1)";

GraphCollection containsPatternCollection = collection.query(pattern, new DepthSearchMatching(), false);
GraphCollection containsEmbeddingsCollection = collection.query(pattern, new DepthSearchMatching(), true);

```

Calling `print()` on the resulting graph collections would give us the following output (simplified):
<table>
<tr>
<td>
  containsPatternCollection
</td>
<td>
  <pre lang="java">
g0:Community {contains pattern:false,interest:"Hadoop",vertexCount:3}[ . . . ]
g1:Forum {contains pattern:true}[ . . . ]
g2:Community {contains pattern:false,interest:"Graphs",vertexCount:4}[ . . . 
g3:Community {contains pattern:false,interest:"Databases",vertexCount:3}[ . . . ]
  </pre>
</td>
</tr>
<tr>
<td>
  containsEmbeddingsCollection
</td>
<td>
  <pre lang="java">
g0: {}[
  // vertices
  (v0:Forum {title:"Graph Processing"})
  (v1:Person {gender:"m",city:"Dresden",name:"Dave",age:40})
  // edges
  (v0)-[e0:hasModerator{since:2013}]->(v1)
]
  </pre>
</td>
</tr>
</table>

## <a name="Limit"></a>Limit

Given a collection, the limit operator return the first _n_ arbitrary logical graphs contained in that collection.

Method | Expects | Returns
---|---|---
limit | Positive integer `limit` which defines the number  of graphs to return from the collection | Subset of the graph collection

### Limit example

Using the limit operator is fairly straight forward. We define some limit _n_ of graphs that are being returned by the method.
If _n_ is greater or equal than the total amount of graphs contained in the initial collection, then every graph will be contained in the resulting [`GraphCollection`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java). Using the [Social Network example graph](https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-common/src/test/resources/data/gdl/social_network.gdl), one could apply the limit operator as follows:

```java
FlinkAsciiGraphLoader loader = getSocialNetworkLoader();
GraphCollection collection = loader.getGraphCollectionByVariables("g0", "g1", "g2", "g3");

// define some limit
int limit = 2;

// apply limit
GraphCollection result = collection.limit(limit);

```

The resulting graph collection `result` contains the first two arbitrary logical graphs, which are `g0` and `g1`.

## <a name="Distinct"></a>Distinct

Given a graph collection, the distinct operators return a distinct collection of logical graphs.
Because graph equality can be based on the graph id or graph isomorphism, there exist two implementations.

Method | Returns
---|---
distinctById | Distinct [`GraphCollection`][graphcollection]
distinctByIsomorphism | Distinct [`GraphCollection`][graphcollection]

[graphcollection]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/epgm/GraphCollection.java