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

### Selection example

Consider the [Social Network example graph](https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-common/src/test/resources/data/gdl/social_network.gdl), which contains multiple logical graphs with different relations.
This example takes a single graph collection and selects a subset of logical graphs that fulfill the predicate function.  
In order to select all graphs that contain edges labeled 'hasMember', we would do the following:

1. aggregate the property `hasEdgeLabel_hasMember` for each graph in the collection
1. use the select method to retrieve graphs for which the newly set property is `true`

```java
FlinkAsciiGraphLoader loader = getSocialNetworkLoader();
GraphCollection collection = loader.getGraphCollectionByVariables("g0", "g1", "g2", "g3");

// create aggregation function
HasEdgeLabel hasLabelHasMember = new HasEdgeLabel("hasMember");

// apply aggregation
collection = collection.apply(new ApplyAggregation(hasLabelHasMember));

// select graphs
GraphCollection result = collection.select(hasLabelHasMember);

```

The graph collection `result` now contains the logical graph `g3:Forum`, since it is the only one which contains edges labeled 'hasMember'. Or to be more precise: it is the only one with a property 'hasEdgeLabel_hasMember' that is set to true after we applied the aggregation.


## <a name="Matching"></a>Matching
tbd.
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
tbd.