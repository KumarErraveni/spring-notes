<p align="center">
  <b>Kumar Erraveni</b>
</p>
## Spring core foundations \& IoC engine

### BeanFactory vs ApplicationContext

At the heart of Spring is the **IoC container**, which creates and wires beans, manages lifecycles, and distributes events.[^1]

#### BeanFactory

`BeanFactory` is the minimal IoC container:

- Lazily instantiates beans on first request.
- Provides basic DI and bean lifecycle support.
- Does **not** natively handle application events, internationalization, or annotation-based configuration.


#### ApplicationContext

`ApplicationContext` extends `BeanFactory` and adds:

- **Resource loading** (`Resource` abstraction) – load files from classpath, filesystem, URLs.
- **Application events** – publish/subscribe via `ApplicationEventPublisher`.
- **MessageSource** – i18n support.
- **Environment** – property sources, profiles.

Architecture (simplified):

```text
+------------------- ApplicationContext -------------------+
|  BeanFactory (IoC, DI, lifecycle)                        |
|  MessageSource (i18n)                                    |
|  ApplicationEventPublisher (events)                      |
|  ResourceLoader (classpath/file/URL)                     |
|  Environment (profiles, properties)                      |
+----------------------------------------------------------+
```

In modern Spring (Boot or Framework), you almost always use `ApplicationContext`; `BeanFactory` is a low-level SPI.

***

### Bean Lifecycle Deep Dive

#### Lifecycle Phases

1. **Bean definition loading**:
    - XML, Java config (`@Configuration`), component scanning (`@Component`, `@Service`, `@Repository`).
2. **Instantiation**:
    - Constructor call (no properties yet).
3. **Populate properties**:
    - DI: constructor, setters, fields.
4. **Aware interfaces** (optional):
    - `BeanNameAware`, `BeanFactoryAware`, `ApplicationContextAware`.
5. **BeanPostProcessors (BPP)**:
    - `postProcessBeforeInitialization` → can wrap/modify bean (e.g., proxies).
    - `postProcessAfterInitialization`.
6. **Initialization**:
    - `afterPropertiesSet()` from `InitializingBean`.
    - Custom init method (`@Bean(initMethod = "init")` or `@PostConstruct`).
7. **Steady state**:
    - Bean used by application; may be proxied (AOP, transactional).
8. **Destruction**:
    - `DisposableBean.destroy()`; custom destroy method (`destroyMethod`), `@PreDestroy`.
    - `DestructionAwareBeanPostProcessor` hooks.

Visual lifecycle:

```text
BeanDefinition
    |
    v
[Instantiate] --> [Populate Properties] --> [Aware Interfaces]
    |                            |
    v                            v
BeanPostProcessor.beforeInit --> [Init (InitializingBean / @PostConstruct / initMethod)]
    |
    v
BeanPostProcessor.afterInit --> [Bean In Use]
    |
   (context shutdown)
    v
DestructionAwareBeanPostProcessor --> destroyMethod / DisposableBean.destroy()
```

Example lifecycle-aware bean:

```java
@Component
public class LifecycleBean implements InitializingBean, DisposableBean,
        BeanNameAware, ApplicationContextAware {

    @Override
    public void setBeanName(String name) {
        System.out.println("Bean name: " + name);
    }

    @Override
    public void setApplicationContext(ApplicationContext ctx) {
        System.out.println("Got ApplicationContext");
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("InitializingBean.afterPropertiesSet");
    }

    @PreDestroy
    public void preDestroy() {
        System.out.println("@PreDestroy invoked");
    }

    @Override
    public void destroy() {
        System.out.println("DisposableBean.destroy");
    }
}
```

Custom `BeanPostProcessor`:

```java
@Component
public class TimingBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(Object bean, String name) {
        // wrap or log before init
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String name) {
        // wrap bean with proxy, log, etc.
        return bean;
    }
}
```

`DestructionAwareBeanPostProcessor` similarly intercepts destruction callbacks.

***

### Dependency Injection (DI) Topologies

#### Constructor Injection (Recommended)

- All required dependencies provided via constructor.
- Encourages **immutability**; dependencies are `final`.
- Easier to test; no partial construction.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;

    public OrderService(OrderRepository orderRepository,
                        PaymentGateway paymentGateway) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
    }
}
```

Pros:

- Compile-time guarantees that dependencies are provided.
- Circular dependencies fail fast (helpful), but can be restructured.


#### Setter Injection

- Optional dependencies set via setters.

```java
@Component
public class EmailSender {

    private MailClient mailClient;

    @Autowired
    public void setMailClient(MailClient mailClient) {
        this.mailClient = mailClient;
    }
}
```

Pros:

- Good for optional dependencies or cases where reconfiguration is needed.
Cons:
- Allows partially constructed beans; more fragile if misused.


#### Field Injection (Discouraged in new code)

```java
@Service
public class LegacyService {

    @Autowired
    private PaymentService paymentService;
}
```

Issues:

- Harder to test in isolation (must use reflection or Spring to set fields).
- Tight coupling to container; constructors don’t reveal dependencies.

Architectural guidance:

- Prefer **constructor injection** for services and controllers.
- Use setter injection for optional dependencies.
- Avoid field injection in new code; tolerate in legacy or quick prototypes.

***

### Advanced Spring AOP

Spring AOP is **proxy-based**: it wraps beans with JDK dynamic proxies or CGLIB proxies to apply cross-cutting behavior.[^1]

#### JDK Dynamic Proxies vs CGLIB

- **JDK dynamic proxies**:
    - Require the bean to implement an interface.
    - Proxy implements the same interfaces; only intercepts interface methods.
- **CGLIB proxies**:
    - Create subclass of target class at runtime.
    - Used when the bean does not implement an interface.
    - Cannot proxy `final` classes or `final` methods.

Spring chooses:

- JDK proxies by default when interfaces present.
- Falls back to CGLIB when necessary (`proxyTargetClass=true` or no interface).


#### JoinPoints, Pointcuts, and Advice

Example aspect:

```java
@Aspect
@Component
@Order(1) // aspect ordering
public class LoggingAspect {

    @Around("execution(* com.example.service.*.*(..))")
    public Object logAround(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();
        } finally {
            long duration = System.currentTimeMillis() - start;
            System.out.println(pjp.getSignature() + " took " + duration + "ms");
        }
    }
}
```

Key concepts:

- **JoinPoint** – a specific point in program execution (method call in Spring AOP).
- **Pointcut** – expression that matches joinpoints (e.g., `execution(..)` syntax).
- **Advice** – code to run at joinpoints (`@Before`, `@After`, `@Around`).

Aspect ordering:

- Multiple aspects can be ordered via `@Order` or `Ordered` interface; lower values run first.


#### Self-invocation Proxy Pitfall

Proxy-based AOP intercepts **external calls** through the proxy. A self-call within the same bean bypasses the proxy:

```java
@Service
public class UserService {

    @Transactional
    public void createUser(User u) {
        // transactional
        validateUser(u);     // self-invocation: validateUser() NOT intercepted
    }

    @Transactional
    public void validateUser(User u) {
        // not executed via proxy if called from same instance
    }
}
```

Solutions:

- Extract behavior to another bean and inject; proxy intercepts cross-bean calls.
- Use AspectJ weaving (compile/run-time) if you need full AOP across self-invocations.

***

## Spring Boot architecture \& production auto-configuration

### Autoconfiguration Engine Mechanics

Spring Boot auto-configuration builds on `@EnableAutoConfiguration`:

- Scans `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` on the classpath.[^1]
- Each entry lists an auto-configuration class (e.g., `DataSourceAutoConfiguration`, `JpaAutoConfiguration`).

Auto-configuration classes use `@Configuration` with `@Conditional` annotations:

- `@ConditionalOnClass` – enabled if specific classes present.
- `@ConditionalOnBean` – enabled if specific beans already present.
- `@ConditionalOnMissingBean` – skip configuration if user defined bean exists.
- `@ConditionalOnProperty` – enabled based on environment/property values.

Example (simplified):

```java
@Configuration
@ConditionalOnClass(javax.sql.DataSource.class)
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource(DataSourceProperties props) {
        return DataSourceBuilder.create()
                .url(props.getUrl())
                .username(props.getUsername())
                .password(props.getPassword())
                .build();
    }
}
```

Auto-config import file:

```text
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
...
```

Boot’s auto-configuration engine:

```text
SpringApplication.run()
    |
    v
[Create ApplicationContext]
    |
    v
[Load user @Configuration, @SpringBootApplication]
    |
    v
[Process @EnableAutoConfiguration -> load AutoConfiguration.imports]
    |
    v
[Evaluate @Conditional* -> register auto-config beans]
    |
    v
[Refresh context] -> instantiate beans, apply IoC
```


***

### Spring Boot Startup Sequence

#### SpringApplication.run()

Flow:

1. **SpringApplication initialization**:
    - Set application type (servlet vs reactive).
    - Prepare default listeners, initializers, banner printers.
2. **Run**:
```java
SpringApplication app = new SpringApplication(MyApplication.class);
app.run(args);
```

Sequence:

```text
SpringApplication.run()
    |
    v
[Prepare Environment] (property sources, profiles)
    |
    v
[Print Banner] (banner.txt or default)
    |
    v
[Create ApplicationContext]
    |
    v
[Apply ApplicationContextInitializers]
    |
    v
[Load configuration classes (@SpringBootApplication)]
    |
    v
[Enable auto-configuration (@EnableAutoConfiguration)]
    |
    v
[Refresh ApplicationContext]
    - BeanFactory initialization
    - BeanPostProcessors
    - Web server creation (Tomcat/Jetty/Netty)
    |
    v
[Call ApplicationRunner and CommandLineRunner beans]
    |
    v
[App is ready]
```

`ApplicationRunner`/`CommandLineRunner`:

```java
@Component
public class StartupRunner implements CommandLineRunner {
    @Override
    public void run(String... args) {
        System.out.println("Application started, running startup logic");
    }
}
```


***

### Custom Starters (Corporate Auto-Configuration)

A **custom starter** encapsulates common configuration and dependencies for corporate teams.

Steps:

1. Create a **starter module** (e.g., `company-spring-boot-starter`).
2. Add desired dependencies (e.g., logging, metrics, corporate DB config).
3. Define auto-configuration classes:
```java
@Configuration
@EnableConfigurationProperties(CompanyDbProperties.class)
public class CompanyDbAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public DataSource companyDataSource(CompanyDbProperties props) {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(props.getUrl());
        ds.setUsername(props.getUsername());
        ds.setPassword(props.getPassword());
        ds.setMaximumPoolSize(props.getMaxPoolSize());
        return ds;
    }
}
```

4. Create configuration properties:
```java
@ConfigurationProperties(prefix = "company.db")
@Validated
public class CompanyDbProperties {

    @NotBlank
    private String url;

    @NotBlank
    private String username;

    @NotBlank
    private String password;

    @Min(1)
    @Max(100)
    private int maxPoolSize = 10;
    // getters/setters
}
```

5. Register auto-configuration in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`:
```text
com.company.starter.CompanyDbAutoConfiguration
```

Now, in application:

```yaml
company:
  db:
    url: jdbc:postgresql://db/app
    username: app_user
    password: secret
    max-pool-size: 30
```

The starter automatically configures the corporate data source with validated properties.

***

### Production Observability

#### Spring Boot Actuator \& Micrometer

Actuator:

- Adds endpoints: `/actuator/health`, `/actuator/metrics`, `/actuator/info`, etc.
- Integrated with Micrometer for metrics; supports Prometheus, InfluxDB, New Relic, etc.

Micrometer:

- Core metrics abstraction; exposes counters, gauges, timers.
- Prometheus integration via `PrometheusMeterRegistry`.

Example config:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics, prometheus
  metrics:
    tags:
      application: my-app
```

Custom `HealthIndicator`:

```java
@Component
public class DatabaseHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        // check DB connection, replication, etc.
        boolean dbOk = checkDb();
        return dbOk ? Health.up().build() : Health.down().withDetail("db", "unreachable").build();
    }
}
```


#### OpenTelemetry / Distributed Tracing

Spring Boot 3 / Spring Observability integrates with OpenTelemetry:

- Auto-instrumentation for HTTP, JDBC, WebClient calls.
- Traces exported to Jaeger/Zipkin/Tempo via OTLP.

Basic config:

```yaml
management:
  tracing:
    enabled: true
    sampling:
      probability: 1.0
```

With appropriate OTLP exporter dependencies, each request/service call yields trace spans.

***

## Spring Data ecosystem \& persistence architecture

### Abstraction Layer Mechanics

Spring Data dynamically synthesizes repository implementations at runtime.[^2]

Example repository:

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    List<Order> findByStatus(String status);   // query derivation

    @Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
    Optional<Order> findByIdWithItems(@Param("id") Long id); // custom JPQL
}
```

Internals:

- At startup, Spring scans repository interfaces.
- Creates proxy implementations backed by `SimpleJpaRepository` or custom base class.
- Methods are mapped to queries via:
    - **Query derivation** (method name parsing).
    - `@Query` specification.
    - `@NamedQuery` or `@NamedNativeQuery`.

Custom fragments:

```java
public interface OrderRepositoryCustom {
    List<Order> findLargeOrders();
}

public class OrderRepositoryImpl implements OrderRepositoryCustom {

    @PersistenceContext
    private EntityManager em;

    @Override
    public List<Order> findLargeOrders() {
        return em.createQuery(
            "SELECT o FROM Order o WHERE o.total > 1000", Order.class)
            .getResultList();
    }
}

public interface OrderRepository
        extends JpaRepository<Order, Long>, OrderRepositoryCustom { }
```

Spring wires `OrderRepository` to a composite implementation: `SimpleJpaRepository` + `OrderRepositoryImpl`.

***

### Spring Data JPA Performance Tuning

#### HikariCP

Configured via `spring.datasource.hikari.*` (see earlier Boot config).

Guidelines:

- Tune `maximum-pool-size` based on DB connection limits and expected concurrency.
- Monitor pool metrics to avoid saturation or underutilization.


#### Statement Batching

Hibernate: `spring.jpa.properties.hibernate.jdbc.batch_size`.[^3][^4]

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
```

Usage:

- Batch inserts/updates in loops; avoid interleaving operations that break batching.


#### Slow-query Logging

DB-level:

- Enable slow query log in the RDBMS (PostgreSQL, MySQL, etc.).

App-level:

- Use AOP or logging frameworks to measure repository/service method duration.
- In dev/test, enable `spring.jpa.show-sql=true` to inspect generated queries.

***

### N+1 Query Defeat in Spring Data JPA

Using **JOIN FETCH**:

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {

    @Query("SELECT c FROM Customer c JOIN FETCH c.orders")
    List<Customer> findAllWithOrders();
}
```

Using `@EntityGraph`:

```java
@Entity
@NamedEntityGraph(
    name = "Customer.orders",
    attributeNodes = @NamedAttributeNode("orders")
)
public class Customer { ... }

public interface CustomerRepository extends JpaRepository<Customer, Long> {

    @EntityGraph(value = "Customer.orders")
    List<Customer> findAll();       // loads orders via entity graph
}
```

Using Hibernate `@Fetch(FetchMode.SUBSELECT)` or `@BatchSize` on associations (see ORM section).[^5]

Architectural blueprint:

- For critical load paths, define specialized repository methods that use join fetch or entity graphs.
- Avoid loading large graphs lazily in loops; prefer explicit fetch for required associations.

***

### Transaction Management Mechanics

`@Transactional` is implemented via Spring AOP interceptors:

- A proxy wraps annotated beans.
- Interceptor starts/joins DB transaction before method execution.
- On method exit:
    - Commit or rollback based on exception type and configuration.

Propagation behaviors:

- `REQUIRED` (default) – join existing transaction or start new.
- `REQUIRES_NEW` – suspend existing, start new transaction.
- `MANDATORY`, `SUPPORTS`, `NOT_SUPPORTED`, `NEVER`, `NESTED`.

Isolation levels:

- `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`, etc., mapped to DB semantics.

Rollback rules:

- By default, rollback on **unchecked exceptions** (subclasses of `RuntimeException`) and `Error`.
- Checked exceptions (e.g., `IOException`) do **not** trigger rollback unless specified:

```java
@Transactional(rollbackFor = IOException.class)
public void processFile() throws IOException { ... }
```

Self-invocation caveat:

- The same proxy pitfall: internal calls within a class bypass transactional proxy; annotate external methods or restructure.

***

### Non-Relational Frameworks

#### Spring Data MongoDB

- Document mapping: `@Document`, `@Field`:

```java
@Document(collection = "users")
public class UserDocument {

    @Id
    private String id;

    @Field("name")
    private String name;

    @Field("email")
    private String email;
}
```

- Template vs repository:
    - `MongoTemplate` – low-level, finer control, often preferred by advanced users.
    - Repositories – derived queries, similar to JPA.

Transactions:

- MongoDB supports multi-document transactions on replica sets; Spring Data Mongo integrates via `@Transactional` and `MongoTransactionManager`.


#### Spring Data Redis

- `RedisTemplate` – synchronous key/value operations.
- `ReactiveRedisTemplate` – reactive operations for WebFlux-based apps.
- Client libraries: **Lettuce** (default, non-blocking, scalable) vs Jedis.

Example:

```java
@Autowired
RedisTemplate<String, String> redisTemplate;

public void cacheValue(String key, String value) {
    redisTemplate.opsForValue().set(key, value);
}
```

Connection pool tuning:

- Configure Lettuce/Jedis pools for high throughput; ensure proper timeouts and eviction.

***

## Spring WebFlux \& reactive architecture

### Reactive Streams Paradigm

Reactive Streams: interface-based standard for asynchronous streams with backpressure:

- `Publisher<T>` – produces elements.
- `Subscriber<T>` – consumes elements.
- Backpressure – subscribers signal demand (`request(n)`), avoiding overwhelming consumers.

Project Reactor:

- `Mono<T>` – 0..1 elements.
- `Flux<T>` – 0..N elements.

Example:

```java
Mono<String> mono = Mono.just("Hello");
Flux<Integer> numbers = Flux.range(1, 10);
```

Backpressure example:

```java
Flux<Integer> source = Flux.range(1, 1000);
source
    .onBackpressureBuffer()
    .subscribe(new BaseSubscriber<Integer>() {
        @Override
        protected void hookOnSubscribe(Subscription subscription) {
            request(1);
        }

        @Override
        protected void hookOnNext(Integer value) {
            process(value);
            request(1);
        }
    });
```


***

### Underlying Infrastructure: Netty vs Tomcat

Spring WebFlux:

- Runs on **non-blocking I/O** stack (Netty by default).
- Uses event-loop architecture:

```text
Client Requests
    |
    v
[Netty Event Loop] --> [Reactive Handler (Flux/Mono)] --> [DB/Service calls (non-blocking)]
    |
    v
Responses
```

Key differences vs Spring MVC/Tomcat:

- No servlet API; uses reactive `ServerHttpRequest`/`ServerHttpResponse`.
- Thread model: small number of event-loop threads vs many request threads.
- Blocking operations must be isolated (e.g., via `Schedulers.boundedElastic()` or blocking adapter) to avoid freezing event loops.

Deployment:

- Netty as embedded server (default for WebFlux).
- Tomcat/Jetty can host WebFlux with reactive servlet adapters, but primary usage is Netty.

***

### Functional vs Annotation-Based Routing

#### Annotation-Based Reactive Controllers

```java
@RestController
@RequestMapping("/api")
public class ReactiveController {

    private final ReactiveUserRepository userRepository;

    public ReactiveController(ReactiveUserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @GetMapping("/users/{id}")
    public Mono<User> getUser(@PathVariable String id) {
        return userRepository.findById(id);
    }

    @GetMapping("/users")
    public Flux<User> getAllUsers() {
        return userRepository.findAll();
    }
}
```


#### Functional Routing (RouterFunction/HandlerFunction)

```java
@Configuration
public class RouterConfig {

    @Bean
    public RouterFunction<ServerResponse> routes(UserHandler handler) {
        return RouterFunctions.route()
                .GET("/api/users/{id}", handler::getUser)
                .GET("/api/users", handler::getAllUsers)
                .build();
    }
}

@Component
public class UserHandler {

    private final ReactiveUserRepository userRepository;

    public UserHandler(ReactiveUserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public Mono<ServerResponse> getUser(ServerRequest request) {
        String id = request.pathVariable("id");
        return userRepository.findById(id)
                .flatMap(user -> ServerResponse.ok().bodyValue(user))
                .switchIfEmpty(ServerResponse.notFound().build());
    }

    public Mono<ServerResponse> getAllUsers(ServerRequest request) {
        return ServerResponse.ok()
                .body(userRepository.findAll(), User.class);
    }
}
```

Functional routing:

- Offers explicit, code-centric routing configuration; good for modularity and advanced composition.

***

### Reactive Clients: WebClient

`WebClient` is the reactive HTTP client:

```java
WebClient client = WebClient.builder()
        .baseUrl("http://service")
        .build();

public Mono<Order> fetchOrder(String id) {
    return client.get()
            .uri("/orders/{id}", id)
            .retrieve()
            .bodyToMono(Order.class);
}
```

Connection pooling \& timeouts:

```java
HttpClient httpClient = HttpClient.create()
        .compress(true)
        .responseTimeout(Duration.ofSeconds(5));

WebClient client = WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(httpClient))
        .build();
```

Retries \& circuit breaking (with Resilience4j):

```java
CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker("orderService");

public Mono<Order> fetchOrder(String id) {
    return client.get()
        .uri("/orders/{id}", id)
        .retrieve()
        .bodyToMono(Order.class)
        .transformDeferred(CircuitBreakerOperator.of(cb))
        .retryWhen(Retry.fixedDelay(3, Duration.ofMillis(200)));
}
```


***

## Spring Security \& identity management

### Core Architecture

Key components:

```text
[Client] -> [Servlet Filter Chain] -> [FilterChainProxy] -> [SecurityFilterChain]
                                           |
                                           v
                                  [Authentication Filters]
                                           |
                                           v
                               [AuthenticationManager] -> [UserDetailsService / OAuth2 / JWT]
                                           |
                                           v
                                   [SecurityContextHolder]
```

- **DelegatingFilterProxy** – delegates to Spring-managed `FilterChainProxy`.
- **FilterChainProxy** – orchestrates `SecurityFilterChain`s.
- **SecurityFilterChain** – list of security filters per URL pattern.
- **SecurityContextHolder** – holds `SecurityContext` (current `Authentication`) per thread.
- **AuthenticationManager** – coordinates authentication, using providers (e.g., DAO, LDAP, OAuth2).

***

### Web Security: Authentication \& Authorization

Configuration (Spring Boot 3 style):

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())  // careful if using forms; enable where needed
            .cors(Customizer.withDefaults())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults())
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

Protection mechanisms:

- **CSRF**: prevents cross-site request forgery; enabled by default for web forms.
- **CORS**: configured via `CorsConfigurationSource`.
- **Session fixation**: Spring Security changes session ID on authentication by default.

***

### Enterprise Identity \& OAuth2 / OIDC

Resource server (JWT):

```java
@Configuration
@EnableWebSecurity
public class ResourceServerSecurity {

    @Bean
    public SecurityFilterChain resourceServer(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth -> oauth
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(customJwtConverter())
                )
            );
        return http.build();
    }
}
```

OAuth2/OIDC client:

```java
@Configuration
@EnableWebSecurity
public class OAuth2LoginSecurity {

    @Bean
    public SecurityFilterChain oauth2Login(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .oauth2Login(Customizer.withDefaults());
        return http.build();
    }
}
```

Claims validation \& central token verification:

- Use `audience`, `issuer`, and `scope/roles` checks via JWT converters.
- For distributed systems, rely on shared authorization server (Keycloak/Okta/Azure AD) and consistent resource server configuration.

***

## Spring Cloud \& distributed systems architecture

### Service Discovery \& Routing

Spring Cloud Netflix Eureka / Consul:

- **Eureka**: registry where services register themselves; clients discover endpoints.
- **Consul**: key/value store plus service registry.

Client-side load balancing:

- Formerly Ribbon; now `Spring Cloud LoadBalancer`.
- Resolves logical service name to physical addresses, chooses instance via strategies.

Gateway:

```text
Client -> [Spring Cloud Gateway] -> [LoadBalancer] -> [Downstream Service]
```

Config example:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/orders/**
          filters:
            - StripPrefix=1
```


***

### Centralized \& Dynamic Configuration

Spring Cloud Config:

- Config Server loads properties from Git/Vault.
- Clients use `bootstrap.yml` to fetch config before main context.

```yaml
spring:
  application:
    name: order-service
  cloud:
    config:
      uri: http://config-server:8888
      label: main
```

Dynamic refresh:

- `@RefreshScope` on beans that should pick up new config.
- Spring Cloud Bus propagates refresh events via Kafka/RabbitMQ; `POST /actuator/busrefresh` triggers system-wide refresh.

Encrypted properties:

- Use `encrypt.key` or external KMS; config server decrypts values before distribution.

***

### Resiliency \& Fault Tolerance (Resilience4j)

Patterns:

- **CircuitBreaker** – track failures and open circuit to prevent repeated calls to failing services.
- **RateLimiter** – control rate of calls.
- **Bulkhead** – limit concurrent calls to protect resources.
- **TimeLimiter** – enforce timeouts.
- **Retry** – automatically retry failed calls.

Example with annotations:

```java
@Service
public class OrderClient {

    @CircuitBreaker(name = "orderService", fallbackMethod = "fallback")
    @Retry(name = "orderServiceRetry")
    public Order fetchOrder(String id) {
        return webClient.get()
                .uri("/orders/{id}", id)
                .retrieve()
                .bodyToMono(Order.class)
                .block();
    }

    public Order fallback(String id, Throwable ex) {
        // provide fallback behavior
        return new Order(id, "FALLBACK", BigDecimal.ZERO);
    }
}
```

Configuration (`application.yml`):

```yaml
resilience4j:
  circuitbreaker:
    instances:
      orderService:
        slidingWindowSize: 50
        failureRateThreshold: 50
  retry:
    instances:
      orderServiceRetry:
        maxAttempts: 3
        waitDuration: 500ms
```


***

## Spring Batch \& high-throughput data processing

### Architecture Topology

Core components:

```text
[JobLauncher] --launch--> [Job] --> [Step1] --> [Step2] ...
                                |
                                v
                          [JobRepository] (metadata)
```

Step model:

```text
Step (Chunk-Oriented)
    |
    v
[ItemReader] -> [ItemProcessor] -> [ItemWriter]
           (chunk size N)
```

Basic configuration:

```java
@Configuration
@EnableBatchProcessing
public class BatchConfig {

    @Bean
    public Job importJob(JobRepository jobRepository, Step importStep) {
        return new JobBuilder("importJob", jobRepository)
                .start(importStep)
                .build();
    }

    @Bean
    public Step importStep(JobRepository jobRepository,
                           PlatformTransactionManager txManager,
                           ItemReader<Record> reader,
                           ItemProcessor<Record, ProcessedRecord> processor,
                           ItemWriter<ProcessedRecord> writer) {
        return new StepBuilder("importStep", jobRepository)
                .<Record, ProcessedRecord>chunk(100)
                .reader(reader)
                .processor(processor)
                .writer(writer)
                .transactionManager(txManager)
                .build();
    }
}
```


***

### State \& Metadata Management

Spring Batch metadata tables (often auto-created):

- `BATCH_JOB_INSTANCE` – logical job instances (job name + parameters).
- `BATCH_JOB_EXECUTION` – job runs, status, start/end times.
- `BATCH_STEP_EXECUTION` – step runs, metrics (read/write/skip counts).
- `BATCH_JOB_EXECUTION_CONTEXT`, `BATCH_STEP_EXECUTION_CONTEXT` – execution context key/value data.

Execution context:

- Stores state between steps or restarts (e.g., last processed ID).
- Fault-tolerance: failed job can be restarted from last checkpoint.

***

### Enterprise Scale Patterns

- **Parallel steps**: multiple steps executing concurrently using different threads.
- **Multi-threaded steps**: single step with multi-threaded chunk processing; requires care with thread safety and ordering.
- **Partitioning**: master/worker pattern; master step creates partitions, worker steps process subsets (e.g., different ID ranges) possibly on remote executors.
- **Skip/Retry**: configure skip/retry policies for transient errors (e.g., network issues) while continuing batch.

Example skip/retry:

```java
.stepBuilderFactory.get("faultTolerantStep")
    .<Record, ProcessedRecord>chunk(100)
    .reader(reader)
    .processor(processor)
    .writer(writer)
    .faultTolerant()
    .skip(IOException.class)
    .skipLimit(10)
    .retry(RuntimeException.class)
    .retryLimit(3)
    .build();
```


***

## Spring streaming \& event-driven services

### Spring Cloud Stream Architectures

Spring Cloud Stream:

- Abstracts messaging middleware (Kafka, RabbitMQ) via **binders**.
- Apps declare functional bindings; binder connects them to topics/queues.[^6]

Architecture:

```text
App (Bindings) -> [Binder] -> [Kafka/RabbitMQ]
```

Example (functional style):

```java
@Bean
public Consumer<Message<Order>> orderConsumer() {
    return msg -> processOrder(msg.getPayload());
}

@Bean
public Supplier<Message<Order>> orderSupplier() {
    return () -> MessageBuilder.withPayload(generateOrder()).build();
}
```

Binding configuration:

```yaml
spring:
  cloud:
    stream:
      bindings:
        orderConsumer-in-0:
          destination: orders
          group: order-service-group
        orderSupplier-out-0:
          destination: orders
      kafka:
        binder:
          brokers: localhost:9092
```


***

### Functional Programming Paradigm (Supplier/Function/Consumer)

Spring Cloud Stream uses Java `Supplier`, `Function`, `Consumer`:

- `Supplier<T>` – event producer.
- `Function<T,R>` – transformer.
- `Consumer<T>` – event consumer.

This encourages simple, composable pipelines.

***

### Advanced Stream Tuning

Kafka:

- Consumer groups – scale horizontally; each consumer in group receives partition subset.
- Partition routing – key-based routing; ensures message ordering per key.
- Dead-letter queue (DLQ) – failed messages sent to DLQ topic for later analysis.

Spring Cloud Stream:

```yaml
spring:
  cloud:
    stream:
      bindings:
        orderConsumer-in-0:
          destination: orders
          group: order-service
          consumer:
            max-attempts: 3
            backoff:
              initial-interval: 1000
              max-interval: 10000
        dlq-out-0:
          destination: orders.dlq
```

Kafka Streams integration:

- Spring Cloud Stream can bind to Kafka Streams; use stateful stream processing for joins, windows, aggregations.

***

## Spring AI \& intelligent application architectures

Spring AI provides abstractions for LLMs and embeddings:

- **ChatClient** – conversational interface for LLMs.
- **EmbeddingClient** – generate vector embeddings for texts.
- **VectorStore** – store embeddings in vector DBs (pgvector, Pinecone, Milvus).
- Prompt management – structured prompts/templates.


### Enterprise RAG Architecture

RAG pipeline:

```text
[Documents] -> [Ingestion Pipeline]
      |
      v
[Text Splitter] -> [EmbeddingClient] -> [VectorStore]
      |
      v
[Similarity Search] -> [Prompt Assembly] -> [ChatClient] -> [Answer]
```

Steps:

1. **Document ingestion** – read PDFs, HTML, DB records.
2. **Text splitting** – break into chunks (e.g., 512-2048 tokens).
3. **Embedding** – use `EmbeddingClient` to get vectors.
4. **VectorStore** integration – store embeddings+metadata in DB.
5. At query time:
    - Embed query.
    - Similarity search for top-k chunks.
    - Assemble prompt with retrieved context.
    - Call `ChatClient` with RAG prompt.

Example (conceptual):

```java
List<String> chunks = splitter.split(documentText);
List<Embedding> embeddings = embeddingClient.embed(chunks);
vectorStore.save(embeddings);

public String answer(String question) {
    Embedding qEmbedding = embeddingClient.embed(question);
    List<Chunk> context = vectorStore.searchSimilar(qEmbedding, 5);
    String prompt = promptAssembler.build(question, context);
    return chatClient.chat(prompt);
}
```


***

### Tool/Function Calling \& Memory

Tool/function calling:

- LLM receives schema of available tools (e.g., “fetch order details by ID”).
- Spring AI maps tool call to Java methods; ensures parameter validation and authorization.
- Code executed locally; results fed back into conversation.

Memory/history in stateless microservices:

- Persist conversation history in DB or cache keyed by user/session.
- Retrive relevant past messages and feed into context at each request.
- Alternatively, compress history into summaries to reduce token footprint.

***

## Complementary enterprise Spring modules

### Spring Integration (EIP)

Spring Integration applies Enterprise Integration Patterns via messaging abstractions:

- Message channels (direct, queue, publish-subscribe).
- Gateways (interface-driven messaging endpoints).
- Transformers, splitters, aggregators.
- Adapters for external systems (HTTP, JMS, FTP, mail).

Example:

```java
@MessagingGateway
public interface OrderGateway {
    @Gateway(requestChannel = "orders.input")
    void sendOrder(Order order);
}

@Configuration
public class IntegrationConfig {

    @Bean
    public MessageChannel ordersInput() {
        return new DirectChannel();
    }

    @Bean
    public IntegrationFlow ordersFlow() {
        return IntegrationFlow.from("orders.input")
                .transform(Order::toString)
                .handle(System.out::println)
                .get();
    }
}
```


***

### Spring AMQP / Spring for Apache Kafka

Low-level messaging:

- `@RabbitListener` – consumes messages from RabbitMQ.
- `@KafkaListener` – consumes messages from Kafka.

Example Kafka:

```java
@KafkaListener(topics = "orders", groupId = "order-service")
public void onOrder(OrderEvent event) {
    process(event);
}
```

Acknowledgment modes:

- Auto, manual; control commits to Kafka/Rabbit.

RabbitMQ:

```java
@RabbitListener(queues = "orders.queue")
public void onOrderMessage(OrderEvent event) {
    process(event);
}
```

Tune listener container factories (concurrency, prefetch, ack modes).

***

### Spring GraphQL

GraphQL with Spring:

- Define schema (`.graphqls`).
- Controllers with `@QueryMapping`, `@MutationMapping`, `@SchemaMapping`.

Example:

```java
@Controller
public class BookGraphqlController {

    @QueryMapping
    public List<Book> books() {
        return bookService.findAll();
    }

    @SchemaMapping(typeName = "Book", field = "author")
    public Author author(Book book) {
        return authorService.findById(book.getAuthorId());
    }

    @BatchMapping(typeName = "Book", field = "author")
    public Map<Book, Author> authors(List<Book> books) {
        // solve N+1 via batch [web:540]
    }
}
```

Security:

- Integrate Spring Security to protect GraphQL endpoints and fields.

***

### Spring Modulith

Spring Modulith helps structure monoliths into modules:

- Define modules via package structure and annotations.
- Detect cyclic dependencies and enforce boundaries.
- Use asynchronous events between modules via Spring events.

Example:

```java
@ApplicationModule
package com.example.orders;

// Another module
@ApplicationModule
package com.example.billing;
```

Events:

```java
public class OrderCreatedEvent {
    private final Long orderId;
    // constructor/getter
}

@Component
public class BillingListener {

    @EventListener
    public void handle(OrderCreatedEvent event) {
        // trigger billing
    }
}
```


***

## Architect’s decision matrix \& advantages vs disadvantages

### Advantages of Spring Ecosystem

- **Rapid velocity**: auto-configuration, starters, annotations reduce boilerplate.
- **Consistency**: unified programming model across web, data, batch, integration, cloud.
- **Ecosystem richness**: almost every common enterprise need has a Spring module.
- **Community \& support**: widely adopted, extensive documentation and community knowledge.


### Disadvantages / Trade-offs

- **Memory footprint \& boot time**: large applications with many auto-configurations and dependencies can be heavy.
- **Complexity**: deep stack (Boot, Data, Cloud, Security, Batch, etc.) can be overwhelming; requires architectural discipline.
- **Proxy/AOP surprises**: self-invocation, final classes, dynamic proxies require careful design.
- **Reactive vs servlet dichotomy**: mixing blocking and non-blocking stacks incorrectly can cause performance issues.


### GraalVM Native Image \& AOT

Constraints:

- Reflection-heavy patterns (dynamic proxies, classpath scanning) must be declared in native configuration or avoided.
- Some features (dynamic data sources, heavy optional module discovery) need AOT hints.
- Native image builds require AOT processing to precompute bean definitions and reduce startup time.

Optimization strategies:

- Use Spring Boot 3’s AOT support and `spring-boot:build-image` with native profile.
- Reduce reflection usage; prefer explicit configuration.
- Limit dynamic classpath scanning; use `@Import` and explicit bean definitions.
- For Kubernetes/serverless microservices:
    - Aim for small footprint, fast startup; use native images where cold start matters.
    - Minimize module set per service; avoid loading entire Spring Cloud stack in simple endpoints.

Decision matrix (high level):

- **Long-lived services with complex stacks**: JVM-based Spring Boot is fine; focus on tuning and containerization.
- **Serverless or very latency-sensitive workloads**: consider Spring Native/GraalVM with AOT; prefer lean subsets of Spring.
- **Data/compute-heavy microservices**: combine Spring’s DI and configuration with lighter frameworks (e.g., WebFlux for reactive I/O) to balance resource usage.

This guide provides the architectural map to use the **entire Spring ecosystem** as an Enterprise Architect: selecting modules, understanding the engines under the hood, and designing systems with Spring as a platform rather than just a framework.

<div align="center">⁂</div>

[^1]: https://docs.spring.io/spring-framework/docs/4.3.20.RELEASE/spring-framework-reference/html/jdbc.html

[^2]: https://vladmihalcea.com/spring-jpa-dto-projection/

[^3]: https://www.baeldung.com/hibernate-second-level-cache

[^4]: https://docs.hibernate.org/stable/core.old/reference/en/html/performance-cache.html

[^5]: https://dev.to/devcorner/solving-the-n1-query-problem-in-hibernate-jpa-1ijj

[^6]: https://dev.java/learn/java-io/reading-writing/decorating/

