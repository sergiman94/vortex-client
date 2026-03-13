# Vortex Client

A Java client SDK for interacting with the VortexDB graph database server. It provides a comprehensive set of APIs for schema management, graph operations, Gremlin query execution, graph traversal algorithms, authentication, task management, and more.

## Tech Stack

- **Language**: Java 8
- **Build Tool**: Apache Maven
- **HTTP Client**: JAX-RS (javax.ws.rs) based REST client
- **Testing**: JUnit 4.11
- **Core Dependency**: `vortexdb-common` (shared utilities for version checking, REST client abstractions, etc.)

## Prerequisites

- Java 8 or higher (JDK 1.8+)
- Apache Maven 3.x
- A running VortexDB server instance (API version 0.38 - 0.67)
- The `vortexdb-common` library installed in your local Maven repository

## Setup & Build

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd vortex-client
   ```

2. **Install the common dependency** (if not already available):
   ```bash
   # Build and install vortexdb-common first
   # (it must be available as com.vortex.common:vortexdb-common:1.0-SNAPSHOT)
   ```

3. **Build the project**:
   ```bash
   mvn clean install
   ```

4. **Run tests**:
   ```bash
   mvn test
   ```

## Usage

### Connecting to VortexDB

```java
VortexClient client = VortexClient.builder("http://localhost:8080", "vortex")
                                  .build();
```

With authentication:

```java
VortexClient client = VortexClient.builder("http://localhost:8080", "vortex")
                                  .configUser("username", "password")
                                  .build();
```

### Schema Management

```java
SchemaManager schema = client.schema();

// Create property keys
schema.propertyKey("name").asText().ifNotExist().create();
schema.propertyKey("age").asInt().ifNotExist().create();

// Create vertex labels
schema.vertexLabel("person")
      .properties("name", "age")
      .primaryKeys("name")
      .ifNotExist()
      .create();

// Create edge labels
schema.edgeLabel("knows")
      .sourceLabel("person")
      .targetLabel("person")
      .properties("weight")
      .ifNotExist()
      .create();

// Create indexes
schema.indexLabel("personByAge")
      .onV("person")
      .by("age")
      .range()
      .ifNotExist()
      .create();
```

### Graph Operations

```java
GraphManager graph = client.graph();

// Add vertices
Vertex alice = graph.addVertex(T.label, "person", "name", "Alice", "age", 30);
Vertex bob = graph.addVertex(T.label, "person", "name", "Bob", "age", 25);

// Add edges
Edge edge = graph.addEdge(alice, "knows", bob, "weight", 0.8);

// Query vertices and edges
List<Vertex> vertices = graph.listVertices();
List<Edge> edges = graph.listEdges();
```

### Gremlin Queries

```java
GremlinManager gremlin = client.gremlin();

ResultSet resultSet = gremlin.gremlin("g.V().hasLabel('person').has('age', P.gt(25))").execute();
for (Result result : resultSet) {
    System.out.println(result.getObject());
}
```

### Graph Traversal Algorithms

```java
TraverserManager traverser = client.traverser();

// Shortest path, k-neighbors, k-out, Jaccard similarity,
// personal rank, neighbor rank, and many more traversal algorithms.
```

### Cleanup

```java
client.close();
```

## Project Structure

```
vortex-client/
├── pom.xml                          # Maven project configuration
└── src/
    ├── main/java/com/vortex/client/
    │   ├── driver/                  # Core client driver and manager classes
    │   │   ├── VortexClient.java        # Main entry point
    │   │   ├── VortexClientBuilder.java # Builder for client configuration
    │   │   ├── SchemaManager.java       # Schema CRUD operations
    │   │   ├── GraphManager.java        # Vertex/edge CRUD operations
    │   │   ├── GremlinManager.java      # Gremlin query execution
    │   │   ├── TraverserManager.java    # Graph traversal algorithms
    │   │   ├── AuthManager.java         # Authentication management
    │   │   ├── TaskManager.java         # Async task management
    │   │   ├── JobManager.java          # Job scheduling
    │   │   ├── MetricsManager.java      # Server metrics
    │   │   └── ...
    │   ├── api/                     # REST API endpoint implementations
    │   │   ├── schema/              # Schema APIs (PropertyKey, VertexLabel, EdgeLabel, IndexLabel)
    │   │   ├── graph/               # Graph element APIs (Vertex, Edge)
    │   │   ├── gremlin/             # Gremlin query API
    │   │   ├── traverser/           # Traversal algorithm APIs (shortest path, k-neighbor, etc.)
    │   │   ├── auth/                # Authentication & authorization APIs
    │   │   ├── task/                # Task management API
    │   │   ├── job/                 # Job management API (rebuild, gremlin jobs)
    │   │   ├── metrics/             # Metrics API
    │   │   ├── graphs/              # Graph instance management API
    │   │   ├── version/             # Server version API
    │   │   └── variables/           # Graph variables API
    │   ├── structure/               # Data model classes
    │   │   ├── schema/              # Schema element models (PropertyKey, VertexLabel, etc.)
    │   │   ├── graph/               # Graph element models (Vertex, Edge, Path, etc.)
    │   │   ├── auth/                # Auth models (User, Group, Target, Access, etc.)
    │   │   ├── gremlin/             # Gremlin result models
    │   │   ├── traverser/           # Traverser request/response models
    │   │   └── constant/            # Enums and constants
    │   ├── serializer/              # Custom JSON deserializers
    │   ├── client/                  # Low-level REST client
    │   ├── example/                 # Example usage programs
    │   │   ├── SingleExample.java       # Basic CRUD example
    │   │   ├── BatchExample.java        # Batch operations example
    │   │   └── MovieExample.java        # Movie graph example
    │   ├── exception/               # Custom exception classes
    │   ├── annotation/              # Custom annotations
    │   └── version/                 # Client version info
    └── test/                        # Unit tests
```

## Key Features

- **Schema Management**: Full CRUD for property keys, vertex labels, edge labels, and index labels with a fluent builder API.
- **Graph Operations**: Create, read, update, and delete vertices and edges, including batch operations with configurable update strategies.
- **Gremlin Support**: Execute Gremlin queries against the server and process typed results.
- **Traversal Algorithms**: Built-in support for shortest path, k-neighbor, k-out, Jaccard similarity, personal rank, neighbor rank, fusiform similarity, weighted shortest path, and more.
- **Authentication & Authorization**: User, group, target, and access management with token-based login/logout.
- **Task & Job Management**: Monitor and manage asynchronous tasks and jobs (index rebuilds, Gremlin jobs).
- **Metrics**: Retrieve server performance metrics.
- **HTTPS/TLS Support**: Configurable trust store for secure connections.
- **Pagination**: Support for paginated results on vertex and edge queries.

## Maven Coordinates

```xml
<dependency>
    <groupId>com.vortex.client</groupId>
    <artifactId>vortex-client</artifactId>
    <version>1.0.0</version>
</dependency>
```

## License

See the project repository for license details.
