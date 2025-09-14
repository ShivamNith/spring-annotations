# Spring Boot Specific Annotations 🚀

Annotations that are specific to Spring Boot and enable its auto-configuration, embedded server, and convention-over-configuration features.

## Table of Contents
- [Main Application Annotations](#main-application-annotations)
- [Auto-Configuration Annotations](#auto-configuration-annotations)
- [Conditional Annotations](#conditional-annotations)
- [Properties and Configuration](#properties-and-configuration)
- [Actuator Annotations](#actuator-annotations)

---

## Main Application Annotations

### @SpringBootApplication
**Package**: `org.springframework.boot.autoconfigure`

The most important Spring Boot annotation that combines three annotations: `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}

// Equivalent to:
@Configuration
@EnableAutoConfiguration
@ComponentScan
public class MyApplication {
    // ...
}

// With custom configuration
@SpringBootApplication(
    scanBasePackages = {"com.example.app", "com.example.lib"},
    exclude = {DataSourceAutoConfiguration.class},
    excludeName = {"org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration"}
)
public class CustomApplication {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(CustomApplication.class);
        app.setBannerMode(Banner.Mode.OFF);
        app.setWebApplicationType(WebApplicationType.REACTIVE);
        app.run(args);
    }
}
```

**Attributes**:
- `exclude`: Auto-configuration classes to exclude
- `excludeName`: Auto-configuration class names to exclude
- `scanBasePackages`: Base packages to scan for components
- `scanBasePackageClasses`: Type-safe alternative to scanBasePackages

### @EnableAutoConfiguration
**Package**: `org.springframework.boot.autoconfigure`

Enables Spring Boot's auto-configuration mechanism, attempting to automatically configure your application based on jar dependencies.

```java
@Configuration
@EnableAutoConfiguration(exclude = {SecurityAutoConfiguration.class})
@ComponentScan("com.example")
public class ApplicationConfig {
    // Custom configuration with specific auto-config exclusions
}
```

### @SpringBootConfiguration
**Package**: `org.springframework.boot`

Alternative to Spring's standard `@Configuration` that allows configuration to be found automatically (e.g., in tests).

```java
@SpringBootConfiguration
@EnableWebMvc
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:3000")
                .allowedMethods("GET", "POST", "PUT", "DELETE");
    }
}
```

---

## Auto-Configuration Annotations

### @AutoConfigureBefore
**Package**: `org.springframework.boot.autoconfigure`

Specifies that an auto-configuration class should be applied before other specified auto-configuration classes.

```java
@Configuration
@AutoConfigureBefore(DataSourceAutoConfiguration.class)
public class CustomDataSourceConfig {
    
    @Bean
    @Primary
    public DataSource customDataSource() {
        return DataSourceBuilder.create()
            .driverClassName("org.postgresql.Driver")
            .url("jdbc:postgresql://localhost:5432/mydb")
            .username("user")
            .password("password")
            .build();
    }
}
```

### @AutoConfigureAfter
**Package**: `org.springframework.boot.autoconfigure`

Specifies that an auto-configuration class should be applied after other specified auto-configuration classes.

```java
@Configuration
@AutoConfigureAfter({DataSourceAutoConfiguration.class, 
                     HibernateJpaAutoConfiguration.class})
public class DatabaseInitializerAutoConfiguration {
    
    @Bean
    @ConditionalOnMissingBean
    public DatabaseInitializer databaseInitializer(DataSource dataSource) {
        return new DatabaseInitializer(dataSource);
    }
}
```

### @AutoConfigureOrder
**Package**: `org.springframework.boot.autoconfigure`

Specifies the order in which auto-configuration classes should be applied.

```java
@Configuration
@AutoConfigureOrder(Ordered.HIGHEST_PRECEDENCE)
public class SecurityAutoConfig {
    // This configuration will be processed with highest priority
}
```

### @EnableConfigurationProperties
**Package**: `org.springframework.boot.context.properties`

Enables support for `@ConfigurationProperties` annotated beans.

```java
@Configuration
@EnableConfigurationProperties({AppProperties.class, DatabaseProperties.class})
public class PropertiesConfig {
    
    @Autowired
    private AppProperties appProperties;
    
    @Bean
    public ServiceClient serviceClient() {
        return new ServiceClient(appProperties.getApiUrl(), 
                                appProperties.getApiKey());
    }
}
```

---

## Conditional Annotations

### @ConditionalOnProperty
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that checks if specified properties have a specific value.

```java
@Component
@ConditionalOnProperty(
    name = "feature.email.enabled",
    havingValue = "true",
    matchIfMissing = false
)
public class EmailFeature {
    // This bean is only created if feature.email.enabled=true
}

@Configuration
@ConditionalOnProperty(
    prefix = "app.cache",
    name = {"type", "enabled"},
    havingValue = "redis"
)
public class RedisCacheConfig {
    @Bean
    public CacheManager cacheManager() {
        return new RedisCacheManager();
    }
}
```

### @ConditionalOnClass
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that only matches when specified classes are on the classpath.

```java
@Configuration
@ConditionalOnClass({DataSource.class, JdbcTemplate.class})
public class JdbcConfig {
    
    @Bean
    @ConditionalOnMissingBean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}

@Service
@ConditionalOnClass(name = "com.mongodb.MongoClient")
public class MongoService {
    // Only created if MongoDB driver is on classpath
}
```

### @ConditionalOnMissingClass
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that only matches when specified classes are not on the classpath.

```java
@Configuration
@ConditionalOnMissingClass("org.springframework.data.redis.core.RedisTemplate")
public class InMemoryCacheConfig {
    
    @Bean
    public CacheManager cacheManager() {
        // Use in-memory cache when Redis is not available
        return new ConcurrentMapCacheManager("default");
    }
}
```

### @ConditionalOnBean
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that only matches when specified beans are present in the BeanFactory.

```java
@Configuration
public class ConditionalBeanConfig {
    
    @Bean
    @ConditionalOnBean(DataSource.class)
    public DatabaseHealthIndicator databaseHealthIndicator(DataSource dataSource) {
        return new DatabaseHealthIndicator(dataSource);
    }
    
    @Bean
    @ConditionalOnBean(name = "primaryDataSource")
    public DataMigrator dataMigrator() {
        return new DataMigrator();
    }
    
    @Bean
    @ConditionalOnBean(annotation = EnableCaching.class)
    public CacheMetrics cacheMetrics() {
        return new CacheMetrics();
    }
}
```

### @ConditionalOnMissingBean
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that only matches when specified beans are not present in the BeanFactory.

```java
@Configuration
public class DefaultBeansConfig {
    
    @Bean
    @ConditionalOnMissingBean
    public RestTemplate restTemplate() {
        // Only create if no other RestTemplate bean exists
        return new RestTemplateBuilder()
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(5))
            .build();
    }
    
    @Bean
    @ConditionalOnMissingBean(type = "com.example.CustomService")
    public DefaultService defaultService() {
        return new DefaultService();
    }
}
```

### @ConditionalOnExpression
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that evaluates a SpEL expression.

```java
@Component
@ConditionalOnExpression("${app.feature.enabled:false} and '${app.env}' == 'production'")
public class ProductionFeature {
    // Only enabled in production when feature flag is true
}

@Bean
@ConditionalOnExpression("#{systemProperties['os.name'].toLowerCase().contains('linux')}")
public LinuxService linuxService() {
    return new LinuxService();
}
```

### @ConditionalOnWebApplication
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that matches when the application is a web application.

```java
@Configuration
@ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)
public class WebMvcConfig {
    
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                    .allowedOrigins("*")
                    .allowedMethods("*");
            }
        };
    }
}

@Configuration
@ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.REACTIVE)
public class WebFluxConfig {
    // Configuration for reactive web applications
}
```

### @ConditionalOnNotWebApplication
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that matches when the application is not a web application.

```java
@Component
@ConditionalOnNotWebApplication
public class CommandLineProcessor {
    
    @EventListener(ApplicationReadyEvent.class)
    public void processCommandLine() {
        // Logic for non-web applications
        System.out.println("Running in console mode");
    }
}
```

### @ConditionalOnResource
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that only matches when specified resources are available.

```java
@Configuration
@ConditionalOnResource(resources = "classpath:hazelcast.xml")
public class HazelcastConfig {
    
    @Bean
    public HazelcastInstance hazelcastInstance() {
        return Hazelcast.newHazelcastInstance();
    }
}
```

### @ConditionalOnJava
**Package**: `org.springframework.boot.autoconfigure.condition`

Condition that matches based on the JVM version.

```java
@Configuration
@ConditionalOnJava(JavaVersion.ELEVEN)
public class Java11Features {
    
    @Bean
    public HttpClient httpClient() {
        // Use Java 11's built-in HttpClient
        return HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(10))
            .build();
    }
}

@Configuration
@ConditionalOnJava(range = ConditionalOnJava.Range.EQUAL_OR_NEWER, 
                  value = JavaVersion.EIGHT)
public class ModernJavaConfig {
    // Configuration for Java 8+
}
```

---

## Properties and Configuration

### @ConfigurationProperties
**Package**: `org.springframework.boot.context.properties`

Binds and validates external configuration to a properties class.

```java
@Component
@ConfigurationProperties(prefix = "app.server")
@Validated
public class ServerProperties {
    
    @NotNull
    private String host;
    
    @Min(1)
    @Max(65535)
    private int port = 8080;
    
    private Ssl ssl = new Ssl();
    
    @DurationUnit(ChronoUnit.SECONDS)
    private Duration timeout = Duration.ofSeconds(30);
    
    @DataSizeUnit(DataUnit.MEGABYTES)
    private DataSize maxFileSize = DataSize.ofMegabytes(10);
    
    private Map<String, String> headers = new HashMap<>();
    
    private List<String> allowedOrigins = new ArrayList<>();
    
    // Getters and setters
    
    public static class Ssl {
        private boolean enabled;
        private String keyStore;
        private String keyStorePassword;
        
        // Getters and setters
    }
}

// Usage in application.yml:
// app:
//   server:
//     host: localhost
//     port: 8443
//     ssl:
//       enabled: true
//       key-store: classpath:keystore.jks
//       key-store-password: secret
//     timeout: 60s
//     max-file-size: 20MB
//     headers:
//       X-Custom-Header: value
//     allowed-origins:
//       - http://localhost:3000
//       - https://example.com
```

### @ConfigurationPropertiesScan
**Package**: `org.springframework.boot.context.properties`

Enables scanning for `@ConfigurationProperties` classes.

```java
@SpringBootApplication
@ConfigurationPropertiesScan({"com.example.config", "com.example.properties"})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### @ConstructorBinding
**Package**: `org.springframework.boot.context.properties`

Indicates that configuration properties should be bound using constructor parameters (immutable properties).

```java
@ConfigurationProperties(prefix = "app.database")
@ConstructorBinding
public class DatabaseProperties {
    
    private final String url;
    private final String username;
    private final String password;
    private final int maxConnections;
    private final Duration connectionTimeout;
    
    public DatabaseProperties(String url, 
                             String username, 
                             String password,
                             @DefaultValue("10") int maxConnections,
                             @DefaultValue("30s") Duration connectionTimeout) {
        this.url = url;
        this.username = username;
        this.password = password;
        this.maxConnections = maxConnections;
        this.connectionTimeout = connectionTimeout;
    }
    
    // Only getters, no setters (immutable)
    public String getUrl() { return url; }
    public String getUsername() { return username; }
    public String getPassword() { return password; }
    public int getMaxConnections() { return maxConnections; }
    public Duration getConnectionTimeout() { return connectionTimeout; }
}
```

### @DefaultValue
**Package**: `org.springframework.boot.context.properties.bind`

Specifies default values for constructor binding parameters.

```java
@ConfigurationProperties(prefix = "app.api")
@ConstructorBinding
public class ApiProperties {
    
    private final String baseUrl;
    private final int retryCount;
    private final boolean enableCache;
    
    public ApiProperties(
            @DefaultValue("https://api.example.com") String baseUrl,
            @DefaultValue("3") int retryCount,
            @DefaultValue("true") boolean enableCache) {
        this.baseUrl = baseUrl;
        this.retryCount = retryCount;
        this.enableCache = enableCache;
    }
}
```

### @NestedConfigurationProperty
**Package**: `org.springframework.boot.context.properties`

Indicates that a field should be treated as a nested type.

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    
    private String name;
    
    @NestedConfigurationProperty
    private SecurityProperties security = new SecurityProperties();
    
    @NestedConfigurationProperty
    private CacheProperties cache = new CacheProperties();
    
    // Getters and setters
}
```

---

## Actuator Annotations

### @Endpoint
**Package**: `org.springframework.boot.actuate.endpoint.annotation`

Creates a custom actuator endpoint.

```java
@Component
@Endpoint(id = "custom-health")
public class CustomHealthEndpoint {
    
    @ReadOperation
    public Map<String, Object> health() {
        Map<String, Object> health = new HashMap<>();
        health.put("status", "UP");
        health.put("custom", "Service is healthy");
        health.put("timestamp", System.currentTimeMillis());
        return health;
    }
    
    @WriteOperation
    public void updateHealth(@Selector String component, String status) {
        // Update health status for a specific component
    }
    
    @DeleteOperation
    public void resetHealth() {
        // Reset health metrics
    }
}
```

### @WebEndpoint
**Package**: `org.springframework.boot.actuate.endpoint.web.annotation`

Creates a web-specific actuator endpoint (HTTP only).

```java
@Component
@WebEndpoint(id = "features")
public class FeaturesEndpoint {
    
    @ReadOperation
    public Map<String, Boolean> features() {
        Map<String, Boolean> features = new HashMap<>();
        features.put("feature-a", true);
        features.put("feature-b", false);
        return features;
    }
    
    @ReadOperation
    public Map<String, Object> featureDetails(@Selector String name) {
        // Return details for a specific feature
        return Map.of(
            "name", name,
            "enabled", true,
            "description", "Feature " + name
        );
    }
}
```

### @JmxEndpoint
**Package**: `org.springframework.boot.actuate.endpoint.jmx.annotation`

Creates a JMX-specific actuator endpoint.

```java
@Component
@JmxEndpoint(id = "jmx-monitor")
public class JmxMonitorEndpoint {
    
    @ReadOperation
    public Map<String, Object> getMetrics() {
        return Map.of(
            "memory", Runtime.getRuntime().totalMemory(),
            "threads", Thread.activeCount()
        );
    }
}
```

### @ReadOperation / @WriteOperation / @DeleteOperation
**Package**: `org.springframework.boot.actuate.endpoint.annotation`

Marks methods in actuator endpoints for different HTTP operations.

```java
@Component
@Endpoint(id = "cache-manager")
public class CacheManagementEndpoint {
    
    @Autowired
    private CacheManager cacheManager;
    
    @ReadOperation
    public Collection<String> caches() {
        return cacheManager.getCacheNames();
    }
    
    @ReadOperation
    public Object getCacheContent(@Selector String cacheName, @Selector String key) {
        Cache cache = cacheManager.getCache(cacheName);
        return cache != null ? cache.get(key) : null;
    }
    
    @WriteOperation
    public void evictCache(@Selector String cacheName) {
        Cache cache = cacheManager.getCache(cacheName);
        if (cache != null) {
            cache.clear();
        }
    }
    
    @DeleteOperation
    public void removeCache(@Selector String cacheName) {
        // Remove cache implementation
    }
}
```

---

## Spring Boot Test Annotations

### @SpringBootTest
**Package**: `org.springframework.boot.test.context`

Creates an application context for integration testing.

```java
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT,
    properties = {
        "spring.datasource.url=jdbc:h2:mem:testdb",
        "logging.level.com.example=DEBUG"
    }
)
@ActiveProfiles("test")
class ApplicationIntegrationTest {
    
    @LocalServerPort
    private int port;
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    void contextLoads() {
        String response = restTemplate.getForObject(
            "http://localhost:" + port + "/api/health", 
            String.class
        );
        assertThat(response).contains("UP");
    }
}
```

### @DataJpaTest
**Package**: `org.springframework.boot.test.autoconfigure.orm.jpa`

Configures testing for JPA repositories.

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class UserRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    void findByEmail() {
        User user = new User("John", "john@example.com");
        entityManager.persistAndFlush(user);
        
        Optional<User> found = userRepository.findByEmail("john@example.com");
        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("John");
    }
}
```

### @WebMvcTest
**Package**: `org.springframework.boot.test.autoconfigure.web.servlet`

Configures testing for Spring MVC controllers.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void getUser() throws Exception {
        User user = new User(1L, "John", "john@example.com");
        when(userService.findById(1L)).thenReturn(user);
        
        mockMvc.perform(get("/users/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("John"))
            .andExpect(jsonPath("$.email").value("john@example.com"));
    }
}
```

---

## Best Practices Summary

1. **Use @SpringBootApplication**: For main application class
2. **Leverage Auto-Configuration**: Let Spring Boot configure beans automatically
3. **Use @ConfigurationProperties**: For type-safe configuration
4. **Apply Conditional Annotations**: For environment-specific beans
5. **Create Custom Starters**: For reusable auto-configurations
6. **Use Profiles**: For environment-specific configurations
7. **Externalize Configuration**: Use application.yml/properties files
8. **Test with Spring Boot Test**: Use specialized test annotations

## Common Pitfalls to Avoid

- Don't use `@EnableAutoConfiguration` and `@SpringBootApplication` together
- Don't forget to enable configuration properties with `@EnableConfigurationProperties`
- Don't hardcode values that should be in configuration files
- Don't create beans that Spring Boot auto-configures unless necessary
- Don't forget to use `@ActiveProfiles` in tests for profile-specific configurations