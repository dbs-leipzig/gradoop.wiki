This section provides an overview of auxiliary operators, which operate on a single [`GraphCollection`][graphcollection] or [`LogicalGraph`][logicalgraph].

| Auxiliary Operators |
| --- |
| [Apply](#Apply) |
| [Reduce](#Reduce) |
| [Call](#Call) |
***

## <a name="Apply"></a>Apply

Applies a given unary graph to graph operator (e.g. aggregate) on each logical graph a graph collection.

Method | Expects | Returns
---|---|---
apply | ApplicableUnaryGraphToGraphOperator | [`GraphCollection`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java) with resulting logical graphs.

Provided unary graph to graph operators:

Operator | Description
---|---
[`ApplyAggregation`][applyaggregation] | Takes a collection of logical graphs and user defined aggregate functions as input. The aggregate functions are applied on each logical graph contained in the collection and the aggregate is stored as additional properties at the graphs.
[`ApplySubgraph`][applysubgraph] | Uses a vertex filter function and an edge filter function to create a subgraph from a given [`LogicalGraph`][logicalgraph].
[`ApplyTransformation`][applytransformation] | Applies a given graph transformation function on on all logical graphs in a graph collection.

## <a name="Reduce"></a>Reduce

Transforms a graph collection into a logical graph by applying a binary graph to graph operator pairwise on the elements of the collection.

Method | Expects | Returns
---|---|---
reduce | ReducibleBinaryGraphToGraphOperator | [`LogicalGraph`][logicalgraph]

Provided reducible graph to graph operators:

Operator | Description
---|---
[`ReduceCombination`][reducecombination] | Creates a new logical graph by unifying the vertex and edge sets of all graphs contained in the given collection.
[`ReduceExclusion`][reduceexclusion] | Creates a new logical graph that contains only vertices and edges that are contained in the starting graph but not in any other graph that is part of the given collection.
[`ReduceOverlap`][reduceoverlap] | Creates a new logical graph containing the overlapping vertex and edge sets of the graphs contained in the given collection. Vertex and edge equality is based on their respective identifiers.

## <a name="Call"></a>Call

Method | Expects | Returns
---|---|---
callForCollection | UnaryCollectionToCollectionOperator | Resulting [`GraphCollection`][graphcollection] of given operator.
callForCollection | Binary collection to collection operator and second input collection ([`GraphCollection`][graphcollection]) for operator. | Resulting [`GraphCollection`][graphcollection] of given operator.
callForGraph | UnaryCollectionToGraphOperator | Resulting [`LogicalGraph`][logicalgraph] of given operator.

[graphcollection]: https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/GraphCollection.java
[applyaggregation]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/aggregation/ApplyAggregation.java
[logicalgraph]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/epgm/LogicalGraph.java
[applysubgraph]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/subgraph/ApplySubgraph.java
[applytransformation]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/transformation/ApplyTransformation.java
[reducecombination]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/combination/ReduceCombination.java
[reduceexclusion]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/exclusion/ReduceExclusion.java
[reduceoverlap]: https://github.com/dbs-leipzig/gradoop/blob/develop/gradoop-flink/src/main/java/org/gradoop/flink/model/impl/operators/overlap/ReduceOverlap.java