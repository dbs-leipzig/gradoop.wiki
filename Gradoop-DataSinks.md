This section provides an overview of gradoop specific data sinks.

### DOTDataSink
Writes an EPGM representation into one DOT file. For more information see [the Wikipedia article of DOT](https://en.wikipedia.org/wiki/DOT_(graph_description_language)). The Path can be local (`file://`) or HDFS (`hdfs://`). The format is documented at [DOTFileFormat](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/io/impl/dot/functions/DOTFileFormat.java).

**DOTDataSink example**
```java
LogicalGraph logicalGraph = ...
DataSink dataSink = new DOTDataSink("/path/to/out.dot", true);
dataSink.write(logicalGraph);
```

**Example out.dot**
```
digraph 0
{
   gradoopId1 [label="person",name="Bob",age="20"];
   gradoopId2 [label="person",name="Alice",age="20"];
   gradoopID3;
   gradoopID4;
   gradoopId1->gradoopId2 [label="knows",since="2003"];
   gradoopId2->gradoopId1 [label="knows",since="2003"];
   gradoopId3->gradoopId4;
}
```

### HBaseDataSink
Converts runtime representation of EPGM elements into persistent representations and writes them to HBase.

*To be done.*

### TLFDataSink
Writes an EPGM representation into one TLF file. See [The vertex-transitive TLF-planar graphs](https://doi.org/10.1016/j.disc.2008.07.011) for further details about TLF. Paths can be local (`file://`) or HDFS (`hdfs://`). The exact format is documented in [TLFFileFormat](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/io/impl/tlf/functions/TLFFileFormat.java).

**TLFDataSink example**
```java
DataSource dataSource = ...
DataSink dataSink = new TLFDataSink("/path/to/out.tlf", config);
dataSink.write(dataSource.getGraphCollection(), true);
```

### JSONDataSink
Write an EPGM representation into three separate JSON files: one for vertex declaration, one for edge declaration and one for the graph declaration.Paths can be local (`file://`) or HDFS (`hdfs://`). The exact format is documented in the classes [GraphHeadToJSON](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/io/impl/json/functions/GraphHeadToJSON.java), [VertexToJSON](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/io/impl/json/functions/VertexToJSON.java), [EdgeToJSON](https://github.com/dbs-leipzig/gradoop/blob/master/gradoop-flink/src/main/java/org/gradoop/flink/io/impl/json/functions/EdgeToJSON.java).

**JSONDataSink example**
```java
String graphFile = "/path/to/graphs.json";
String vertexFile = "/path/to/nodes.json";
String edgeFile = "/path/to/edges.json";

DataSink jsonDataSink = new JSONDataSink(graphFile, vertexFile, edgeFile, config);
jsonDataSink.write(dataSource.getGraphCollection(), true);
```

### CSVDataSink
A graph data sink to write the logical graph as CSV files. Paths can be local (`file://`) or HDFS (`hdfs://`).

**JSONDataSink example**
```java
LogicalGraph logicalGraph = ...
DataSink csvDataSink = new CSVDataSink("/path/to/csv/out/", config);
csvDataSink.write(logicalGraph, true);
```
 If a metadata file already exists, it can be reused.

**JSONDataSink example (with existing metadata file)**
```java
LogicalGraph logicalGraph = ...
DataSink csvDataSink = new CSVDataSink("/path/to/csv/out/", "/path/to/metadata.csv" config);
csvDataSink.write(logicalGraph, true);
```
