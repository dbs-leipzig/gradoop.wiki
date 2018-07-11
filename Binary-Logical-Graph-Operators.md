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

Given two graphs, the combine operator creates a [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java) that includes the edges and vertices of both graphs. 
It is implemented by the `combine()` function of the `LogicalGraph`. The combine function takes a `LogicalGraph` as its input and outputs a new 
`LogicalGraph` that includes the elements of both graphs.

### Combine example

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
We use the combine function to retrieve all Person older than 30 of both graphs.

```java
// Combine both graphs
LogicalGraph combination = n1.combine(n2)
    // Retrieve the persons that are older than 30
    .subgraph(
            v -> v.getLabel().equals("Person") && v.getPropertyValue("age").getInt() >= 30,
            e -> false
    );
```



***

## <a name="Overlap"></a>Overlap

Given two graphs, the overlap operator extracts their common vertices and edges resulting in a new [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java). 
It is implemented by the `overlap()` function of the `LogicalGraph`. The overlap function takes a `LogicalGraph` as its input and outputs a new 
`LogicalGraph` consisting of the common elements in both graphs. 

### Overlap example

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
We use the overlap function to retrieve the common elements in both graphs.

```java
LogicalGraph overlap = n2.overlap(n1);
```

***

## <a name="Exclusion"></a>Exclusion
Given two graphs a and b, the exclusion operator creates a [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java) that includes the edges and vertices of graph a that do not occur in graph b.
It is implemented by the `exclude()` function of the `LogicalGraph`. The exclude function takes a `LogicalGraph` as its input and outputs a new 
`LogicalGraph` consisting of the elemtents of graph a without the elements of graph b. 

### Exclusion example

Consider the social graph from our [quickstart section](https://github.com/dbs-leipzig/gradoop/wiki/Getting-started).  
We use the exclude function to retrieve all elements from graph n1 that do not occur in n2.

```java
LogicalGraph exlusion = n1.exclude(n2);
```

***

## <a name="Equality"></a>Equality

Given two graphs, the equality operator determines whether they are equal.
The operator is implemented by the [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java). The equal operator takes another `LogicalGraph` as its input and outputs a `DataSet<Boolean>` that contains a single boolean value.

Method | Description
---------|------------
equalsByData | Compares the vertices, edges, graph label and the graph properties of the `LogicalGraphs` for equality.
equalsByElementData | Compares only vertices and edges of the `LogicalGraphs` for equality.
equalsByElementIds | Compares the vertices and edges of the `LogicalGraphs` for equality by using their internal ID. Therefore, 2 graphs may have vertices and edges with the same properties without being equal.

```java
DataSet<Boolean> equal = n1.equals(n2);
```

***

## <a name="VertexFusion"></a>VertexFusion

A vertex fusion searches a [`LogicalGraph`](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/model/api/epgm/LogicalGraph.java) for a specific pattern which is a graph itself.
Every part of the search graph that matches the pattern is fused into a single vertex, and thereafter the resulting `LogicalGraph` is returned.
An empty search graph always results into an empty graph, while an empty pattern graph always returns the whole search graph. The old edges originating from a vertex in the pattern start from the fused vertex and edges that pointed to a vertex in the pattern point to the fused vertex as well. Edges between vertices in the pattern graph, therefore, result in a loop on the fused vertex.

```java
LogicalGraph search = ...
LogicalGraph pattern = ...
VertexFusion f = new VertexFusion();
LogicalGraph fused = f.execute(searchGraph, patternGraph);
```