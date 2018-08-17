The Store API offers a way to define predicates at the DataSources of the supported Store instances. The predicates, containing id, label and property filters, will be executed directly at the distributed store system which results in a smaller amount of data transferred to Gradoop. In this chapter providing predicates for the `HBaseDataSource` will be explained as usage example. Obviously, they can be adapted to other stores.

### Store support / current implementation state
Predicate | Accumulo | HBase
--- | --- | ---
Id | [x] | [x]
LabelIn | [x] | [x]
LabelReg | [x] | [x]
PropertyEquals | [x] | [x]
PropertyReg | [x] | [x]
PropertyLargerThan | [x] | [x]

**Example usage**
```java
DataSource dataSource = new HBaseDataSource(store, config);

dataSource = dataSource.applyEdgePredicate(
  // fromAll() => No ID filter
  Query.elements().fromAll() 
    // WHERE edge.label LIKE '^has.*$' OR edge.since < 2015
    .where(HBaseFilters.<Edge>labelReg(Pattern.compile("^has.*"))
      .or(HBaseFilters.<Edge>propLargerThan("since", 2015, true).negate())));

dataSource = dataSource.applyVertexPredicate(
  // fromAll() => No ID filter
  Query.elements().fromAll()
    // WHERE vertex.label = 'Person' AND
    //       (vertex.name = 'Meier' OR vertex.name = 'Mueller')
    .where(HBaseFilters.<Vertex>labelIn("Person")
      .and(HBaseFilters.<Vertex>propEquals("name", "Meier")
        .or(HBaseFilters.<Vertex>propEquals("name", "Mueller"));

LogicalGraph g = dataSource.getLogicalGraph();
```