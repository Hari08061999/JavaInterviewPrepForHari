# Spring & Spring Boot Interview Questions (consolidated from prep folder)

1233 unique questions from the notes in this folder, near-duplicates merged and grouped by topic (and sub-topic for the larger topics). Within each group, questions raised in more source files come first (the number in brackets is how many sources raised it).

Core Java questions are in Core_Java_Questions.md. Answers are not included. Grouping is keyword-based, so a few questions may sit in a neighbouring topic. Scenario-based questions are in Scenario_Based_Questions.md. Redis/caching/NoSQL, AWS and Generative AI questions are in their own files (Redis_Caching_NoSQL_Questions.md, AWS_Cloud_Questions.md, GenAI_AI_Engineering_Questions.md).

## 01 Spring Boot Basics, Auto-Configuration, Starters & Internals (90)

1. What is Spring Boot and why is it used? [15]
2. How does Spring Boot auto-configuration work internally? [9]
3. What happens internally when a Spring Boot application starts? [4]
4. How does @Transactional work internally? [4]
5. Difference between @RestController and @Controller internally? [4]
6. What is the difference between @ComponentScan and @SpringBootApplication? [3]
7. What is the use of @EnableAutoConfiguration? [3]
8. How does Dependency Injection work internally in Spring? [3]
9. Explain the @SpringBootApplication annotation. [2]
10. Explain the role of SpringApplication.run() [2]
11. How does Spring Boot decide which beans to auto-configure? [2]
12. What is the use of spring-boot-starter dependencies? [2]
13. What is CommandLineRunner and when is it used? [2]
14. What happens internally when you use @Transactional? [2]
15. Explain Spring Boot auto-configuration and starters. [2]
16. How can you prevent auto-configuration when a custom bean already exists? [2]
17. Difference between merge() and persist() internally [2]
18. What is Spring Boot and why is it preferred over Spring? [2]
19. What is @SpringBootApplication? [2]
20. What annotations have you used in Spring Boot? [2]
21. What does spring-boot-starter-parent give you, and how do you avoid using it (for example, with a corporate parent POM)?
22. What is @ConditionalOnProperty and how can it bite you in production?
23. How to create a custom Spring Boot Starter?
24. How does component scanning work internally?
25. What is ApplicationRunner and how is it different?
26. What is @EnableWebSecurity annotation?
27. How does service discovery work internally?
28. Explain a Spring MVC and JSP project (Smart Bank project).
29. Difference between @EnableAutoConfiguration and @Import?
30. How does Spring Boot decide which auto-configuration to apply?
31. What happens internally when you add spring-boot-starter-web?
32. How does Spring Boot starter dependency work internally?
33. What happens when you exclude an auto-configuration class?
34. How does Spring Boot detect embedded Tomcat automatically?
35. What is the real use of CommandLineRunner?
36. How does Spring Boot load application.properties internally?
37. What happens internally when you hit a REST endpoint?
38. How does Spring Boot handle request lifecycle internally?
39. How do you configure a stateless JWT/OAuth2 resource server with SecurityFilterChain, @EnableMethodSecurity and a JwtAuthenticationConverter?
40. How does Spring Boot integrate with Actuator internally?
41. Why do we use @Service and @Repository, and what does Spring do differently with them internally?
42. What is Spring Boot DevTools and what does it provide (automatic restart, LiveReload, property defaults)?
43. How does @RequestBody work internally in Spring Boot?
44. Can you walk through the complete Spring MVC flow (from DispatcherServlet to DB)?
45. How do you implement the Factory Method pattern in Spring using @Configuration and @Bean with @Profile / @ConditionalOnProperty?
46. How does Spring use the Proxy pattern internally (@Transactional, @Cacheable, AOP)?
47. What is spring.factories?
48. How to override auto-configured beans?
49. What is @ConditionalOnProperty?
50. What is @ConditionalOnClass?
51. What is @ConditionalOnMissingBean?
52. What is exclude in @SpringBootApplication?
53. What is an embedded server?
54. Which servers does Spring Boot support?
55. What is a starter dependency?
56. What is ApplicationRunner?
57. What is DevTools?
58. What is Spring Security, and how does it work internally?
59. Explain @EnableWebSecurity, @PreAuthorize and @Secured.
60. How do you test Spring Kafka with @EmbeddedKafka and @SpringBootTest?
61. What are Spring Boot starters, why are they used, and can we create custom starters?
62. What are the internal components/files involved in starters and auto-configuration?
63. Explain Spring Boot core annotations: @SpringBootApplication, @EnableAutoConfiguration, @ComponentScan.
64. How does [term missing] work internally, and what are common pitfalls? (Q113)
65. Explain Spring Cloud annotations: @EnableEurekaClient, @FeignClient, @LoadBalanced, @CircuitBreaker, @EnableConfigServer.
66. What are the Spring and Spring Boot basics an interviewee should know (listed as a topic in the academy's syllabus)?
67. What is the use of CommandLineRunner and ApplicationRunner?
68. How does the embedded server (Tomcat) work in Spring Boot?
69. How do you override default auto-configurations?
70. What is the difference between @ComponentScan and @EnableAutoConfiguration?
71. How do you create custom auto-configuration?
72. What are @ConditionalOnProperty and @ConditionalOnClass?
73. What does @SpringBootApplication combine/bootstrap?
74. What does @EnableAsync do?
75. What does @EnableWebSecurity do?
76. When should you use reactive vs traditional Spring MVC?
77. What is relaxed binding in Spring Boot? Give examples that often surprise people.
78. What are the main features and advantages of using Spring Boot for application development?
79. What is the Spring Boot CLI and how is it used to run applications?
80. How do you embed a new server in Spring Boot?
81. What is relaxed binding?
82. How does Spring map kebab-case to camelCase?
83. What is the role of SpringFactoriesLoader?
84. How does Spring Boot manage dependency versions automatically?
85. How does Spring Boot decide server port priority?
86. Write a Spring Boot code with annotations you know (coding on IDE)
87. How do you manage dependencies in a multi-module Spring Boot project?
88. What problems does Spring Boot solve?
89. How to change the server port?
90. Hot reload vs Restart

## 02 Spring Core: IoC, DI, Beans, Scopes, Lifecycle & Stereotype Annotations (93)

1. What is the Spring Bean Lifecycle? [13]
2. What is the difference between @Component, @Service, and @Repository? [10]
3. What is Dependency Injection in Spring Boot? [7]
4. What is the difference between @Primary and @Qualifier? [5]
5. What is the default bean scope in Spring? [4]
6. What is @ComponentScan and what is the use of it? [3]
7. Explain Setter Injection vs Constructor Injection. [3]
8. How do you handle circular dependencies in Spring? [3]
9. What is Component Scanning? [3]
10. What is the role of @ComponentScan in Spring Boot? [2]
11. What is @Value used for? [2]
12. What is Spring? [2]
13. What is Inversion of Control (IoC), and how does Dependency Injection work in Spring? [2]
14. Constructor Injection vs Field Injection. [2]
15. How are beans created and managed in the Spring container? [2]
16. Which annotations are used to create beans in Spring? [2]
17. What is @Autowired? [2]
18. Explain Bean Scopes. [2]
19. What is @Lazy? [2]
20. What is @Component? [2]
21. What is @ConfigurationProperties? [2]
22. What is the role of @Configuration and @Bean? [2]
23. What is @ConfigurationProperties and why is it preferred over @Value?
24. Walk through Spring's SmartLifecycle and lifecycle phases.
25. Explain the Spring bean lifecycle steps (instantiation, DI, Aware interfaces, BeanPostProcessor, init, destroy).
26. What is the purpose of @PostConstruct and @PreDestroy?
27. What is the difference between eager and lazy bean initialization?
28. What happens if two beans have the same name?
29. What is @Qualifier annotation?
30. What is the use of @Value annotation?
31. Explain Spring Core and IoC.
32. What is Dependency Injection and its types?
33. Diff b/w IOC and Dependency Injection.
34. Bean scopes & dependency injection
35. What happens if two beans of same type exist without @Qualifier?
36. Difference between @Configuration class and normal class?
37. What happens when multiple threads access a singleton bean?
38. Thread safety in Spring beans
39. Stereotype Annotations: Difference between @Service vs @Repository. What is "Exception Translation" in @Repository?
40. Always validate with @Valid + Bean Validation: how do you reject bad input at the edge in Spring Boot?
41. Explain IoC, Dependency Injection and Bean Lifecycle
42. Why avoid heavy logic in constructors, and where should heavy initialization go in Spring (@PostConstruct)? How does Spring handle this?
43. What happens if both @Service and @Repository are used on the same class?
44. How do @RestController, @Service, and @Repository differ in terms of the Application Context?
45. Explain the usage of core annotations such as @RestController, @Service, @Repository
46. Why use @ConfigurationProperties over @Value (typed binding, @Validated)?
47. How do you handle data validation in Java microservices (Bean Validation / Hibernate Validator)?
48. Why avoid logic in entity classes (entities as data holders, business logic in @Service)?
49. Which design patterns (Singleton, Factory, Builder, DI) have you implemented in a microservices context?
50. Explain Spring Framework features.
51. Difference between @Component and @Bean?
52. Explain @Autowired, @Qualifier and @Primary and how they resolve ambiguity when multiple beans exist.
53. Explain @Component, @Service, @Repository (with exception translation), @Controller and @RestController and their roles in layered architecture.
54. Explain @Configuration, @Bean, @Value and @ConfigurationProperties.
55. How is the Singleton pattern realised in Spring (default bean scope, ApplicationContext), and what are the pitfalls of static state?
56. How does the Prototype pattern map to @Scope("prototype") beans, and what happens when a prototype bean is injected into a singleton?
57. How is the Decorator pattern applied in Spring (e.g. a @Primary wrapper bean for logging/caching/metrics)?
58. How is the Strategy pattern implemented in Spring by injecting a Map<String, Strategy> of beans?
59. Difference between @Value and @ConfigurationProperties?
60. Entity lifecycle states?
61. How do you create topics and partitions in Spring Boot using a NewTopic bean?
62. What is the difference between @Primary and [term missing]?
63. What is the difference between @Component, [term missing], and [term missing] in Spring?
64. What happens if you don't use @Autowired in Spring?
65. How do you perform constructor injection without @Autowired?
66. Can we use @Autowired for constructor-based dependency injection?
67. Can Spring create a bean for an abstract class?
68. What happens if @Service is missing? Can @Component replace @Service, @Repository, or @RestController?
69. @Lazy annotation
70. @Component annotation
71. Explain Core Dependency Injection annotations: @Component, @Service, @Repository, @Controller, @RestController, @Autowired, @Qualifier, @Primary, @Value.
72. Explain Configuration and Bean annotations: @Configuration, @Bean, @Import, @Lazy, @Scope, @PropertySource.
73. Explain about Bean Scope?
74. What is the IoC container in Spring?
75. What does @Configuration do?
76. What does @Bean do?
77. If both @Qualifier and @Primary are used, which one takes precedence?
78. What is the difference between @Autowired and @Qualifier?
79. What is the difference between @Autowired, @Inject, and @Resource?
80. What is the purpose of @Component, and what is its scope?
81. What does @Component do as a generic stereotype?
82. What does @Service do?
83. Can you inject a prototype bean into a singleton? How?
84. What are the scopes in Spring?
85. What is the difference between Prototype and Request scope?
86. Can Spring manage non-Spring objects?
87. Why do we use Spring?
88. Explain the Spring crash-course fundamentals (Spring Core).
89. How does autowiring work in Spring?
90. Why does Spring prefer interfaces and proxies?
91. Explain autowiring internals
92. Was Spring used in your project?
93. Spring Core Modules?

## 03 Spring AOP & Proxies (11)

1. AOP in Spring. [2]
2. Other fault-tolerance aspects (Retry, Timeout, Bulkhead, Fallback) [2]
3. AOP Not Working - your aspect is not triggering. What could be wrong?
4. Proxy in Spring.
5. What are the @Transactional pitfalls (self-invocation bypassing the proxy, readOnly=true as a hint, propagation levels)?
6. Explain @Transactional as a use of the Proxy pattern/AOP.
7. What is AOP and how is it implemented in Spring Boot?
8. Explain @Before, @After, @Around, @AfterReturning, and @AfterThrowing advices.
9. What is a Pointcut and how do you define it?
10. What is a JoinPoint and what data can it provide?
11. How do you create custom annotations and intercept them using AOP?

##  REST APIs, Spring MVC, Validation & Exception Handling (203)

### 04 Exception Handling (31)

1. How do you implement global exception handling in Spring Boot? [10]
2. How do you handle exceptions in Spring Boot? [7]
3. What is @ControllerAdvice? [3]
4. Difference between @ExceptionHandler and @ControllerAdvice [3]
5. How do you handle exception handling in REST controllers in Spring Boot? [3]
6. Which exception handler is used (@ExceptionHandler, @ControllerAdvice)? [2]
7. @ControllerAdvice and @RestControllerAdvice? [2]
8. Exception handling in REST APIs [2]
9. What is @RestControllerAdvice? [2]
10. How do you handle 404 errors in Spring Boot? [2]
11. How to customize validation error responses?
12. What is @ResponseStatus in WebFlux?
13. What is exception handling, and what is a Controller Advisor?
14. How does Spring Boot handle exception translation?
15. How do you handle exceptions globally in REST APIs?
16. How do you write exception handling classes?
17. What are best practices for exception handling in Spring Boot microservices (@ControllerAdvice, @ExceptionHandler)?
18. How do you implement @ControllerAdvice and @ExceptionHandler for centralized error handling?
19. What causes LazyInitializationException?
20. What is the difference between ErrorHandlingDeserializer and application-level error handling?
21. Explain @RequestMapping, @GetMapping, @PostMapping, @PutMapping, @DeleteMapping, @RequestBody, @PathVariable, @RequestParam and @ResponseStatus.
22. Exception handling in Spring Boot & custom exceptions
23. Explain exception handling annotations: @ExceptionHandler, @ControllerAdvice, @ResponseStatus.
24. Production exception occurred - what steps will you take?
25. What are HTTP status codes (200, 404, 500) and how are they used in REST?
26. How do you write a global exception handler in Spring Boot?
27. What does @ExceptionHandler do?
28. You are getting a LazyInitializationException in production but not in tests. Why, and how do you fix it?
29. When to use 204 vs 404?
30. What does @ResponseStatus do?
31. How would you ensure that custom error messages are returned to the client while preventing internal or sensitive error details from being exposed? [2]

### 05 Validation (15)

1. How would you implement date validation when a request is received from a client as a request body in a Spring Boot REST API? [2]
2. What happens when validation fails?
3. Explain input validation and sanitization in Spring applications.
4. Create REST APIs with CRUD operations using @Valid, DTOs, and proper HTTP status codes
5. Model class validations: apart from @NotNull and @NotBlank, what other annotations are used?
6. Explain Profiles, Actuator and Validation in Spring Boot
7. Difference between @Valid and @Validated?
8. Explain @Valid, @NotNull, @NotBlank, @Size and @Email.
9. How will you handle validation errors in APIs?
10. Explain validation annotations: @NotBlank, @Email, @Size, @Min, @Max, @Pattern.
11. What does @Valid do?
12. What does @NotNull do?
13. What does @NotBlank do?
14. What does @Size do?
15. What does @Email do?

### 06 WebFlux & Reactive (14)

1. What is Spring WebFlux, and how does it work? How do you use it in a Spring Boot application? [3]
2. Reactive Programming. [2]
3. What is MDC and how does it survive across threads, async, and reactive?
4. How does context propagation work for async/reactive code?
5. What is Spring WebFlux?
6. What are Mono and Flux in Spring WebFlux?
7. Explain Spring WebFlux fundamentals and Project Reactor (Mono, Flux, backpressure, R2DBC).
8. When to use reactive (WebFlux) vs virtual threads in Spring Boot?
9. When would you use async vs reactive programming?
10. Explain when to use WebFlux and reactive microservices.
11. How do you handle backpressure in reactive streams?
12. How do blocking and non-blocking models differ in a Spring Boot service?
13. How can blocking code inside a Spring Boot app affect the entire system?
14. How do you avoid blocking in reactive systems, and how do reactive frameworks avoid blocking?

### 07 Spring MVC Internals (13)

1. Difference between Filter, Interceptor, and Aspect [3]
2. What is a MeterFilter and what production problems does it solve?
3. Explain DispatcherServlet request flow step-by-step?
4. What is HandlerMapping?
5. @RequestBody Internals: How does Spring convert JSON to POJO? (Role of HttpMessageConverters & Jackson ObjectMapper).
6. How does the Chain of Responsibility pattern relate to servlet/Spring filters?
7. What is HttpMessageConverter?
8. What is OncePerRequestFilter?
9. Explain REST and MVC annotations: @RequestMapping, @GetMapping, @PostMapping, @PutMapping, @DeleteMapping, @RequestParam, @PathVariable, @RequestBody, @ResponseBody, @CrossOrigin.
10. What is the difference between pre-auth and post-auth filters?
11. What is HandlerAdapter?
12. How does Spring resolve controller methods?
13. What is ViewResolver?

### 08 Controller Annotations & Request Handling (23)

1. What is @PathVariable? [3]
2. What is @RequestBody? [3]
3. What is ResponseEntity, and why is it used? [2]
4. What is @RestController? [2]
5. Difference between @RequestParam and @PathVariable? [2]
6. @RequestParam vs @RequestBody [2]
7. What is @RequestParam? [2]
8. What are the commonly used Controller layer annotations? [2]
9. What is the use of @RequestBody and @ResponseBody annotations?
10. What is the difference between Path Variable and Request Params?
11. Is it good practice to return a JSON body with ResponseEntity, and why?
12. What are the alternatives to ResponseEntity?
13. Difference between @GetMapping and @PostMapping
14. What is @ResponseBody?
15. How does file upload work in Spring Boot?
16. How does multipart request handling work?
17. What is path variable?
18. What does @Controller do?
19. What is the difference between @RequestMapping and @GetMapping?
20. What is the difference between @PostMapping and @PutMapping?
21. What does @RequestMapping do?
22. What does @GetMapping do?
23. What does @PostMapping do?

### 09 REST API Design, HTTP & Serialization (107)

1. What is API Gateway and why is it required? [10]
2. What are HTTP status code categories? [4]
3. What is the difference between PUT, POST, and PATCH? [4]
4. Explain idempotency for reliable operations in REST APIs. [3]
5. How does API Gateway work in microservices? [3]
6. How do you secure REST APIs? [3]
7. Types of HTTP methods in RESTful APIs [2]
8. REST vs Messaging (Kafka) - when would you choose each? [2]
9. What are the core REST API design principles you follow? [2]
10. How does an API Gateway route incoming client requests to the appropriate backend microservices, and what factors are involved in this routing process? [2]
11. How do you ensure that two APIs can communicate with each other, and in a Spring Boot application, how would you call a third-party REST API reliably? [2]
12. How would you optimize an API taking 4 seconds to respond? [2]
13. What is API versioning? [2]
14. How will you handle versioning in REST APIs? [2]
15. Inter-service communication (REST vs Messaging) [2]
16. Service-to-service communication - REST vs Kafka? [2]
17. What happens if the same PUT or POST request is sent multiple times? [2]
18. Explain RESTful APIs in Java [2]
19. How does Spring Boot support internationalization (i18n)? [2]
20. How do you integrate third-party APIs/data in your project? [2]
21. How to handle large data efficiently? [2]
22. How does Spring Boot expose information to JMX, and when would you use JMX over HTTP actuator?
23. How does http.server.requests get instrumented and what tags does it emit?
24. How do you produce structured (JSON) logs and why?
25. Difference between PUT and PATCH in REST APIs?
26. How to create a simple RESTful API using Spring Boot?
27. How to handle HTTP request methods like GET, POST, PUT, DELETE in Spring Boot?
28. How do you create a CRUD REST API?
29. Can you explain the request flow in a Spring Boot REST API?
30. Explain Modern API Design in Spring Boot - RESTful best practices beyond CRUD.
31. Explain API versioning strategies (URL, header, media type).
32. Explain OpenAPI/Swagger documentation for Spring Boot APIs.
33. Explain GraphQL, gRPC, WebSocket and SSE support alongside Spring Boot REST APIs.
34. How do you test a REST controller in Spring Boot?
35. Explain Spring Boot with Spring Cloud for microservices (API Gateway patterns, service discovery, Resilience4j, distributed tracing).
36. What problems does API Gateway actually solve?
37. API Gateway routes correctly but headers are missing. Why?
38. Explain Modular Monolith architecture with Spring Boot (Personal Finance Tracker).
39. A scheduled background job impacts API performance. How do you isolate it?
40. Explain REST API development in Spring.
41. How do you handle API versioning in microservices?
42. What is an API versioning strategy and why does it matter?
43. API Gateway: Key responsibilities like Routing, Rate Limiting, and Request Aggregation.
44. Explain how Feign clients simplify HTTP communication in microservices. What are the potential pitfalls of using them?
45. Implement a resilient REST API using Resilience4j. Show how to apply circuit breaker, retry, and fallback logic. What configuration options are available?
46. When would you choose gRPC, Spring Kafka, Spring AMQP, GraphQL or sync REST for service communication in Spring Boot?
47. How would you set up structured JSON logging with correlation IDs?
48. Explain how you would decompose a large monolithic e-commerce application into microservices. What role does DDD and bounded context play?
49. Explain the modular monolith architecture used in a Spring Boot + React + PostgreSQL finance app.
50. What is an idempotent API?
51. How do you implement API versioning in Spring Boot microservices?
52. Why shouldn't we serialize entities directly, and how does Jackson JSON serialization differ from Java serialization in REST APIs?
53. How do you implement an API Gateway using Spring Cloud Gateway or Zuul?
54. Explain API Gateway and Service Discovery
55. Async vs Sync: when would you choose Kafka/RabbitMQ over a standard REST call?
56. REST vs Kafka/RabbitMQ in microservices architecture
57. How do you optimize API performance?
58. Explain REST API fundamentals.
59. Write REST API code (Spring Boot controller).
60. How does JSON conversion happen?
61. How do you return proper HTTP status codes?
62. What HTTP status code is returned when access is forbidden?
63. You need to design a REST API for a food delivery app. What endpoints will you create?
64. How do you implement idempotency in REST APIs?
65. API is returning inconsistent data - debugging steps?
66. What is the difference between synchronous REST calls and asynchronous messaging?
67. Why do APIs behave differently behind an API Gateway?
68. Design an API gateway.
69. Securing REST APIs
70. Why do scheduled jobs impact API latency?
71. What is API Gateway and why is it needed?
72. API Gateway concept
73. What problems does microservices architecture solve compared to monoliths?
74. You used Kafka - what problem was Kafka solving that REST calls couldn't?
75. How do you set up Spring Boot + Kafka (spring-kafka dependency and spring.kafka.* properties for bootstrap servers, serializers, group-id, auto-offset-reset, enable-auto-commit)?
76. How do you integrate Avro and Confluent Schema Registry with Spring Boot (serializers, specific.avro.reader, Avro Maven plugin, generated classes)?
77. API is being hit 10k times/sec - how will you scale?
78. How to reduce API response time below 100ms?
79. How will you optimize API throughput?
80. Is it good practice to return a JSON body with [term missing], and why? (Q125)
81. In an incremental database (1000 records today, 1050 tomorrow, 1085 the day after, with previous records repeated and only a few new ones added), which HTTP method would you prefer (PUT, PATCH, or POST) and why?
82. How to version REST APIs?
83. Explain securing microservices via API Gateway.
84. Explain API Gateways (Zuul, NGINX, Spring Cloud Gateway).
85. Explain Monolith vs Microservices - differences and when to choose each.
86. Explain the API Gateway pattern and its benefits.
87. What are common HTTP methods used in REST?
88. What is the process of creating a REST API (with example)?
89. When would you use @Query vs derived queries vs the Criteria API?
90. How do you test REST controllers using MockMvc?
91. How do you mock external REST APIs in tests?
92. How do you implement API Gateway patterns?
93. After deploying to production, your REST APIs are responding in 5+ seconds. What is your debugging approach?
94. How do you version APIs without breaking clients?
95. Explain HATEOAS for self-describing APIs.
96. How will you handle backward compatibility?
97. You need to return large data (1M records). What approach will you use?
98. How to handle breaking changes?
99. How to maintain backward compatibility?
100. Explain integrating third-party APIs.
101. What is the difference between REST and SOAP?
102. What is JSON?
103. What are the different HTTP methods?
104. What is the difference between HTTP and HTTPS?
105. How do you secure a REST API?
106. Write pseudo-code to perform CRUD operations on an Employee using a REST API.
107. How do you design a high-traffic REST API?

## Spring Data JPA, Hibernate & Transactions (135)

### 10 Locking & Concurrent Updates (6)

1. Optimistic vs. Pessimistic locking in JPA: how to choose? [3]
2. How do you handle concurrent updates on the same database row? [2]
3. How does optimistic locking work in JPA? What does the @Version annotation do?
4. What is pessimistic locking? When do you use it?
5. What is @Version?
6. Two users are trying to update the same product simultaneously. How do you handle this?

### 11 Transactions (29)

1. What is @Transactional? [4]
2. @Transactional is present but rollback doesn't happen. Why? [3]
3. Explain the SAGA pattern for distributed transactions in Spring microservices. [3]
4. How do you handle distributed transactions? [2]
5. How would you configure and manage two different databases in a single Spring Boot application, including datasource routing and transaction management? [2]
6. How would you use read/write splitting with @Transactional(readOnly=true) and read replicas, and how does it relate to CQRS?
7. How does the @Transactional annotation work?
8. @Transactional internal working
9. What is the role of @Transactional and its propagation types?
10. How can transactional outbox patterns be used in microservices?
11. If there are 1000+ transactions, does the UI load everything? How is it handled in the backend (pagination)?
12. What happens if you use @Transactional(readOnly = true)?
13. How do you handle transaction management in Hibernate?
14. What are some strategies for managing transactions across multiple microservices in Java?
15. Explain JPA and Hibernate in Spring Boot: mapping entities, @Transactional, lazy vs eager fetching
16. What is the use of Hibernate or JPA in a microservices environment (entity mapping, Spring Data JPA repositories, @Transactional)?
17. How do you test microservices in isolation?
18. Explain transaction propagation levels in Spring.
19. Transaction propagation types?
20. Transaction isolation levels?
21. How will you manage transactions across microservices?
22. After the split, where did the system break first (data consistency, APIs, transactions), and how did you stabilize it?
23. How do you guarantee ordering and exactly-once semantics in Spring Kafka (same key/partition, transaction-id-prefix, @Transactional on send)?
24. Isolation Levels in SQL?
25. Explain JPA and transaction annotations: @Entity, @Table, @Id, @OneToMany, @ManyToOne, @Transactional, @Query.
26. What is @Transactional, and what is the benefit?
27. What are database transactions? What are the ACID properties?
28. What happens when one microservice becomes slow? What are the isolation strategies?
29. How would you ensure atomic balance updates for transfers between accounts in the Spring Boot finance tracker?

### 12 Performance: N+1, Lazy/Eager & Fetching (20)

1. What is the N+1 problem? [8]
2. What is fetch type (Lazy and Eager Loading)? [5]
3. How do you implement pagination in Spring Boot? [4]
4. What is lazy vs eager loading in JPA? When can it lead to performance issues? [2]
5. How would you implement pagination in a Spring Boot application, and what considerations would you keep in mind for performance and scalability? [2]
6. Explain JPA/Hibernate optimization (N+1 problem, lazy loading).
7. What JPA/Hibernate settings (show-sql, open-in-view, default_batch_fetch_size, jdbc.batch_size, order_inserts, order_updates) matter for production, and why?
8. How do @EntityGraph and JOIN FETCH eliminate N+1 queries in Spring Data JPA?
9. How do you use projections for read-heavy queries in Spring Data JPA?
10. When would you use Spring Data JDBC or @QueryHints with HINT_FETCH_SIZE for streaming large result sets?
11. How do you optimize Spring Boot startup (lazy initialization)?
12. How you debugged a slow query
13. Why is FetchType.EAGER dangerous even for small tables?
14. Pagination with JPA?
15. Pagination at DB level - how?
16. Pagination using Pageable & PageRequest.of()?
17. FetchType.LAZY vs FetchType.EAGER?
18. What is the N+1 select problem in JPA? How do you fix it?
19. What are entity graphs and how do they help?
20. How do you handle pagination and sorting in Spring Data JPA?

### 13 Spring Data Repositories & Queries (12)

1. Difference between save() and persist() [3]
2. What is @Repository annotation in Spring Boot? [2]
3. Difference between CrudRepository and JpaRepository [2]
4. When a file is uploaded from a frontend application, how do you read the binary data in a Spring Boot controller, pass it to the service layer, and persist it in the database? [2]
5. save() vs saveOrUpdate() [2]
6. Difference between save() and saveAndFlush()? [2]
7. What is Spring Data repository abstraction?
8. What happens if a query method returns multiple results?
9. JPQL vs Native Query?
10. How does @Query work?
11. What does @Repository do?
12. What is JPQL?

### 14 DataSource, Connection Pool & Migrations (10)

1. How can you configure and use multiple databases in a Spring Boot application? [4]
2. Explain HikariCP connection pooling in Spring Boot. [3]
3. Connection pool gets exhausted under load. What causes this? [2]
4. How does Spring Boot auto-create DataSource?
5. JPA Flow: How does an @Entity map to a SQL table during startup? (Role of Hibernate & DDL generation).
6. How do you tune HikariCP (pool size, connection-timeout, idle-timeout, max-lifetime, leak-detection) in Spring Boot, and what is the pool-size formula?
7. Database connection pool issue - fix?
8. What causes database connection pool exhaustion in microservices?
9. How to call stored procedures in Spring Boot (JDBC/JPA)?
10. Connection pool tuning?

### 15 Entities, Mapping & Relationships (26)

1. What is @GeneratedValue? [3]
2. What is ORM? [2]
3. One to many relationships in JPA? [2]
4. How to define primary and composite key? [2]
5. What is @Entity annotation?
6. Explain the end-to-end flow of how an Entity class becomes a table in the database (JPA, Hibernate, SQL)
7. Explain @OneToMany and @ManyToOne
8. Why does equals() implementation matter for JPA entities?
9. Can Optional be used as a field in JPA entities?
10. Explain @Entity, @Id, @GeneratedValue, @Table and @Column.
11. How do you define relationships between tables in Hibernate?
12. What are the types of relationships in Hibernate?
13. What is @GeneratedValue annotation?
14. What does @PutMapping do?
15. What does @DeleteMapping do?
16. What is an Entity in JPA?
17. What are JPA annotations (@Entity, @Id, @GeneratedValue)?
18. What are JPA relationships (@OneToMany, @ManyToOne, etc.)?
19. What does @Entity do?
20. What does @Id do?
21. What does @Table do?
22. Service A depends on Service B, which depends on Service C, and Service C is down. How do you prevent cascade failures?
23. Why should entities not be exposed directly in APIs?
24. Why are bidirectional relationships risky?
25. What is dirty checking?
26. What does @Column do?

###  16 Hibernate, JPA & ORM Basics (32)

1. What is first-level cache? [6]
2. What is Spring Data JPA? [4]
3. Session management in Spring Boot. [4]
4. Difference between get() and load() [3]
5. What is Hibernate and JPA? [3]
6. What is JPA? [3]
7. How to connect Spring Boot with a database? [2]
8. What is Hibernate? [2]
9. Hibernate caching (1st & 2nd level) [2]
10. How to tune Hibernate caching? [2]
11. Can a Java Spring Boot project connect to two different databases at the same time? [2]
12. How do you avoid health-check stampedes when many replicas probe the same database?
13. How do you handle query parameters in Spring Boot?
14. How does method name query derivation work?
15. When is SQL actually fired?
16. Explain JOOQ for type-safe SQL alongside Spring Data.
17. Duplicate records appear - DB or code issue?
18. How to store customer sensitive data like account information in database?
19. How do you maintain consistency in a database in a microservices architecture?
20. Explain the Spring Data JPA crash-course fundamentals.
21. Why should spring.jpa.open-in-view be set to false?
22. When does Hibernate hit the database vs cache?
23. How do you handle database connection issues?
24. How does auditing work in JPA?
25. Database per service pattern
26. Why is sharing a database across microservices risky?
27. Handling concurrent user sessions
28. session.evict() vs session.clear()?
29. Database is slow - what changes will you do?
30. Explain the Database per service vs shared database trade-off.
31. In Hibernate, what is the difference between get() and load() methods?
32. What is Optional used for in repositories?

## Spring Security, JWT & OAuth (90)

### 17 JWT & Tokens (37)

1. How do you implement JWT authentication in Spring Boot? [5]
2. OAuth2 vs JWT? [5]
3. How does JWT authentication work step by step? [3]
4. Explain the refresh token flow. [3]
5. How to secure microservices (JWT, OAuth2) [3]
6. What is JWT (JSON Web Token) and how does it work with Spring Boot? [2]
7. How would you configure Spring Security to secure endpoints using form-based or token-based authentication? [2]
8. What is the difference between OAuth and JWT? [2]
9. How does token expiration work in authentication systems? [2]
10. Can JWT tokens be invalidated? If yes, how? [2]
11. How do you secure REST APIs using JWT and Spring Security? [2]
12. Explain Spring Security configuration (authentication vs authorization, OAuth 2.0 and OpenID Connect, JWT validation and rotation).
13. Token Replay Attack - how do you prevent it?
14. Explain a Spring Boot REST project secured with Spring Security and JWT (StayEase project).
15. Explain the Spring Security crash course with JWT.
16. How you secured APIs (JWT / OAuth)
17. How do you secure microservices? How do you implement authentication and authorization in microservices? Describe how you would use OAuth2 or JWT in microservices.
18. Why prefer RS256 over HS256 for JWT signing, and how do you rotate signing keys?
19. How do you handle authentication and authorization in Java microservices using OAuth2 and JWT?
20. What is the working principle of JWT?
21. How have you implemented JWT and Role-Based Access Control (RBAC)?
22. Do we need to maintain a session with JWT?
23. What is JWT?
24. JWT workflow
25. Explain JWT implementation in Spring Boot.
26. Explain implementing JWT authentication in Spring Boot with MongoDB.
27. How to validate JWT Token?
28. Token-Based Authentication?
29. JWT Structure (Header, Payload, Signature)?
30. How does JWT work?
31. Explain how JWT works.
32. How do you configure JWT-based security for REST APIs?
33. Explain Authentication and Authorization (OAuth, JWT).
34. What is BasicAuth vs JWT?
35. What is a stateless session? How does JWT help?
36. Users get logged out every 30 minutes despite JWT tokens being valid for 24 hours. What is happening?
37. Token expiration handling?

### 18 OAuth2, SSO & Keycloak (3)

1. OAuth2.
2. OAuth2 basics?
3. What is OAuth2, and when should you use it?

### 19 CORS, CSRF, HTTPS & Security Filter Chain (11)

1. How does CSRF protection work? [2]
2. What is CSRF (Cross-Site Request Forgery) protection in Spring Security?
3. Explain API security headers (CORS, CSP, HSTS) in Spring Security.
4. Explain SQL injection, XSS and CSRF prevention in Spring applications.
5. What is CSRF? Why is it not always needed in REST APIs? How do you configure CORS and HTTPS in a Spring Boot app?
6. What is CSRF?
7. CORS vs CSRF?
8. What is SecurityFilterChain?
9. What is the Security Filter Chain?
10. Configure Spring Security so that only a new custom Actuator endpoint is accessible, other endpoints are blocked, CSRF is disabled, and authentication is required for this endpoint.
11. How do you enable SSL in Spring Boot?

### 20 Authentication, Authorization & RBAC (24)

1. Authentication vs Authorization [3]
2. Explain the Authentication Layer in your project. [3]
3. What is Basic Authentication in Spring Boot? [2]
4. How would you implement user login and authentication in a Spring Boot application? [2]
5. What authentication mechanisms would you consider while designing login functionality? [2]
6. Role-based access control? [2]
7. What is the default username and password when Spring Security is enabled?
8. How can you integrate Spring Boot with LDAP for authentication?
9. How do you handle inter-service authentication?
10. How does Spring Cloud Gateway provide centralized authentication and route-level security? How would you secure routes based on user roles?
11. Describe the role of Spring Security in securing Java microservices
12. How will you manage secrets (DB passwords)?
13. How does authentication work?
14. How does authorization work?
15. Stateless vs Stateful authentication?
16. Stateless vs Stateful authentication - which is better for scalable systems?
17. How does password encoding work?
18. Why is BCrypt preferred for password encoding?
19. Authentication Filter mechanism?
20. How do you implement two-factor authentication (2FA)?
21. What does @PreAuthorize do?
22. How do you secure your Java app using IAM roles?
23. What is UserDetailsService and how do you implement it?
24. What does @Secured do?

### 21 Spring Security Basics & Configuration (15)

1. What is Spring Security? [10]
2. How to configure Spring Security in Spring Boot? [3]
3. What is method-level security in Spring Security? [2]
4. How many ways can we implement security in Spring Boot?
5. How to configure custom login page in Spring Security?
6. How have you used Spring Security in your project?
7. What are some common security concerns when handling inter-service communication?
8. How do you containerize a Spring Boot application with Docker? What are best practices for image size, security, and layers?
9. Explain the Spring Boot microservices optimization checklist (JVM, database, caching, resilience, observability, security, deployment).
10. How do you implement Security in microservices?
11. Spring Security best practices?
12. Other aspects to consider (Security, Caching, Monitoring) for an online shopping application
13. Explain Spring AOP annotations: @Aspect, @Before, @After, @Around (logging, security, monitoring).
14. What are real-world use cases of AOP (logging, auditing, security, caching)?
15. How will you secure your APIs?

## Microservices with Spring Cloud (Gateway, Feign, Resilience4j, Config, Eureka) (133)

### 22 Resilience: Circuit Breaker, Retry, Timeouts & Bulkhead (42)

1. What is Circuit Breaker? [5]
2. What is Circuit Breaker pattern? (Resilience4j) [4]
3. Explain rate limiting and throttling for APIs. [3]
4. What is rate limiting and how do you implement it? [3]
5. What is Rate Limit? [2]
6. If two microservices fail during communication, how do you ensure fault tolerance? [2]
7. Resilience4j. [2]
8. Design a rate limiter that allows a maximum of 5 requests per user per minute. [2]
9. How can you change the default port of a Spring Boot application? [2]
10. Retries between services start causing system overload. Why? [2]
11. Different ways to implement the Circuit Breaker pattern.
12. What is Circuit Breaker and where NOT to use it?
13. Resilience4j vs Hystrix - practical difference?
14. How do you configure Resilience4j circuit breaker, retry (with exponential backoff) and bulkhead, and how do you stack the annotations with a fallback method?
15. How do you configure WebClient with connect, read, write and response timeouts?
16. Rate Limiting design.
17. Explain Circuit Breaker and Feign Client
18. What are the different states of circuit breaker?
19. Explain the Circuit Breaker pattern (including writing code)
20. How do you use Hystrix for implementing the Circuit Breaker pattern in Java?
21. How do you ensure resilience in microservices?
22. How do you configure retry mechanisms?
23. How will you implement circuit breaker?
24. How will you implement retry mechanism?
25. Design a rate limiter system.
26. How rate limiting works?
27. Explain Circuit Breakers and Retry Patterns (Hystrix, Resilience4j).
28. What is the Circuit Breaker pattern, and why is it important in microservices architecture?
29. What is the Half-Open state in the Circuit Breaker pattern, and what does it represent?
30. What is the Circuit Breaker pattern, and why is it critical in distributed systems?
31. Retry mechanism design?
32. How do you implement resilience patterns (Retry, Circuit Breaker, Bulkhead)?
33. What is the Circuit Breaker pattern? What are libraries like Hystrix/Resilience4j?
34. What is the difference between management.endpoints.web.exposure and management.endpoints.enabled-by-default?
35. What is the default package scanning rule in Spring Boot?
36. How do you implement timeouts and retries safely?
37. What is Fault Tolerance?
38. Why do retries without backoff cause cascading failures?
39. How do timeouts between services impact overall system stability?
40. How will you ensure high availability?
41. Timeout handling strategies?
42. What is the Circuit Breaker pattern, and how does Resilience4j prevent cascading failures?

### 23 API Gateway, Service Discovery & Load Balancing (18)

1. How to use Spring Boot with Eureka for service discovery? [5]
2. How does service discovery work (Eureka / Consul)? [2]
3. Load balancing: client vs server side [2]
4. How to implement payment gateway?
5. How do you implement load balancing in Spring Boot with Spring Cloud?
6. Eureka vs Consul vs Kubernetes DNS - differences?
7. Load Balancer.
8. How do you handle service discovery in Java microservices?
9. What is Netflix Eureka and how is it used in Spring Cloud?
10. How do you configure and use Ribbon for client-side load balancing?
11. How do you handle load balancing in a microservices architecture?
12. How will you implement service discovery?
13. What is Eureka and how it works?
14. Explain Load Balancing (NGINX, Kubernetes, Ribbon).
15. Explain load balancing using Spring Cloud LoadBalancer.
16. Why avoid synchronous call chains longer than 2 hops, and how does a BFF help?
17. What are the different types of API gateways used in microservices?
18. What is the Backends for Frontends (BFF) pattern?

### 24 Distributed Transactions & Data Consistency (Saga, CQRS, Outbox) (5)

1. Saga Pattern vs 2PC? [3]
2. Data consistency in microservices [3]
3. Saga pattern - choreography vs orchestration? [2]
4. What is the Saga pattern and where is it used?
5. How do you ensure data consistency across services?

### 25 Config Server & Distributed Configuration (5)

1. Configuration management (Spring Cloud Config) [4]
2. Spring Cloud Config vs Kubernetes ConfigMaps? [3]
3. Config Server. [2]
4. How do you configure Spring Boot with Spring Cloud Config Server?
5. Explain Spring profiles and how to use them properly (application-{profile}.yml, secrets, Spring Cloud Config or environment variables)

### 26 Inter-service Communication: Feign, RestTemplate, WebClient (11)

1. How do microservices communicate with each other? [5]
2. RestTemplate vs WebClient? [2]
3. RestTemplate vs WebClient vs Feign Client [2]
4. How do you secure microservices communication? [2]
5. Feign Client. [2]
6. How do microservices communicate?
7. How do microservices communicate synchronously and asynchronously?
8. How services communicate (Feign vs RestTemplate vs WebClient)
9. What are the benefits of using Feign Client for inter-service communication in Spring Boot?
10. What is RestTemplate? How do you use it?
11. How do you call one service from another in Spring Boot? [2]

### 27 Microservices Architecture & Design (52)

1. Explain Microservices Architecture. [3]
2. What is Spring Boot's support for microservices? [2]
3. What is Spring Cloud and how does it integrate with Spring Boot? [2]
4. How do you deploy microservices using Docker? [2]
5. What are the best practices for securing microservices? [2]
6. Explain the concept of Microservices in your project. [2]
7. What is Spring Cloud?
8. Discuss five important Spring annotations used in microservices development. Explain their purpose, differences, and behavior at runtime.
9. Why is Spring Boot perfect for microservices?
10. How would you structure a real-world Spring Boot microservice project with layered and modular design? Explain how it helps CI/CD and team ownership.
11. How do you ensure that sensitive data is protected when using microservices?
12. Explain the role of Spring Boot in simplifying microservices development
13. How do you manage configuration changes in microservices without redeploying them?
14. How do you handle secret management in a microservices environment?
15. What are some best practices for designing RESTful APIs in microservices?
16. How do you implement microservices in Java (Spring Boot and Spring Cloud)?
17. What frameworks are used for building microservices in Java?
18. How does Spring Boot simplify microservices development?
19. Describe the process of deploying Java microservices using Docker and Kubernetes
20. What microservices did you implement in your project?
21. How to handle backpressure in microservices?
22. Online Shopping Application - microservices overview
23. What design mistake causes most real-world microservice failures?
24. How do you develop a Spring Boot application and design microservices?
25. How does Spring Boot fit into microservices architecture?
26. What happens when a downstream service times out?
27. What is the Orchestrator Pattern, and how have you used it in your application?
28. What is feature toggle?
29. How do you decide service boundaries?
30. Database per service: myth or mandatory?
31. What are the service decomposition strategies?
32. What are the key benefits of microservices?
33. What are the challenges in microservices?
34. What is Zero Trust architecture?
35. What is the difference between choreography and orchestration?
36. How do you design highly available systems?
37. Horizontal vs vertical scaling: real use cases?
38. What is loose coupling?
39. What is the difference between a monolith and microservices?
40. How do you implement distributed locking?
41. What does stateless mean in the context of microservices?
42. What are the principles behind the microservices architecture?
43. What is a service mesh, and when would you use one (Istio, Linkerd)?
44. What is the Strangler Fig pattern?
45. What is the Sidecar pattern in microservices?
46. What are the disadvantages of microservices, and when might they not be the right choice?
47. What is the ideal response time for a banking microservice?
48. How do you refactor tightly coupled services?
49. How do you run and manage multiple versions of a microservice at the same time?
50. What are the pros and cons of data duplication across services?
51. What is Domain-Driven Design (DDD) in microservices?
52. How do you make your microservices resilient and fault-tolerant?

## Kafka, Messaging, Async & Scheduling (170)

### 28 Kafka Fundamentals & Architecture (20)

1. Why Kafka instead of RabbitMQ? [3]
2. Kafka architecture.
3. What is the role of Kafka or RabbitMQ in asynchronous communication for Java microservices?
4. Explain event-driven architecture with Kafka.
5. Explain Apache Kafka for Distributed Streaming.
6. What is Apache Kafka?
7. Why is Kafka called a distributed event streaming platform?
8. What are the core components of Kafka?
9. What is a Kafka topic?
10. What is a Kafka partition?
11. What is an offset?
12. What is a Kafka broker?
13. What is a Kafka cluster?
14. What is a producer?
15. What is a consumer?
16. What is a consumer group?
17. How does Kafka differ from traditional message queues?
18. What are the advantages of Kafka?
19. What are common Kafka use cases?
20. Why is Kafka highly scalable?

### 29 Kafka Topics, Partitions & Ordering (19)

1. How do you maintain message ordering?
2. How does Kafka ensure message ordering and exactly-once delivery?
3. How do Kafka partitions and replication work together?
4. How did you decide the Kafka partitioning strategy, and what would break if it was chosen incorrectly?
5. How will you ensure message ordering?
6. How do partitions work?
7. Why are topics divided into partitions?
8. How does partitioning improve scalability?
9. How does Kafka decide which partition receives a message?
10. What is key-based partitioning?
11. What is round-robin partitioning?
12. What happens when messages have the same key?
13. How is ordering maintained in Kafka?
14. Is ordering guaranteed across partitions?
15. What happens when you increase the partition count?
16. Can increasing partitions affect message ordering?
17. How do you choose the ideal number of partitions?
18. What is partition skew?
19. How do you handle uneven partition distribution?

### 30 Kafka Producer (19)

1. How does a Kafka producer work?
2. What is a ProducerRecord?
3. Is send() synchronous or asynchronous?
4. How do callbacks work in Kafka producers?
5. What is the purpose of retries in a Kafka producer?
6. What happens when producer retries are exhausted?
7. What does acks=0 mean?
8. What does acks=1 mean?
9. What does acks=all mean?
10. Which acknowledgment setting would you use in production?
11. What is linger.ms?
12. What is batch.size?
13. What is compression.type?
14. How can producer throughput be improved?
15. What is producer buffering?
16. What is max.in.flight.requests.per.connection?
17. What is producer idempotency?
18. How do you enable idempotent producers?
19. What problems does idempotency solve?

### 31 nKafka Consumer, Consumer Groups & Rebalancing (23)

1. What happens if a consumer crashes?
2. What is a rebalance storm and how do you prevent it with static group membership?
3. What is a Kafka consumer group and why is it required?
4. What happens in your system if a Kafka consumer crashes mid-processing, and how is data consistency preserved?
5. Consumer lag issue - fix?
6. Rolling deployments cause Kafka rebalances and duplicate inventory deductions - how do you fix this?
7. If a Kafka producer publishes to a topic, how does a consumer consume the data?
8. How does a Kafka consumer read messages?
9. What is the role of the poll() method?
10. How does a consumer group work?
11. How are partitions assigned among consumers?
12. Can multiple consumer groups consume the same message?
13. What is consumer lag?
14. How do you monitor consumer lag?
15. What is max.poll.records?
16. What is max.poll.interval.ms?
17. What is session.timeout.ms?
18. What is heartbeat.interval.ms?
19. What is auto.offset.reset?
20. What is the difference between the earliest and latest offset reset policies?
21. What is a rebalance?
22. What triggers a rebalance?
23. How can rebalances be minimized?

### 32 Offsets, Delivery Guarantees & Exactly-Once (19)

1. Exactly-once processing - how? [2]
2. Handling duplicate Kafka messages
3. How would you implement exactly-once semantics end-to-end in a payment/fund-transfer microservice with Kafka?
4. What is an offset and how are offsets stored?
5. What is offset commit?
6. What is auto offset commit?
7. What is manual offset commit?
8. What is the difference between commitSync() and commitAsync()?
9. What happens if an offset commit fails?
10. What is At-Most-Once delivery?
11. What is At-Least-Once delivery?
12. What is Exactly-Once delivery?
13. Which delivery guarantee is most commonly used?
14. How do you avoid duplicate processing?
15. How do you reprocess old messages?
16. How does Kafka achieve Exactly-Once semantics?
17. What are transactions in Kafka?
18. What is transactional.id?
19. How do transactions help avoid duplicates?

### 33 Kafka Replication & Fault Tolerance (11)

1. What is replication in Kafka?
2. Why is replication important?
3. What is a replication factor?
4. What is a leader partition?
5. What is a follower partition?
6. What is ISR (In-Sync Replicas)?
7. What happens when a broker fails?
8. What happens if the leader broker goes down?
9. How is a new leader elected?
10. What is unclean leader election?
11. What is broker failover?

###  34 Spring Kafka: KafkaTemplate, @KafkaListener, Retry & Dead-Letter Topics (30)

1. How do you ensure in-flight Kafka messages are processed before shutdown?
2. How do you configure a Kafka producer and consumer in Spring Boot?
3. Explain the Kafka crash course and the inventory management project with Kafka integration in Spring Boot.
4. How do you configure Spring Kafka producer (acks, retries, batch-size, linger-ms, compression) and consumer (max-poll-records, auto-offset-reset, manual commit) for production?
5. What is KafkaTemplate in Spring Kafka?
6. What is @KafkaListener?
7. How does KafkaTemplate work?
8. How do you consume messages from multiple topics?
9. How do you implement Dead Letter Topics (DLT)?
10. How do you pause and resume consumers?
11. How do you handle DLT messages that also fail (DLT of a DLT)?
12. How do you integrate Kafka consumers with Spring Boot?
13. What is a dead-letter queue and when should it be used?
14. How do you produce messages with KafkaTemplate in Spring Boot?
15. How do you consume messages with @KafkaListener (multiple topics, headers, batch listening, ConcurrentMessageListenerContainer)?
16. Explain topics, partitions, offsets and consumer groups in Spring Kafka.
17. How are offsets managed in Spring Kafka (auto-commit, manual ack-mode, Acknowledgment)?
18. How do you scale Spring Kafka consumers (concurrency, partitions >= consumer threads, rebalancing, ConsumerRebalanceListener, max.poll.interval.ms)?
19. How do you run Kafka locally (Docker Compose, Schema Registry, Kafdrop) for a Spring Boot app?
20. How do you configure producer reliability in Spring Boot (acks, retries, enable.idempotence)?
21. How do you handle consumer errors with @RetryableTopic, Spring Retry and dead-letter topics (DeadLetterPublishingRecoverer)?
22. Message retry strategies?
23. What is DLQ (Dead Letter Queue)?
24. How do you implement manual acknowledgment?
25. How would you build an automated DLT replay mechanism once the bug is fixed?
26. How do you manage schema evolution in event-driven systems?
27. How do you secure Kafka brokers and topics?
28. How do you configure retry mechanisms in Spring Kafka?
29. How do you handle deserialization exceptions in Spring Kafka?
30. How do you configure concurrency in Kafka listeners?

### 35 RabbitMQ, Messaging Concepts, Idempotency & Event-Driven Design (13)

1. Handling failures & retries without duplication (Idempotency) [2]
2. What is eventual consistency and how do you manage it? [2]
3. What is idempotency?
4. How to configure a message broker in Spring Boot?
5. How do you send and receive messages with RabbitMQ in Spring Boot?
6. Idempotency in APIs
7. What is idempotency in distributed systems?
8. Explain the Saga and Outbox pattern mini-projects in Spring Boot.
9. How to handle data consistency (Saga, Event-driven)?
10. You worked with Spring Batch - why was batch processing required instead of streaming the same data through Kafka?
11. What are idempotent APIs?
12. Explain CQRS and Event Sourcing - when and why.
13. Explain Message Queues (Kafka, RabbitMQ, JMS).

### 36 Async Processing & Scheduling in Spring Boot (16)

1. How can you enable and use asynchronous methods in a Spring Boot application? [2]
2. How do you schedule tasks in Spring Boot?
3. How do you configure @Async with a ThreadPoolTaskExecutor (core/max pool, queue capacity, rejection policy)?
4. How do you configure @Async with a proper thread pool (ThreadPoolTaskExecutor, bounded queues)?
5. How would you handle async tasks in a Java backend (ExecutorService or Spring @Async)?
6. How is the Observer pattern implemented in Spring using @EventListener, ApplicationEventPublisher and @Async listeners?
7. How to prevent thread starvation in high-load apps?
8. Explain @Scheduled and @Async (cron jobs, background tasks).
9. @Async vs CompletableFuture?
10. What is the difference between @Async and @Scheduled?
11. What does @Scheduled do?
12. What does @Async do?
13. How to handle asynchronous processing in Spring Boot?
14. Synchronous vs Asynchronous communication
15. Async processing in Spring Boot?
16. How do you implement async processing in Spring Boot using SQS?

## 38 Testing (26)

1. Difference between @SpringBootTest and @WebMvcTest [2]
2. Explain integration testing with Testcontainers in Spring Boot. [2]
3. What is @SpringBootTest used for?
4. How to test service layers in Spring Boot?
5. What is @MockBean?
6. Difference between Mockito mock and spy
7. Explain contract testing (Pact) between microservices.
8. Design a RESTful Spring Boot service with layered architecture. Explain how concerns are separated and how this aids maintainability and testing.
9. Explain JUnit and Mockito testing.
10. Explain the JUnit crash course for Spring Boot.
11. How does the Spring Boot application's layered design aid testing?
12. Explain how you design a Jenkins pipeline for CI/CD of a Spring Boot microservice. Include build, test, and deploy stages.
13. Explain testing in Spring Boot using @WebMvcTest, @DataJpaTest, and Mockito for controllers and repositories
14. What is the use of JUnit and Spring Boot Test for unit testing microservices?
15. What are some strategies for mocking dependencies in microservices tests (Mockito, @MockBean)?
16. How do you perform integration testing in a microservices environment (@SpringBootTest RANDOM_PORT, TestRestTemplate, H2, WireMock)?
17. How will you test APIs before production?
18. How do you access private fields and methods in test cases?
19. How do you verify a method is called twice in Mockito?
20. In which situations do you use PowerMock?
21. What is code coverage, and what is line coverage?
22. What is Mockito? When do you use @Mock?
23. What is the difference between @Mock, @MockBean, and @Spy?
24. What are TestContainers? How do you use them with Spring Boot?
25. What is the role of @DataJpaTest, @WebMvcTest, and @SpringBootTest?
26. How do you measure code coverage?

##  39 Actuator, Observability, Logging & Monitoring (84)

1. What is Spring Boot Actuator and what does it expose by default? [6]
2. What is Spring Boot's default logging framework? [3]
3. Circuit breaker is open even when the service is healthy. What's wrong? [3]
4. How do you secure Actuator endpoints in production? [2]
5. How does Spring Boot logging configuration work? [2]
6. How would you log the total execution time of a method in a Spring Boot application, and what tools or techniques would you use? [2]
7. What is Micrometer and how does it integrate with Prometheus and Grafana for monitoring Java microservices? [2]
8. Distributed Tracing. [2]
9. What is the correct way to implement logging in a Java Spring Boot project, which logging framework would you use, and how would you log a failure in a specific method so that it can be effectively traced and debugged? [2]
10. What are readiness and liveness probes in Kubernetes? How do they relate to Spring Boot Actuator and microservice health? [2]
11. Centralized logging & monitoring [2]
12. Explain Prometheus and Grafana for monitoring. [2]
13. Explain Logging and Distributed Tracing (ELK Stack, Jaeger, Zipkin). [2]
14. What are correlation IDs, and why are they used? [2]
15. How do you fetch the correlation ID in a Java Spring Boot application? [2]
16. How do you set an existing correlation ID in Spring Boot? [2]
17. How do you create a new correlation ID in a Spring Boot application? [2]
18. How do you create a custom Actuator endpoint?
19. How does the /actuator/health endpoint compute its overall status?
20. How do you write a custom health indicator?
21. How do you implement a circuit-breaker-aware health indicator?
22. What is Micrometer and how does it relate to Spring Boot?
23. What is high-cardinality and why does it kill metric backends?
24. How do you expose metrics in Prometheus format?
25. How do you create a custom Timer for a business metric, and how do you apply percentile histograms?
26. What JVM and system metrics does Spring Boot publish out of the box?
27. How do you change log levels at runtime, and what gotchas exist?
28. What patterns do you use to avoid logging secrets and PII?
29. How do you handle log shipping and storage in Kubernetes?
30. How do you correlate logs with traces?
31. What is distributed tracing and what concepts must you know?
32. What is Spring Cloud Sleuth, and what replaced it?
33. How do you add a custom span around a piece of business logic?
34. How do you monitor health and metrics in Spring Boot?
35. How to monitor Spring Boot applications?
36. Difference between Logback and Log4j2
37. How to change log level at runtime?
38. What is MDC?
39. Why logging in async code is tricky?
40. Explain observability in Spring Boot (metrics, logs, traces; Prometheus, Grafana, ELK/EFK, OpenTelemetry).
41. Distributed Tracing - how do you trace requests across services?
42. Log Explosion - too many logs in production. How do you manage?
43. How do you centralize logging in microservices?
44. How do you trace a request across 10+ services?
45. Distributed tracing - Zipkin vs Jaeger?
46. How do you monitor logs?
47. Logs show nothing but users complain - next step?
48. How does Spring Boot handle logging by default?
49. How do you implement distributed tracing using Zipkin and Spring Cloud Sleuth? How do trace IDs help?
50. Explain how centralized logging using ELK Stack works in a microservices ecosystem. How do services stream logs to Logstash?
51. Explain logging with SLF4J and Logback.
52. How do you expose Actuator, Micrometer/Prometheus metrics and tracing sampling in Spring Boot, and what custom metrics and golden signals would you monitor?
53. What is the purpose of Actuator in Spring Boot microservices?
54. How do you monitor the health of microservices using Spring Boot Actuator?
55. How do you perform logging and monitoring in Java microservices using ELK stack or Prometheus and Grafana?
56. How do you handle logging in microservices using tools like ELK stack (Logback to Logstash)?
57. What are some common debugging techniques for microservices (structured logging, tracing with Zipkin/Jaeger, health checks)?
58. What is Actuator?
59. How to enable Actuator endpoints?
60. How does Spring Boot Actuator help in production monitoring?
61. Springboot actuator?
62. Explore Spring Boot Actuator.
63. How will you implement centralized logging?
64. How will you handle distributed tracing?
65. How do you trace a request across Java Spring Boot microservices?
66. What metrics do you monitor for JVM and APIs?
67. Logs not enough - how debug?
68. Create a custom Actuator endpoint to return the Spring version used in the project.
69. Monitoring using Spring Boot Actuator?
70. Health checks in production?
71. Explain Observability: logging, tracing and monitoring in microservices.
72. How do you monitor a Spring Boot app in production?
73. What logs will you track?
74. What is Spring Boot Actuator? What are the important endpoints?
75. How do you implement custom health checks?
76. How do you implement custom metrics and monitoring?
77. What is ApplicationAvailability and how do you signal state changes from your code?
78. How does the /info endpoint work? How do you add Git and build info?
79. How does the /loggers endpoint work and why is it both powerful and dangerous?
80. How do you signal a maintenance state (drain, no traffic) without restarting the pod?
81. Explain Counter, Gauge, Timer, and DistributionSummary. When do you choose each?
82. How do you monitor microservices effectively, and which tools help?
83. How would you design a logging strategy across dozens of services?
84. What metrics do you monitor to assess microservice performance?

## Deployment, Docker, Kubernetes, GraalVM & Configuration (104)

### 40 Docker & Containers (22)

1. How would you build an efficient Docker image for a Spring Boot application?
2. What is a layered JAR and why does it matter for Docker?
3. What JVM flags do you set for a Spring Boot app inside a container?
4. What is the difference between Cloud Native Buildpacks (Paketo) and a hand-written Dockerfile?
5. What does GraalVM native image lose, and what do you have to do to make a Spring Boot app native-compatible?
6. How does Spring Boot work with Docker in the cloud?
7. How does Spring Boot support Docker?
8. Application behaves differently inside Docker than locally. Why?
9. Spring Container internal working.
10. How do you build container images with Spring Boot Buildpacks (spring-boot:build-image) in a CI/CD pipeline?
11. How would you Dockerize a Spring Boot application?
12. Dockerizing Spring Boot app - steps?
13. What is a multi-stage Docker build and why is it used?
14. Why do apps behave differently in Docker compared to local?
15. How do you containerize a Spring Boot app with Docker?
16. What is the difference between a Docker image and a Docker container?
17. What is Docker networking?
18. What is the difference between Docker and a virtual machine?
19. What is Docker?
20. How do containers fit into a microservices architecture?
21. Describe the life cycle of a container in a microservice architecture.
22. How do you ensure containers are secure and up to date?

### 41 Kubernetes (13)

1. How do you handle secrets in Kubernetes for a Spring Boot app?
2. Walk through a zero-downtime deployment of a stateful Spring Boot app on Kubernetes.
3. How do you set Kubernetes resource requests and limits, probes and HPA for a Spring Boot service?
4. Kubernetes basics - how do you deploy a Spring Boot app?
5. Kubernetes readiness vs liveness probes?
6. Explain Kubernetes deployment strategies.
7. How do you deploy Spring Boot apps on Kubernetes?
8. What is the difference between Pod, Deployment, ReplicaSet and Service in Kubernetes?
9. What is the role of Kubernetes in microservices?
10. What is container orchestration?
11. What is Kubernetes and why is it used?
12. Describe the key components of a Kubernetes deployment for a Java microservice (include the YAML structure).
13. How do you use Secrets, ConfigMaps and Helm?

### 42 GraalVM Native Image & Startup Time (2)

1. Why is Spring Boot preferred for cloud-native apps?
2. What are the alternatives to [term missing]? (Q126)

### 43 Profiles & Externalized Configuration (42)

1. What is the difference between application.properties and application.yml? [4]
2. How does Spring Boot handle external configuration? [2]
3. What are Spring Profiles and how do they work? [2]
4. What is the priority order of configuration sources? [2]
5. How do you manage configuration across environments? [2]
6. Have you ever created a CI/CD pipeline using Jenkins, and can you explain how you would design and configure a Jenkins pipeline for a Spring Boot application? [2]
7. How does Spring Boot's property precedence work? Why is this an interview-favorite trap?
8. What is the difference between application.properties and application.yml? Are there functional differences?
9. How would you externalize configuration for multiple environments without rebuilding the JAR?
10. What are Spring profiles, and how do they differ from feature flags?
11. How do you securely manage secrets in Spring Boot? What are the trade-offs of each approach?
12. How does Spring Boot resolve property placeholders, and what happens if a placeholder is missing?
13. How do you implement runtime configuration refresh without a restart?
14. How to configure Spring Boot to use a custom port?
15. What is the Environment object in Spring Boot?
16. How to configure Spring Boot using application.properties?
17. How to externalize configuration in Spring Boot?
18. How to read list values from properties?
19. What happens if a property is missing?
20. Configuration Issue - different configs behave differently in prod vs local. How do you manage configs properly?
21. Design a Config Management System with dynamic config updates without restart.
22. You updated application.properties but changes didn't reflect. Why?
23. How to configure form-based login in Spring Boot?
24. What is @Profile, and when should it be used?
25. Why does Spring Boot prefer Convention over Configuration?
26. How did Spring Boot remove XML configuration almost completely?
27. What happens if application.yml and application.properties both exist?
28. How does Spring Boot load profile specific configurations?
29. What is a spring profile, and how did you use it?
30. How should secrets and profile-specific configuration be handled in production (never in application.yml)?
31. How do you implement an Abstract Factory in Spring using @Profile and custom conditions?
32. How to activate profiles?
33. What is @Profile?
34. What is the use of Spring Profiles in real-world projects?
35. What is externalized configuration?
36. How do environment variables work in Spring Boot?
37. How do you secure application secrets in cloud environments?
38. How do configuration mismatches break production deployments?
39. What happens if both .yml and .properties configuration files are present in a Spring Boot application?
40. ACID Properties?
41. What is the application.properties file?
42. How do profiles work in Spring Boot (@Profile use case)?

### 44 Packaging, Deployment Strategies & Graceful Shutdown (25)

1. How does Spring Boot simplify deployment compared to traditional Spring applications? [2]
2. Zero downtime deployment - how? [2]
3. What are the different ways to deploy a Spring Boot application, and when would you choose each?
4. Explain the structure of an executable Spring Boot fat JAR. Why can the JVM execute it directly?
5. What is the difference between an executable JAR and a WAR in Spring Boot? When is WAR still relevant?
6. How does the spring-boot-maven-plugin / spring-boot-gradle-plugin actually build the executable JAR?
7. How do you package a Spring Boot application as a WAR?
8. Users still see old behavior after a fresh deployment. What went wrong?
9. Blue-Green vs Canary deployments - which one have you used?
10. Difference between fat JAR and normal JAR?
11. How do you achieve zero-downtime deployment (rolling, blue/green, canary) of Spring Boot services?
12. Difference between WAR and JAR deployment?
13. What JVM tuning parameters have you used in production?
14. Why do services work fine individually but fail when deployed together?
15. CI/CD pipeline for Java app - design?
16. What is blue-green deployment?
17. Explain Blue-Green and Canary deployments.
18. What is the difference between JAR and WAR files (Spring Boot packaging)?
19. What does "graceful shutdown" mean in Spring Boot, and how do you enable it?
20. How does Spring Boot handle SIGTERM vs SIGKILL?
21. What happens to a request that arrives just as shutdown begins?
22. How do you ensure graceful shutdown without losing requests?
23. What is graceful shutdown?
24. What is a Jenkins pipeline?
25. What are GitHub Actions and how are they used in a CI/CD workflow?

## 45 Migration & Version Upgrades (Spring Boot 2→3, Java 8→17/21) (30)

1. What challenges did you face while migrating from a monolith to microservices? [2]
2. How do you load environment-specific configuration? Walk through Spring Boot 2.4+ behavior.
3. How do liveness and readiness groups work in Spring Boot 2.3+?
4. Explain Spring Boot 3.x optimizations for containers.
5. Explain database migration tools (Flyway, Liquibase) with Spring Boot.
6. Explain Virtual Threads with Spring Boot and migration from reactive frameworks.
7. How is RestTemplate different from WebClient in Spring? Why is RestTemplate deprecated, and what are the advantages of WebClient?
8. How do you enable virtual threads in Spring Boot 3.2+ (spring.threads.virtual.enabled), and when are they not appropriate?
9. Describe the monolith-to-microservices migration challenges for a Spring Boot application, and the challenges of moving in the opposite direction.
10. Why is Java 17 the minimum requirement for Spring Boot 3.x?
11. What specific challenges did you face with the Jakarta namespace migration (javax to jakarta)?
12. Monolith to microservices migration - approach?
13. Schema migration strategy?
14. Explain the migration from Spring Boot 2.x with Java 8 to Spring Boot 3.x/4.0.2 with Java 17 or 21 and the areas that must be handled.
15. What changes are needed in pom.xml/Gradle when upgrading from JDK 1.8 to JDK 21 (java.version, javax.servlet to jakarta.servlet)?
16. Explain the javax to jakarta package migration (javax.validation and javax.persistence to jakarta.*).
17. Explain the Hibernate 5 to Hibernate 6 changes in a Spring Boot 3.x/4.x migration.
18. What is the role of CsrfTokenRequestAttributeHandler in Spring Boot 3.x vs 2.x (Spring Security 6 vs 5)?
19. Why does a native query with SELECT * and a JOIN fail with "duplicate SQL alias" after moving to Hibernate 6 / Spring Boot 3.x+, and how do you fix it?
20. Why did ResponseEntityExceptionHandler override method signatures change (HttpStatus to HttpStatusCode) in Spring Boot 3/4?
21. Why does @GeneratedValue(strategy = GenerationType.AUTO) break on SQL Server after upgrading to Hibernate 6 (SEQUENCE vs IDENTITY), and how do you fix it?
22. What Hibernate dialect changes occur between Spring Boot 2.x and 3.x/4.x (e.g., SQLServer2012Dialect removed), and what error appears if the old dialect is kept?
23. Why does Springfox Swagger fail in Spring Boot 3.x/4.x, and why replace it with Springdoc OpenAPI?
24. How do you handle removed deprecated APIs and third-party dependency compatibility during a Spring Boot upgrade?
25. What are the major pain points when migrating from a monolithic Spring Boot application to a microservices architecture, and what challenges arise when moving in the opposite direction?
26. What is a proxy in Spring? JDK vs CGLIB proxies?
27. How do you implement database migrations with Flyway/Liquibase?
28. How does SecurityFilterChain work in Spring Boot 3+?
29. You need to migrate a monolithic application with 2 million users to microservices. What is your strategy?
30. Why is Java 17 the minimum requirement for Spring Boot 3.x?

## Performance Optimization (JVM, Thread Pools, Database & API) (64)

### 46 JVM, Memory & GC Tuning (17)

1. What is OOMKilled in Kubernetes vs JVM OutOfMemoryError? How do you tell them apart?
2. How do you capture a thread dump and a heap dump in production safely?
3. Metric Misinterpretation - CPU low but latency high. Why?
4. Under high traffic, the service crashes even though CPU usage is low. What's the reason?
5. Application memory usage keeps increasing over time. What do you suspect?
6. Memory spikes after deployment - rollback or debug?
7. Spring Boot Memory Spike After Release - how do you determine if it is a memory leak vs legitimate load, and what tools and steps would you use?
8. What are production-ready JVM flags and container memory settings (MaxRAMPercentage, ZGC) for Spring Boot?
9. What causes memory leaks in Java microservices?
10. How you handled high CPU or memory leak
11. Spring Boot memory issue - debug?
12. How does Garbage Collection impact latency?
13. How does JVM GC behavior affect microservice response time?
14. What causes memory leaks in long-running Spring Boot services?
15. How to identify memory leaks?
16. High CPU usage - how to debug?
17. What causes memory leaks in long-running Spring Boot services?

### 47 Thread Pools, Async & Concurrency Tuning (13)

1. How do you handle concurrent updates? [2]
2. How do you ensure that application logs are written in a proper and consistent sequence, especially in a multi-threaded or distributed environment? [2]
3. Thread Pool Misconfiguration - what happens if pool is too small/large?
4. Explain thread pool sizing for high-traffic APIs.
5. How do you ensure thread safety in a Spring Boot application?
6. How do async calls sometimes make performance worse?
7. How does async + non-blocking IO improve throughput?
8. Concurrency control
9. How does Java thread management impact Spring Boot microservices under load?
10. What happens when thread pools are misconfigured in microservices?
11. Increasing thread pool size didn't improve performance. What could be the reason?
12. Thread pool tuning - how and why?
13. How does Java thread management impact Spring Boot microservices under load?

### 48 Database & API Performance (34)

1. How to optimize slow queries? [2]
2. One slow service increases latency across the system. How do you handle it? [2]
3. Adding more instances didn't improve performance. What might be the bottleneck? [2]
4. Describe the Spring Boot application startup sequence. [2]
5. How do you configure Kubernetes liveness, readiness, and startup probes for a Spring Boot app?
6. How do you achieve fast startup for Spring Boot in serverless or autoscaling environments?
7. What happens to /health during application startup?
8. Walk through observability for a multi-service incident: latency spike, no obvious cause.
9. Spring Boot Startup Slow - app takes too long to start. How do you optimize startup time?
10. Explain GraalVM native images for faster startup with Spring Boot.
11. Why tests become slow in Spring Boot?
12. What happens when one dependent service is slow?
13. How do you scale microservices independently?
14. Latency increases only at peak traffic - why?
15. How do you scale an application?
16. Spring Batch Checkpoint Failure - batch job restarts but data is inconsistent. What went wrong in checkpointing?
17. Spring Batch Retry + Skip Logic - some records fail repeatedly. How do you configure retry/skip?
18. What is the exact startup flow of a Spring Boot application?
19. What are the most common Spring Boot performance mistakes?
20. What steps will you take if one microservice is slow and impacting the whole system?
21. What happens when one microservice becomes slow but not down?
22. How to optimize the application?
23. Load testing strategy?
24. How do you improve performance in a Spring Boot application?
25. Service is slow - how will you optimize Spring Boot app?
26. How do you identify performance bottlenecks in a Spring Boot application?
27. Difference between vertical and horizontal scaling?
28. Application latency suddenly increased - debug?
29. Why does scaling services sometimes increase latency instead of reducing it?
30. How does horizontal pod autoscaling work in Kubernetes?
31. Scaling strategy in microservices?
32. Thread-safe cache - what will you use?
33. What is an acceptable time for a Java service to access the repository for read versus write operations?
34. How do you identify bottlenecks in a Java application?
