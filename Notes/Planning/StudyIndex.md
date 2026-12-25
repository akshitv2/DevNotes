---
icon: map
---

# Study Index

<choices>
<choice label="JTL">

| Category | Key Topics | Progress |
|:---------------------------------|:----------------------------------------------------|:--------------------------------------------------------|
| **Java Internals & Performance** | JVM Architecture (JIT, Classloaders) | [Notes](../Java/Overview.md#8-java-memory-management-jvm-internals) |
| | Garbage Collection tuning (G1GC, ZGC, Shenandoah) | [Notes](../Java/Overview.md#8-java-memory-management-jvm-internals) |
| | Memory Management (Heap vs. Non-Heap, Stack) | [Notes](../Java/Overview.md#8-java-memory-management-jvm-internals) |
| | Java Flight Recorder (JFR) | [Notes](../Java/Overview.md#8-java-memory-management-jvm-internals) |
| **Concurrency & Parallelism** | Virtual Threads (Project Loom) | [Notes](../Java/Overview.md#5-virtual-threads-project-loom-java-21) |
| | Structured Concurrency | [Notes](../Java/Concurrency.md) |
| | Memory Barriers | |
| | Fork/Join Framework | |
| | Atomic Variables | |
| | Deadlock/Livelock mitigation | |
| **Spring Ecosystem** | Spring Boot 3.x | <pill green>Expert</pill> |
| | Spring Cloud (Gateway, Config) | |
| | Spring Security (OAuth2, OIDC, JWT) | |
| | AOP Patterns | |
| | Reactive Programming (Project Reactor/WebFlux) | |
| **System Design & Architecture** | Microservices Patterns (Saga, CQRS, Event Sourcing) | <pill purple>Architect</pill> |
| | API Gateway | |
| | Service Mesh (Istio) | |
| | Scalability (Vertical vs. Horizontal) | |
| | CAP Theorem | |
| | High Availability | |
| **Cloud Native & DevOps** | Kubernetes (Pods, Sidecars, Operators) | <pill blue>Advanced</pill> |
| | Docker/Containerization | |
| | CI/CD Pipelines (Jenkins, GitHub Actions) | |
| | Infrastructure as Code (Terraform, Pulumi) | |
| **Data Persistence** | Distributed Caching (Redis, Hazelcast) | <pill blue>Advanced</pill> |
| | Database Internals (Indexing, Partitioning) | |
| | Consistency Models (Eventual vs. Strong) | |
| | NoSQL vs. RDBMS trade-offs | |
| **Observability & Reliability** | Distributed Tracing (OpenTelemetry, Jaeger) | <pill blue>Advanced</pill> |
| | SRE Principles (SLIs/SLOs/SLAs) | |
| | Circuit Breakers (Resilience4j) | |
| | Log Aggregation (ELK/EFK Stack) | |
| **Security & Compliance** | OWASP Top 10 | <pill blue>Advanced</pill> |
| | Data Encryption (In-transit & At-rest) | |
| | Secrets Management (Vault) | |
| | Secure Coding Practices | |
| | Zero Trust Architecture | |
| **Leadership & Strategy** | Technical Debt Management | <pill green>Expert</pill> |
| | Mentorship/Coaching | |
| | Code Review Standards | |
| | ADRs (Architecture Decision Records) | |
| | Stakeholder Management | |
| | Agile/Scrum | |
| **Testing & Quality** | Test-Driven Development (TDD) | <pill green>Expert</pill> |
| | Contract Testing (Pact) | |
| | Mutation Testing | |
| | Performance/Load Testing (JMeter, Gatling) | |
| | SonarQube integration | |

<progress segments="Notes linked: 6: green, To do: 30" label="Tracker" />

| # | Topic | Subtopic | # | Subub topic | Status |
|-----|--------------------------------|------------------------------|------|------------------------------------------|----------------------------------------------------------------------|
| 1 | **Architecture and design** | System Design | 1 | Distributed Systems | <pill>To do</pill> |
| | | System Design | 2 | Scalablity | <pill>To do</pill> |
| | | System Design | 3 | Resilience | <pill>To do</pill> |
| | | Microservices | 4 | Microservice Architecture | <pill>To do</pill> |
| | | Microservices | 5 | API Gateways like vinz tyk zuul | <pill>To do</pill> |
| | | Communication | 6 | REST | [Notes](../SystemDesign/CommunicationProtocols.md#rest-representational-state-transfer) |
| | | Communication | 7 | SOAP | [Notes](../SystemDesign/CommunicationProtocols.md#soap-simple-object-access-protocol) |
| | | Communication | 8 | gRPC | [Notes](../SystemDesign/CommunicationProtocols.md#rpc-remote-procedure-call) |
| | | Communication | 9 | eventDrive/Kafka | <pill>To do</pill> |
| | | Communication | 10 | MQ | [Notes](../SystemDesign/CommunicationProtocols.md#message-queues) |
| | | Design | 11 | Design Patterns like singleton | <pill>To do</pill> |
| 2 | **Java** | Java Basics | 1 | Syntax | <pill>To do</pill> |
| | | Java Basics | 2 | JVM Working | [Notes](../Java/Overview.md#8-java-memory-management-jvm-internals) |
| | | Java Basics | 3 | Interpreter vs Compiler | <pill>To do</pill> |
| | | Java Basics | 4 | Collections | <pill>To do</pill> |
| | | Java Basics | 5 | New additions Records, Sealed classes | [Notes](../Java/Overview.md#java-features) |
| | | Concurrency and Threading | 6 | Concurrency | <pill>To do</pill> |
| | | Concurrency and Threading | 8 | Deadlock | <pill>To do</pill> |
| | | Concurrency and Threading | 9 | Race Conditions | <pill>To do</pill> |
| 3 | **Frameworks and Ecosystem** | Springboot | 1 | | <pill>To do</pill> |
| | | Testing | 2 | BDD | <pill>To do</pill> |
| | | Testing | 3 | TDD | <pill>To do</pill> |
| | | Testing | 4 | JUnit, Mockito and TestContainers | <pill>To do</pill> |
| | | Persistence and ORM | 5 | Hibernate/JPA | <pill>To do</pill> |
| | | Persistence and ORM | 6 | DB Transaction management | <pill>To do</pill> |
| 4 | **Cloud & DevOp**s | Containerization | 1 | Docker | <pill>To do</pill> |
| | | Containerization | 2 | Kubernetes | <pill>To do</pill> |
| | | Cloud Platforms | 3 | AWS/GCP/Azure | <pill>To do</pill> |
| | | CI/CD | 4 | Design and Deployment (Jenkins/Gitlab) | <pill>To do</pill> |
| 5 | **Governance** | Static Analysis | 1 | Sonar & Veracode | <pill>To do</pill> |
| | | Performane Profiling | 2 | JProfiler, Gattling | <pill>To do</pill> |
| | | Monitoring & Observability | 3 | ELK Monitoring | <pill>To do</pill> |
| 6 | **Competitive Coding** | | | ELK Monitoring | <pill>To do</pill> |
| 4 | **Certifications** | AWS CP | 1 | | <pill>To do</pill> |
| | | AWS SA | 2 | | <pill>To do</pill> |
| | | TOGAF | 3 | | <pill>To do</pill> |

See also [Topics to study](TopicsToStudy.md).

</choice>
<choice label="SDE">

| Phase | Chapter | Topic | Subtopic | Status |
|--------------|---------|-------------------------------|------------------------------------------------------------------------------|--------|
| | 1.1 | Foundation & Complexity | Master Big O for iterative and recursive solutions | <pill>To do</pill> |
| | | | Memory Management: Static vs. dynamic allocation | <pill>To do</pill> |
| | | | Memory Management: Stack vs. heap | <pill>To do</pill> |
| | 1.2 | Core Data Structures | Arrays & Strings: Two-pointer technique | <pill>To do</pill> |
| | | | Arrays & Strings: Sliding Window | <pill>To do</pill> |
| | | | Arrays & Strings: Kadane’s Algorithm | <pill>To do</pill> |
| | | | Hash Maps/Sets: Frequency counting & fast lookups | <pill>To do</pill> |
| | | | Hash Maps/Sets: Handling collisions | <pill>To do</pill> |
| | | | Linked Lists: Fast/Slow pointers & reversal | <pill>To do</pill> |
| | | | Linked Lists: Cycle detection | <pill>To do</pill> |
| | | | Stacks & Queues: Monotonic stacks (next greater element) | <pill>To do</pill> |
| | | | Stacks & Queues: BFS using Queues | <pill>To do</pill> |
| | 1.3 | Trees & Graphs | Trees: Binary Search Trees (BST) | <pill>To do</pill> |
| | | | Trees: BFS/DFS traversals | <pill>To do</pill> |
| | | | Trees: Lowest Common Ancestor | <pill>To do</pill> |
| | | | Graphs: Representation (Adjacency list) | <pill>To do</pill> |
| | | | Graphs: Dijkstra’s & Topological Sort | <pill>To do</pill> |
| | | | Graphs: Union Find (Disjoint Set) | <pill>To do</pill> |
| | | | Advanced: Tries (Prefix Trees) and Heaps (Priority Queues) | <pill>To do</pill> |
| | 1.4 | Advanced Algorithmic Patterns | Recursion & Backtracking: Subsets & Permutations | <pill>To do</pill> |
| | | | Recursion & Backtracking: N-Queens | <pill>To do</pill> |
| | | | Dynamic Programming: Knapsack & Longest Common Subsequence | <pill>To do</pill> |
| | | | Dynamic Programming: Memoization vs. Tabulation | <pill>To do</pill> |
| | | | Greedy Algorithms: Interval scheduling & Huffman coding | <pill>To do</pill> |
| 1: DSA | 1.1 | Foundations | Big O (Iterative & Recursive), Static vs. Dynamic Allocation, Stack vs. Heap | <pill>To do</pill> |
| | 1.2 | Core Structures | Two-pointer, Sliding Window, Kadane’s Algorithm | <pill>To do</pill> |
| | | | Hash Maps (Frequency, Lookups, Collisions) | <pill>To do</pill> |
| | | | Linked Lists (Fast/Slow pointers, Reversal, Cycle detection) | <pill>To do</pill> |
| | | | Stacks & Queues (Monotonic stacks, BFS) | <pill>To do</pill> |
| | 1.3 | Trees & Graphs | BST, BFS/DFS, Lowest Common Ancestor (LCA) | <pill>To do</pill> |
| | | | Graphs (Adjacency list, Dijkstra’s, Topo Sort, Union Find) | <pill>To do</pill> |
| | | | Advanced: Tries (Prefix Trees) and Heaps (Priority Queues) | <pill>To do</pill> |
| | 1.4 | Adv. Patterns | Recursion & Backtracking (Subsets, Permutations, N-Queens) | <pill>To do</pill> |
| | | | DP (Knapsack, LCS, Memoization vs. Tabulation) | <pill>To do</pill> |
| | | | Greedy Algorithms (Interval scheduling, Huffman coding) | <pill>To do</pill> |
| 2: Design | 2.1 | LLD / OOD | SOLID Principles (S.O.L.I.D.) | <pill>To do</pill> |
| | | | Design Patterns (Singleton, Factory, Strategy, Observer, Decorator) | <pill>To do</pill> |
| | | | LLD Practice: Parking Lot, Elevator, Movie Booking | <pill>To do</pill> |
| | 2.2 | HLD | Load Balancers, Caching (Redis), Sharding, Replication | <pill>To do</pill> |
| | | | Distributed Systems (CAP Theorem, PACELC, Consistency models) | <pill>To do</pill> |
| | | | Microservices (API Gateways, Kafka/RabbitMQ, Service Discovery) | <pill>To do</pill> |
| | | | HLD Practice: URL Shortener, Twitter/X Feed, Real-time Chat | <pill>To do</pill> |
| 3: Core CS | 3.1 | OS | Threads vs. Processes, Deadlocks, Virtual Memory, CPU Scheduling | <pill>To do</pill> |
| | 3.2 | Networking | OSI Model (HTTP/S, TCP/UDP), DNS, TLS/SSL Handshake | <pill>To do</pill> |
| | 3.3 | Databases | SQL vs. NoSQL trade-offs, Indexing (B-Trees), ACID, Transactions | <pill>To do</pill> |
| 4: 2026 Edge | 4.1 | AI & Tools | AI Collaboration (LLMs for Gen, Debugging, Unit Testing) | <pill>To do</pill> |
| | 4.2 | Cloud | Cloud Fundamentals (AWS/Azure/GCP: Serverless, S3, EC2, Lambda) | <pill>To do</pill> |
| | 4.3 | DevEx | CI/CD Pipelines, Docker, Kubernetes basics | <pill>To do</pill> |

</choice>
</choices>
