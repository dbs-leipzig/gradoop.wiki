Gradoop provides a collection of classes wrapping Flink&trade; Gellys library methods for analyzing graphs. Thereby it is possible, to apply those methods to Gradoops extended property graph model. This section gives an overview of the implemented algorithms and their application.

| Graph Analyzing Algorithms | 
|------------|
| [Clustering Coefficient](#Clustering-Coefficient) |
| [Hyperlink-Induced Topic Search](#HITS) |
| [Label Propagation](#Label-Propagation) |
| [PageRank](#PageRank) |
| [Single Source Shortest Path](#SSSP) |
| [Vertex Degrees](#Vertex-Degrees) |
| [Weakly Connected Components](#WCC) |

***

## <a name="Clustering-Coefficient"></a>Clustering Coefficient

This algorithm computes the clustering coefficient as a measure of the degree to which vertices in a graph tend to build highly connected cluster. It is provided for both, directed and undirected graphs and computes 3 values, which are:

clustering coefficient | description
---|---
*local* | Measures the connectivity of a single vertex regarding the connections between all of his neighbors. Its value is between 0.0 and 1.0, where 0.0 is assigned when there are no connections between the neighbors and 1.0 if all neighbors are fully connected with each other.
*average* | This is the mean over all local values.
*global* | Measures the connectivity of the graph itself by computing the ratio from closed triplets (triangles) to all triplets, open and closed ones. Its value is between 0.0 and 1.0, where 0.0 is assigned if there aren't any closed triplets and 1.0 if all triplets are closed.

The values for the local coefficient are written to the corresponding vertices as property. The values for the average and global coefficient are written to the graph head as property.

The application for a directed graph works as followed:
```java
// graph with 3 fully connected vertices
String graphString = "graph[" +
      "/* fully connected clique */" +
      "(v0 {id:0, value:\"A\"})" +
      "(v1 {id:1, value:\"B\"})" +
      "(v2 {id:2, value:\"C\"})" +
      "(v0)-[e0]->(v1)" +
      "(v1)-[e1]->(v0)" +
      "(v0)-[e2]->(v2)" +
      "(v2)-[e3]->(v0)" +
      "(v1)-[e4]->(v2)" +
      "(v2)-[e5]->(v1)" +
      "]";

// apply the algorithm
LogicalGraph graph = getLoaderFromString(graphString).getLogicalGraphByVariable("graph");
LogicalGraph resultGraph = graph.callForGraph(new GellyClusteringCoefficientDirected());

// read the coefficient values
List<Vertex> vertices = resultGraph.getVertices().collect();
GraphHead head = resultGraph.getGraphHead().collect().get(0);
for (Vertex v : vertices) {
    System.out.println(v.getPropertyValue("id").toString() + ": " + 
                       v.getPropertyValue(ClusteringCoefficientBase.PROPERTY_KEY_LOCAL).toString());
}
System.out.println("average: " + head.getPropertyValue(ClusteringCoefficientBase.PROPERTY_KEY_AVERAGE).toString());
System.out.println("global: " + head.getPropertyValue(ClusteringCoefficientBase.PROPERTY_KEY_GLOBAL).toString());
    
/* this will print
0: 1.0
1: 1.0
2: 1.0
average: 1.0
global: 1.0
*/
```

***

## <a name="HITS"></a>Hyperlink-Induced Topic Search

***

## <a name="Label-Propagation"></a>Label Propagation

***

## <a name="PageRank"></a>PageRank

***

## <a name="SSSP"></a>Single Source Shortest Path

***

## <a name="Vertex-Degrees"></a>Vertex Degrees

***

## <a name="WCC"></a>Weakly Connected Components