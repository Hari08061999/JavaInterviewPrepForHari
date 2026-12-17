# System Design Questions (consolidated from prep folder)

157 unique questions from the system-design guides and posts in this folder. Items ending "[derived from guide heading]" are not explicit questions in the source; they were phrased from a chapter or topic heading in a guide. The number in brackets is how many source files raised it. No answers.

## Fundamentals (Client-Server, DNS, CDN) (7)

1. What is a CDN and how does it reduce latency? [derived from guide heading]
2. What is the difference between a forward proxy and a reverse proxy? [derived from guide heading]
3. TCP vs UDP: what are the differences and when would you use each? [derived from guide heading]
4. What is client-server architecture? [derived from guide heading]
5. What is client-server architecture and how do HTTP methods fit in? [derived from guide heading]
6. What is DNS and how does DNS resolution work? [derived from guide heading]
7. What is a CDN and how does it work? [derived from guide heading]

## Scaling & Load Balancing (9)

1. Difference between vertical and horizontal scaling? [2]
2. What is scalability and how does a system adapt to a growing load? [derived from guide heading]
3. What does a load balancer do and how do the algorithms (round robin, weighted round robin, least connections, least response time, IP hash) differ? [derived from guide heading]
4. Vertical vs horizontal scaling: what are the trade-offs? [derived from guide heading]
5. Stateful vs stateless design: what are the trade-offs? [derived from guide heading]
6. How do you address scalability and performance concerns in a system design? [derived from guide heading]
7. What is load balancing and what are the common load balancing algorithms? [derived from guide heading]
8. Why does scaling services sometimes increase latency instead of reducing it?
9. How would you handle 1 million concurrent users?

## Caching (4)

1. What are the caching strategies (read-through, write-through, write-back, cache-aside) and eviction policies (LRU, LFU, FIFO, TTL)? [derived from guide heading]
2. Read-through vs write-through cache: what are the trade-offs? [derived from guide heading]
3. What is caching and how do cache hits, misses and eviction policies work? [derived from guide heading]
4. What is caching strategy for read-heavy systems?

## Databases (SQL/NoSQL, Sharding, Replication) (10)

1. SQL vs NoSQL: how do you choose? [derived from guide heading] [2]
2. What types of databases exist (relational, NoSQL, in-memory, graph, time series, spatial) and how do you choose between them? [derived from guide heading]
3. What is a database index and how does it speed up queries? [derived from guide heading]
4. What is database sharding and how does it help scale a database? [derived from guide heading]
5. Normalization vs denormalization: what are the trade-offs? [derived from guide heading]
6. How do you model data and choose the right storage when designing a database for a system? [derived from guide heading]
7. What causes database connection pool exhaustion in microservices?
8. How does connection pooling work in HikariCP?
9. How do you optimize slow SQL queries from Java?
10. How would you shard a database that has hit its scaling limit?

## Messaging & Async (7)

1. What is a message queue and why is it used for asynchronous communication? [derived from guide heading]
2. Synchronous vs asynchronous processing: what are the trade-offs? [derived from guide heading]
3. Batch vs stream processing: what are the trade-offs? [derived from guide heading]
4. What is event-driven architecture and how does it scale? [derived from guide heading]
5. What are message queues and when would you use them? [derived from guide heading]
6. How do async calls sometimes make performance worse?
7. How does async + non-blocking IO improve throughput?

## Distributed Systems Theory (CAP, Consistency) (20)

1. What is CAP theorem and what trade-offs does it force? [derived from guide heading] [2]
2. What is consistent hashing and why does it minimise data reassignment when nodes change? [derived from guide heading]
3. What are consensus algorithms and how do Paxos and Raft work? [derived from guide heading]
4. What is the gossip protocol and how does it propagate information? [derived from guide heading]
5. Strong vs eventual consistency: what are the trade-offs? [derived from guide heading]
6. What is Remote Procedure Call (RPC) and how do gRPC, Thrift and RMI compare? [derived from guide heading]
7. What are consistency models in distributed systems? [derived from guide heading]
8. How do distributed databases like Cassandra, MongoDB and HBase differ? [derived from guide heading]
9. What is Zookeeper and how is it used for distributed coordination? [derived from guide heading]
10. What are consensus algorithms such as Paxos and Raft? [derived from guide heading]
11. How do you implement distributed locks with Zookeeper or Redis? [derived from guide heading]
12. What are failover mechanisms and how do you design for failover? [derived from guide heading]
13. How do you design an alerting system? [derived from guide heading]
14. How is SSL/TLS encryption used between services? [derived from guide heading]
15. What are in-memory data grids (Hazelcast, Infinispan) and when would you use one? [derived from guide heading]
16. What is the Akka actor model and how does it help with concurrency? [derived from guide heading]
17. What are event sourcing and CQRS? [derived from guide heading]
18. What are Apache Spark and Apache Flink used for in large-scale data processing? [derived from guide heading]
19. How does GraphQL compare to REST for inter-service communication? [derived from guide heading]
20. How do you tune the JVM for distributed systems? [derived from guide heading]

## API & Microservices Design (10)

1. What is service discovery and what role does a service registry play? [derived from guide heading]
2. REST vs RPC: how do they differ and when would you use each? [derived from guide heading]
3. Long polling vs WebSockets: what are the trade-offs? [derived from guide heading]
4. What is microservices architecture and what are its benefits? [derived from guide heading]
5. How do you design APIs and choose communication protocols (HTTPS, WebSockets, gRPC, AMQP, MQTT)? [derived from guide heading]
6. What are microservices and how do they compare to a monolith? [derived from guide heading]
7. Why do APIs behave differently behind an API Gateway?
8. Why is sharing a database across microservices risky?
9. What design mistake causes most real-world microservice failures?
10. How do you design idempotent REST APIs?

## Reliability, Observability & Performance (32)

1. What is availability, how is it calculated, and what do availability tiers mean? [derived from guide heading]
2. What is the difference between latency and throughput? [derived from guide heading]
3. What is rate limiting and how do token bucket, leaky bucket, fixed window, sliding window log and sliding window counter compare? [derived from guide heading]
4. What are heartbeats in a distributed system and why are they used? [derived from guide heading]
5. What is a checksum and how does it verify data integrity? [derived from guide heading]
6. How do you address reliability concerns (single points of failure, redundancy, circuit breakers, retries with exponential backoff, monitoring)? [derived from guide heading]
7. How does Java thread management impact Spring Boot microservices under load?
8. Why do services work fine individually but fail when deployed together?
9. How can blocking code inside a Spring Boot app affect the entire system?
10. What happens when thread pools are misconfigured in microservices?
11. Why do retries without backoff cause cascading failures?
12. How does JVM GC behavior affect microservice response time?
13. How do timeouts between services impact overall system stability?
14. How do you trace a request across Java Spring Boot microservices?
15. What happens when one microservice becomes slow but not down?
16. Why do scheduled jobs impact API latency?
17. How do configuration mismatches break production deployments?
18. What causes memory leaks in long-running Spring Boot services?
19. How do you ensure graceful shutdown without losing requests?
20. How do you identify performance bottlenecks in a Spring Boot application?
21. What JVM tuning parameters have you used in production?
22. How does Garbage Collection impact latency?
23. How to reduce API response time below 100ms?
24. How to prevent thread starvation in high-load apps?
25. How to implement rate limiting and throttling?
26. How to handle backpressure in microservices?
27. What metrics do you monitor for JVM and APIs?
28. What happens if two microservices share the same database connection pool?
29. What is idempotency in concurrent systems?
30. How do you ensure exactly-once execution?
31. What is backpressure and how do you handle it?
32. How do you prevent the thundering herd problem?

## Design-a-System Problems (URL Shortener etc.) (49)

1. Design a URL Shortener like TinyURL
2. Design a Chat Application like Whatsapp
3. Design a social media platform like Instagram
4. Design a video streaming service like YouTube
5. Design an E-commerce Platform like Amazon
6. Design a Ride-Sharing Service like Uber
7. Design a File Storage Service like Google Drive
8. Design a Web Crawler
9. Design a Notification System
10. Design a Logging and Monitoring System
11. Design a URL Shortener (key generation, collisions, caching, sharding) [derived from guide heading]
12. Design an Image Hosting Service (object storage, CDN, dedupe, resizing) [derived from guide heading]
13. Design a Social Platform like Facebook (posts, timelines, denormalised storage, sharding) [derived from guide heading]
14. Design a News Feed System (push vs pull, fanout, ranking, pagination) [derived from guide heading]
15. Design a Rate Limiter (token bucket, Redis, TTL) [derived from guide heading]
16. Design a Log Aggregation Pipeline (Kafka, partitions, ELK, real-time search) [derived from guide heading]
17. Design a Voting or Likes System (idempotency, counters, fraud control) [derived from guide heading]
18. Design a Trending Topics system (count-min sketch, sliding windows, ranking) [derived from guide heading]
19. Design a Distributed Object Store like S3 (replication, durability, consistency models) [derived from guide heading]
20. Design a Distributed File System like GFS/HDFS (chunking, master metadata, fault tolerance) [derived from guide heading]
21. Design a Key-Value Store like DynamoDB/Cassandra (partitioning, consistent hashing, tuneable consistency) [derived from guide heading]
22. Design a Search Index Storage like Elasticsearch (shards, replicas, inverted index) [derived from guide heading]
23. Design a Time-Series Database (compression, retention policies, high-throughput writes) [derived from guide heading]
24. Design a Blogging Platform (data modelling, feed generation, permissions) [derived from guide heading]
25. Design a Simple Photo App like OnePic (media storage, user-generated content, timelines) [derived from guide heading]
26. Design a Photo Tagging system (graph relationships, metadata indexing) [derived from guide heading]
27. Design a Hashtag Service (ingestion, indexing, trending queries) [derived from guide heading]
28. Design a User Affinity system (collaborative filtering, scoring) [derived from guide heading]
29. Design a Dictionary or Autocomplete service (trie, prefix search) [derived from guide heading]
30. Design a Text Search Engine (tokenisation, inverted index) [derived from guide heading]
31. Design a SQL-backed Message Queue (durability, ordering, retries) [derived from guide heading]
32. Design a Distributed Task Scheduler (scheduling, retries, idempotency, workers) [derived from guide heading]
33. Design a Recent Searches Service (LRU cache, per-user isolation) [derived from guide heading]
34. Design a Video Processing Pipeline (batch vs streaming, transcoding) [derived from guide heading]
35. Design an Airline Check-in System (concurrency, seat allocation, timed locks) [derived from guide heading]
36. Design a Remote File Sync service (delta sync, versioning, conflict resolution) [derived from guide heading]
37. Design a Live Commentary Feed (event streaming, low latency) [derived from guide heading]
38. Design a Who's Near Me Service (geo-sharding, frequent location updates) [derived from guide heading]
39. Design an Online Ticket Booking system (locking, reservations, payments) [derived from guide heading]
40. Design an E-Commerce System (carts, orders, catalog, consistency) [derived from guide heading]
41. Design a Real-Time Messaging App (queueing, read receipts, scaling chat infra) [derived from guide heading]
42. Design a fraud detection system for financial transactions
43. Design a data warehouse for an online retailer
44. Design a news aggregator
45. Design a payment processing system that handles 1M+ transactions per day
46. Design a notification system (email, SMS and push)
47. How would you handle high concurrency in a ticket booking system?
48. Design a configuration management system with dynamic updates without restart
49. Design an e-commerce checkout system

## Other (9)

1. What is a Bloom filter and where would you use it? [derived from guide heading]
2. What is serverless architecture and when is it a good fit? [derived from guide heading]
3. What is peer-to-peer architecture and how does it differ from client-server? [derived from guide heading]
4. How would you structure a system design interview answer (clarify requirements, capacity estimation, high-level design, database design, API design, deep dive, key concerns)? [derived from guide heading]
5. How do you clarify functional and non-functional requirements at the start of a system design problem? [derived from guide heading]
6. How do you do capacity estimation for a system (users, requests per second, storage, cache memory, bandwidth)? [derived from guide heading]
7. What are the key tips to keep in mind in a system design interview? [derived from guide heading]
8. Why do apps behave differently in Docker compared to local?
9. What is High-Level Design (HLD) vs Low-Level Design (LLD)?
