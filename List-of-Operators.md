### Graph operators

The EPGM provides operators for both single logical graphs as well as collections 
of logical graphs; operators may also return single graphs or graph collections. 
The following tables contains an overview (GC = Graph Collection, G = Logical Graph).

#### [Unary logical graph operators](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators) (one graph as input):

| Operator                      | Output   | Output description                                                                 | Impl   |
| :---------------------------- | :------- | :--------------------------------------------------------------------------------- | :----: |
| [Aggregation](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#Aggregation)                   | G        | Graph with result of an aggregate function as a new property                       | Yes    |
| [CAPF](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#CAPF)                        | GC       | Graphs that match a given Cypher graph pattern                                     | Yes    |
| [Query](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#GDL)                         | GC       | Graphs that match a given Cypher-based GDL graph pattern                           | Yes    |
| [Transformation](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#transformation)                | G        | Graph with transformed (graph, vertex, edge) data                                  | Yes    |
| [Grouping](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#grouping)                      | G        | Structural condense of the input graph                                             | Yes    |
| [RollUp](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#group-by-rollup)                        | GC       | Graphs representing structural condense of the input graph according to SQL RollUp | Yes    |
| [Subgraph](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#subgraph)                      | G        | Subgraph that fulfils given vertex and edge predicates                             | Yes    |
| Cloning                       | G        | Creates a copy of a logical graph                                                  | Yes    |
| [Sampling](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#sampling)                      | G        | Create samplings of logical graphs (e.g PageRank-Sampling)                         | Yes    |
| [Split](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Logical-Graph-Operators#split)                      | GC        | Splits a logical graph into a graph collection                        | Yes    |
| [AverageClusteringCoefficient](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#clustering-coefficient)  | G        | Calculates the average local clustering coefficient                                | Yes    |
| AverageDegree                 | G        | Calculates the average degree of a logical graph                                   | Yes    |
| GraphDensity                  | G        | Calculates the density of a logical graph                                          | Yes    |
| [ClusteringCoefficient](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#clustering-coefficient)         | G        | Calculates the local/ global clustering coefficient                                | Yes    |
| [WeaklyConnectedComponents](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#weakly-connected-components)     | G/GC     | Calculates or annotates weakly connected components using Flink&reg; Gelly         | Yes    |
| [HITS](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#hyperlink-induced-topic-search-hits)                          | G        | Operator wrapping Flink&reg; Gelly's Hyperlink-Induced Topic Search                | Yes    |
| [LabelPropagation](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#label-propagation)              | G        | Operator executing label propagation integrated in Flink&reg; Gelly                | Yes    |
| [PageRank](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#pagerank)                      | G        | Operator wrapping PageRank integrated in Flink&reg; Gelly                          | Yes    |
| [RandomJump](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#random-jump)                    | G        | Performs RandomJump, using VertexCentricIteration Flink&reg; Gelly                 | Yes    |
| [SingleSourceShortestPaths](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#single-source-shortest-path)     | G        | Operator wrapping SingleSourceShortestPaths integrated in Flink&reg; Gelly         | Yes    |
| [TriangleCounting](https://github.com/dbs-leipzig/gradoop/wiki/Graph-Analyzing-Algorithms#triangle-counting)              | G        | Operator wrapping TriangleCounting integrated in Flink&reg; Gelly                  | Yes    |
| DistinctVertexDegrees         | G        | Operator VertexDegrees calculation integrated in Flink&reg; Gelly                  | Yes    |
| Verify                        | G        | Removes dangling edges                                                       | Yes    |
| VerifyGraphContainment        | G        | Removes graph ids different from this graphs id                          | Yes    |



#### [Binary logical graph operators](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Logical-Graph-Operators) (two graphs as input):

| Operator        | Output          | Output description                                                       | Impl   |
| :-------------- | :-------------- | :----------------------------------------------------------------------- | :----: |
| [Combination](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Logical-Graph-Operators#combination)     | G               | Graph with vertices and edges from both input graphs                     | Yes    |
| [Overlap](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Logical-Graph-Operators#overlap)         | G               | Graph with vertices and edges that exist in both input graphs            | Yes    |
| [Exclusion](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Logical-Graph-Operators#exclusion)       | G               | Graph with vertices and edges that exist only in the first graph         | Yes    |
| [Equality](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Logical-Graph-Operators#equality)        | {true, false}   | Compare graphs in terms of identity or equality of contained elements    | Yes    |
| [VertexFusion](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Logical-Graph-Operators#vertexfusion)    | G               | The second graph is fused to a single vertex within the first graph      | Yes    |

#### [Unary graph collection operators](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Graph-Collection-Operators) (one collection as input):

| Operator        | Output    | Output description                                                    | Impl   |
| :-------------- | :-------- | :-------------------------------------------------------------------- | :----: |
| [Cypher](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Graph-Collection-Operators#matching)          | GC       | Graphs that match a given Cypher graph pattern                         | Yes    |
| [Query](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Graph-Collection-Operators#matching)           | GC       | Graphs that match a given Cypher-based GDL graph pattern               | Yes    |
| [Selection](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Graph-Collection-Operators#selection)      | GC       | Filter graphs based on their attached data (i.e. label, properties)    | Yes    |
| [Distinct](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Graph-Collection-Operators#distinct)        | GC       | Collection with no duplicate graphs                                    | Yes    |
| SortBy                                                                                                   | GC       | Collection sorted by values of a given property key                    | No     |
| TransactionalFSM                                                                                         | GC       | Collection of frequent subgraphs | Yes    |
| [Limit](https://github.com/dbs-leipzig/gradoop/wiki/Unary-Graph-Collection-Operators#limit)              | GC       | The first n arbitrary elements of the input collection                 | Yes    |
| VerifyCollection                                                                                         | GC       | Graphs with dangling edges removed                                     | Yes    |
| VerifyGraphsContainment                                                                                  | GC       | Collection with graph ids from graphs not in the collection removed    | Yes    |

#### [Binary graph collection operators](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Graph-Collection-Operators) (two collections as input):

| Operator        | Output          | Output description                                                           | Impl   |
| :-------------- | :-------------- | :--------------------------------------------------------------------------- | :----: |
| [Union](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Graph-Collection-Operators#union)           | GC              | All graphs from both input collections                                       | Yes    |
| [Intersection](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Graph-Collection-Operators#intersection)    | GC              | Only graphs that exist in both collections                                   | Yes    |
| [Difference](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Graph-Collection-Operators#difference)      | GC              | Only graphs that exist only in the first collection                          | Yes    |
| [Equality](https://github.com/dbs-leipzig/gradoop/wiki/Binary-Graph-Collection-Operators#equality)        | {true, false}   | Compare collections in terms of identity or equality of contained elements   | Yes    |

#### [Auxiliary operators](https://github.com/dbs-leipzig/gradoop/wiki/Auxiliary-Operators):

| Operator        | In     | Out    | Output description                                                        | Impl   |
| :-------------- | :----- | :----- | :------------------------------------------------------------------------ | :----: |
| [Apply](https://github.com/dbs-leipzig/gradoop/wiki/Auxiliary-Operators#apply)           | GC     | GC     | Applies unary operator (e.g. aggregate) on each graph in the collection   | Yes    |
| [Reduce](https://github.com/dbs-leipzig/gradoop/wiki/Auxiliary-Operators#reduce)          | GC     | G      | Reduces collection to single graph using binary operator (e.g. combine)   | Yes    |
| [Call](https://github.com/dbs-leipzig/gradoop/wiki/Auxiliary-Operators#call)            | GC/G   | GC/G   | Applies external algorithm on graph or graph collection                   | Yes    |

#### [Data Integration Operators](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators):

| Operator                      | Output   | Output description                                                                 | Impl   |
| :---------------------------- | :------- | :--------------------------------------------------------------------------------- | :----: |
| [VertexToEdge](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators#VertexToEdge)                  | G        | Converts all vertices of a given label into edges | Yes    |
| [EdgeToVertex](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators#EdgeToVertex)                  | G        | Converts all edges of a given label into vertices | Yes    |
| [ConnectNeighbors](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators#ConnectNeighbors)              | G        | Connects neighbors of specific vertices with newly created edges | Yes    |
| [VertexDeduplication](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators#VertexDeduplication)           | G        | Deletes duplicates of vertices | Yes    |
| [ExtractPropertyFromVertex](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators#ExtractPropertyFromVertex)     | G        | Extracts properties to newly created vertices | Yes    |
| [PropagatePropertyToNeighbor](https://github.com/dbs-leipzig/gradoop/wiki/Data-Integration-Operators#PropagatePropertyToNeighbor)   | G        | Operator to copy properties to neighbored vertices | Yes    |
