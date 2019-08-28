In the extended property graph model (EPGM), a database consists of multiple property graphs which are called logical graphs. These graphs describe application-specific subsets of vertices and edges, i.e. a vertex or an edge can be contained in multiple logical graphs. Additionally, not only vertices and edges but also logical graphs have a type label and can have different properties.

Data Model elements (logical graphs, vertices and edges) have a unique identifier, a single label (e.g. User) and a number of key-value properties (e.g. name = Alice). There is no schema involved, meaning each element can have an arbitrary number of properties even if they have the same label.

This is an example of an EPGM graph collection with two logical graphs. Each logical graph has an id, a single label _Community_, and a property _interest_. The vertex with id _3_ and label _Person_ is part of both logical graphs.
[[/images/epgm-example.png|An example of an EPGM graph]]