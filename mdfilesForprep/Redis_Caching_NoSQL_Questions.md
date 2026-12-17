# Redis, Caching & NoSQL Questions (Spring Boot context)

29 questions moved out of Spring_SpringBoot_Questions.md: Spring Cache, Redis, MongoDB/NoSQL and general caching strategy. Some Redis questions had been misfiled under Kafka/Messaging and are now here. The number in brackets is how many sources raised the question. Grouping is keyword-based. No answers.

## Spring Cache Abstraction & Annotations (6)

1. Explain @Scheduled, @Async, @EnableCaching and @CacheEvict.
2. Explain caching in Spring Boot using @EnableCaching, @Cacheable and @CacheEvict.
3. What does @EnableCaching do?
4. How do @Cacheable and @CacheEvict work (key, unless conditions)?
5. What is the difference between @Cacheable and @CacheEvict?
6. What does @CacheEvict do?

## Redis (12)

1. How do you build multi-level caching (Caffeine L1 + Redis L2) with CacheManager and @EnableCaching in Spring Boot?
2. How do you implement caching in Java microservices (Spring Cache, @EnableCaching, @Cacheable, Redis/Ehcache)?
3. How would you ensure that the Redis cache is updated only after a database transaction is successfully committed? [2]
4. What is caching? Redis vs DB caching?
5. Which Redis version are you using?
6. How do you use Redis with Spring Boot for caching? What are common pitfalls and how do you avoid them?
7. How would you configure a Redis client in a Spring Boot application?
8. How did you implement caching in your system (GemFire, Redis)?
9. Caching strategy (Redis) - where to use?
10. Redis usage in production?
11. Explain Caching Mechanisms (Redis, Memcached, Ehcache).
12. How do you implement distributed caching (Redis, Hazelcast) in a Spring app?

## MongoDB & NoSQL (2)

1. How to use Spring Boot with external services like Redis or MongoDB?
2. Redis caching with MongoDB in Spring Boot - how is it implemented?

## Caching Strategies, Eviction & Consistency (8)

1. What to cache & which entity to cache? [2]
2. Cache improved speed but caused inconsistent data. Why? [2]
3. What is context caching?
4. What is a caching strategy for read-heavy systems?
5. How have you implemented caching in your project?
6. Cache design approach?
7. Cache eviction strategies?
8. Cache consistency problems?

## Cache Troubleshooting & Production Scenarios (1)

1. How do you prevent a cache stampede in a Spring Boot application?
