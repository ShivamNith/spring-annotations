# Core Spring Annotations 🌱

Core annotations that form the foundation of Spring Framework's Inversion of Control (IoC) and Dependency Injection (DI).

## Table of Contents
- [Component Scanning Annotations](#component-scanning-annotations)
- [Dependency Injection Annotations](#dependency-injection-annotations)
- [Configuration Annotations](#configuration-annotations)
- [Scope and Lifecycle Annotations](#scope-and-lifecycle-annotations)
- [Property Annotations](#property-annotations)

---

## Component Scanning Annotations

### @Component
**Package**: `org.springframework.stereotype`

Marks a class as a Spring-managed component. This is a generic stereotype for any Spring-managed component.

```java
@Component
public class EmailService {
    public void sendEmail(String to, String message) {
        System.out.println("Sending email to: " + to);
    }
}
```

**Key Points**:
- Base annotation for all Spring stereotypes
- Automatically detected during classpath scanning
- Can specify a custom bean name: `@Component("customName")`

### @Service
**Package**: `org.springframework.stereotype`

Specialization of `@Component` for service layer classes containing business logic.

```java
@Service
public class UserService {
    
    @Autowired
    private UserRepository userRepository;
    
    public User findUserById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException("User not found"));
    }
    
    @Transactional
    public User createUser(UserDto userDto) {
        User user = new User();
        user.setName(userDto.getName());
        user.setEmail(userDto.getEmail());
        return userRepository.save(user);
    }
}
```

**Best Practices**:
- Use for classes containing business logic
- Keep services stateless
- Handle transactions at service layer

### @Repository
**Package**: `org.springframework.stereotype`

Marks a class as a Data Access Object (DAO). Provides automatic exception translation for database-related exceptions.

```java
@Repository
public class UserRepository {
    
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    public User findById(Long id) {
        String sql = "SELECT * FROM users WHERE id = ?";
        return jdbcTemplate.queryForObject(sql, new Object[]{id}, 
            (rs, rowNum) -> {
                User user = new User();
                user.setId(rs.getLong("id"));
                user.setName(rs.getString("name"));
                user.setEmail(rs.getString("email"));
                return user;
            });
    }
    
    public void save(User user) {
        String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
        jdbcTemplate.update(sql, user.getName(), user.getEmail());
    }
}
```

**Benefits**:
- Automatic persistence exception translation
- Makes unchecked exceptions from data access technologies consistent
- Clear semantic meaning for data access layer

### @Controller
**Package**: `org.springframework.stereotype`

Marks a class as a Spring MVC controller for handling web requests.

```java
@Controller
@RequestMapping("/users")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findUserById(id);
        model.addAttribute("user", user);
        return "user-detail"; // Returns view name
    }
    
    @PostMapping("/create")
    public String createUser(@ModelAttribute UserDto userDto) {
        userService.createUser(userDto);
        return "redirect:/users";
    }
}
```

---

## Dependency Injection Annotations

### @Autowired
**Package**: `org.springframework.beans.factory.annotation`

Marks a constructor, field, setter method, or config method for automatic dependency injection.

```java
@Service
public class OrderService {
    
    // Field injection (not recommended for required dependencies)
    @Autowired
    private EmailService emailService;
    
    private final PaymentService paymentService;
    private ShippingService shippingService;
    
    // Constructor injection (recommended for required dependencies)
    @Autowired
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
    
    // Setter injection (good for optional dependencies)
    @Autowired(required = false)
    public void setShippingService(ShippingService shippingService) {
        this.shippingService = shippingService;
    }
    
    // Method injection
    @Autowired
    public void configure(ConfigService configService, 
                         LoggingService loggingService) {
        // Configuration logic
    }
}
```

**Attributes**:
- `required`: Whether the dependency is required (default: true)

**Best Practices**:
- Prefer constructor injection for required dependencies
- Use setter injection for optional dependencies
- Avoid field injection in production code (makes testing harder)

### @Qualifier
**Package**: `org.springframework.beans.factory.annotation`

Used with `@Autowired` to specify which bean to inject when multiple beans of the same type exist.

```java
@Component
public class NotificationService {
    
    @Autowired
    @Qualifier("emailNotification")
    private NotificationSender emailSender;
    
    @Autowired
    @Qualifier("smsNotification")
    private NotificationSender smsSender;
}

@Component("emailNotification")
public class EmailNotificationSender implements NotificationSender {
    public void send(String message) {
        System.out.println("Sending email: " + message);
    }
}

@Component("smsNotification")
public class SmsNotificationSender implements NotificationSender {
    public void send(String message) {
        System.out.println("Sending SMS: " + message);
    }
}
```

### @Primary
**Package**: `org.springframework.context.annotation`

Indicates that a bean should be given preference when multiple candidates qualify for autowiring.

```java
@Component
@Primary
public class PrimaryDataSource implements DataSource {
    // Primary implementation
}

@Component
public class SecondaryDataSource implements DataSource {
    // Secondary implementation
}

@Service
public class DataService {
    @Autowired
    private DataSource dataSource; // PrimaryDataSource will be injected
}
```

### @Resource
**Package**: `javax.annotation` (JSR-250)

Standard Java annotation for dependency injection. Can be used by name or by type.

```java
@Service
public class BookService {
    
    // Injection by name
    @Resource(name = "bookRepository")
    private Repository repository;
    
    // Injection by type (if name not specified)
    @Resource
    private AuthorService authorService;
}
```

### @Inject
**Package**: `javax.inject` (JSR-330)

Standard Java annotation for dependency injection, similar to `@Autowired`.

```java
@Service
public class ProductService {
    
    @Inject
    private ProductRepository productRepository;
    
    @Inject
    @Named("premiumShipping") // Similar to @Qualifier
    private ShippingService shippingService;
}
```

---

## Configuration Annotations

### @Configuration
**Package**: `org.springframework.context.annotation`

Indicates that a class declares one or more `@Bean` methods and may be processed by the Spring container.

```java
@Configuration
public class AppConfig {
    
    @Bean
    public DataSource dataSource() {
        HikariDataSource dataSource = new HikariDataSource();
        dataSource.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        dataSource.setUsername("root");
        dataSource.setPassword("password");
        dataSource.setMaximumPoolSize(10);
        return dataSource;
    }
    
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
    
    @Bean
    @Profile("dev")
    public EmailService mockEmailService() {
        return new MockEmailService();
    }
    
    @Bean
    @Profile("prod")
    public EmailService realEmailService() {
        return new SmtpEmailService();
    }
}
```

### @Bean
**Package**: `org.springframework.context.annotation`

Indicates that a method produces a bean to be managed by the Spring container.

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Bean(name = "customObjectMapper")
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        return mapper;
    }
    
    @Bean(initMethod = "init", destroyMethod = "cleanup")
    public ConnectionPool connectionPool() {
        return new ConnectionPool();
    }
}
```

**Attributes**:
- `name`: Custom bean name(s)
- `initMethod`: Method to call after initialization
- `destroyMethod`: Method to call before destruction
- `autowireCandidate`: Whether the bean is a candidate for autowiring

### @Import
**Package**: `org.springframework.context.annotation`

Imports one or more configuration classes.

```java
@Configuration
@Import({DataSourceConfig.class, SecurityConfig.class, WebConfig.class})
public class MainConfig {
    // Main configuration
}

// Can also import using ImportSelector
@Configuration
@Import(MyImportSelector.class)
public class ConditionalConfig {
}

public class MyImportSelector implements ImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        // Logic to determine which configurations to import
        return new String[] {"com.example.Config1", "com.example.Config2"};
    }
}
```

### @ImportResource
**Package**: `org.springframework.context.annotation`

Imports Spring XML configuration files into a Java configuration class.

```java
@Configuration
@ImportResource({"classpath:beans.xml", "classpath:security-context.xml"})
public class XmlIntegrationConfig {
    // Java-based configuration that integrates with XML configs
}
```

### @ComponentScan
**Package**: `org.springframework.context.annotation`

Configures component scanning directives for use with `@Configuration` classes.

```java
@Configuration
@ComponentScan(
    basePackages = {"com.example.service", "com.example.repository"},
    excludeFilters = @ComponentScan.Filter(
        type = FilterType.REGEX,
        pattern = "com.example.service.legacy.*"
    ),
    includeFilters = @ComponentScan.Filter(
        type = FilterType.ANNOTATION,
        classes = CustomAnnotation.class
    )
)
public class ScanConfig {
}
```

---

## Scope and Lifecycle Annotations

### @Scope
**Package**: `org.springframework.context.annotation`

Specifies the scope of a bean (singleton, prototype, request, session, etc.).

```java
@Component
@Scope("prototype")
public class PrototypeBean {
    private String id = UUID.randomUUID().toString();
    
    public String getId() {
        return id;
    }
}

@Component
@Scope(value = WebApplicationContext.SCOPE_SESSION, 
       proxyMode = ScopedProxyMode.TARGET_CLASS)
public class UserSession {
    private String username;
    private List<String> cart = new ArrayList<>();
    
    // Session-scoped bean
}

@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.INTERFACES)
public class RequestData {
    // Request-scoped bean
}
```

**Common Scopes**:
- `singleton` (default): One instance per Spring container
- `prototype`: New instance every time bean is requested
- `request`: One instance per HTTP request (web apps)
- `session`: One instance per HTTP session (web apps)
- `application`: One instance per ServletContext (web apps)

### @PostConstruct
**Package**: `javax.annotation` (JSR-250)

Marks a method to be executed after dependency injection is complete.

```java
@Service
public class CacheService {
    
    private Map<String, Object> cache;
    
    @PostConstruct
    public void initialize() {
        cache = new HashMap<>();
        // Load initial cache data
        loadCacheFromDatabase();
        System.out.println("Cache initialized with " + cache.size() + " entries");
    }
    
    private void loadCacheFromDatabase() {
        // Load data
    }
}
```

### @PreDestroy
**Package**: `javax.annotation` (JSR-250)

Marks a method to be executed before the bean is destroyed.

```java
@Component
public class ResourceManager {
    
    private ExecutorService executorService;
    private Connection dbConnection;
    
    @PostConstruct
    public void init() {
        executorService = Executors.newFixedThreadPool(10);
        // Initialize database connection
    }
    
    @PreDestroy
    public void cleanup() {
        // Clean up resources
        if (executorService != null) {
            executorService.shutdown();
            try {
                if (!executorService.awaitTermination(60, TimeUnit.SECONDS)) {
                    executorService.shutdownNow();
                }
            } catch (InterruptedException e) {
                executorService.shutdownNow();
            }
        }
        
        if (dbConnection != null) {
            try {
                dbConnection.close();
            } catch (SQLException e) {
                // Log error
            }
        }
    }
}
```

### @Lazy
**Package**: `org.springframework.context.annotation`

Indicates that a bean should be lazily initialized.

```java
@Service
@Lazy
public class ExpensiveService {
    
    public ExpensiveService() {
        // Expensive initialization
        System.out.println("ExpensiveService initialized");
    }
}

@Component
public class ClientService {
    
    @Autowired
    @Lazy
    private ExpensiveService expensiveService; // Proxy injected, actual bean created on first use
    
    public void useExpensiveService() {
        // ExpensiveService is initialized here on first call
        expensiveService.doSomething();
    }
}
```

### @DependsOn
**Package**: `org.springframework.context.annotation`

Specifies that a bean depends on other beans being initialized first.

```java
@Component
@DependsOn({"databaseInitializer", "cacheManager"})
public class ApplicationService {
    // This bean will be created after databaseInitializer and cacheManager
}

@Component("databaseInitializer")
public class DatabaseInitializer {
    @PostConstruct
    public void init() {
        // Initialize database schema
    }
}
```

---

## Property Annotations

### @Value
**Package**: `org.springframework.beans.factory.annotation`

Injects values from properties files or expressions.

```java
@Component
public class AppSettings {
    
    // Inject simple value
    @Value("${app.name}")
    private String appName;
    
    // With default value
    @Value("${app.timeout:5000}")
    private int timeout;
    
    // SpEL expression
    @Value("#{systemProperties['user.home']}")
    private String userHome;
    
    // List from properties
    @Value("#{'${app.servers}'.split(',')}")
    private List<String> servers;
    
    // Inject from another bean
    @Value("#{appConfig.maxConnections}")
    private int maxConnections;
    
    // Complex SpEL
    @Value("#{T(java.lang.Math).random() * 100.0}")
    private double randomNumber;
    
    // Conditional expression
    @Value("#{systemProperties['os.name'].contains('Windows') ? 'C:/temp' : '/tmp'}")
    private String tempDir;
}
```

### @PropertySource
**Package**: `org.springframework.context.annotation`

Adds property sources to the Spring Environment.

```java
@Configuration
@PropertySource("classpath:application.properties")
@PropertySource(value = "classpath:database.properties", ignoreResourceNotFound = true)
@PropertySource(value = "file:${user.home}/app.properties", ignoreResourceNotFound = true)
public class PropertiesConfig {
    
    @Autowired
    private Environment env;
    
    @Bean
    public DataSource dataSource() {
        HikariDataSource dataSource = new HikariDataSource();
        dataSource.setJdbcUrl(env.getProperty("db.url"));
        dataSource.setUsername(env.getProperty("db.username"));
        dataSource.setPassword(env.getProperty("db.password"));
        return dataSource;
    }
}
```

### @PropertySources
**Package**: `org.springframework.context.annotation`

Container annotation for multiple `@PropertySource` annotations.

```java
@Configuration
@PropertySources({
    @PropertySource("classpath:default.properties"),
    @PropertySource("classpath:override.properties"),
    @PropertySource(value = "file:${CONFIG_PATH}/custom.properties", 
                   ignoreResourceNotFound = true)
})
public class MultiPropertyConfig {
}
```

---

## Advanced Component Annotations

### @Profile
**Package**: `org.springframework.context.annotation`

Indicates that a component is eligible for registration when specified profiles are active.

```java
@Configuration
@Profile("development")
public class DevConfig {
    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .build();
    }
}

@Configuration
@Profile("production")
public class ProdConfig {
    @Bean
    public DataSource dataSource() {
        // Production database configuration
        return new HikariDataSource();
    }
}

@Service
@Profile("!test") // Active when 'test' profile is NOT active
public class EmailService {
    // Real email service
}

@Service
@Profile({"dev", "test"}) // Active for both dev and test profiles
public class MockEmailService {
    // Mock implementation
}
```

### @Conditional
**Package**: `org.springframework.context.annotation`

Indicates that a component is only eligible for registration when all specified conditions match.

```java
@Configuration
public class ConditionalConfig {
    
    @Bean
    @Conditional(OnWindowsCondition.class)
    public FileService windowsFileService() {
        return new WindowsFileService();
    }
    
    @Bean
    @Conditional(OnLinuxCondition.class)
    public FileService linuxFileService() {
        return new LinuxFileService();
    }
}

public class OnWindowsCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return System.getProperty("os.name").toLowerCase().contains("windows");
    }
}
```

---

## Best Practices Summary

1. **Use Constructor Injection**: Prefer constructor injection for required dependencies
2. **Avoid Field Injection**: Makes testing difficult and hides dependencies
3. **Use Meaningful Names**: Give beans descriptive names for clarity
4. **Leverage Stereotypes**: Use `@Service`, `@Repository`, etc., for semantic clarity
5. **Profile Your Configurations**: Use profiles for environment-specific beans
6. **Lazy Loading**: Use `@Lazy` for expensive beans that aren't always needed
7. **Proper Cleanup**: Always use `@PreDestroy` for resource cleanup
8. **Externalize Configuration**: Use `@Value` and property files for configuration

## Common Pitfalls to Avoid

- Don't use `@Autowired` on fields in tests (use constructor injection)
- Don't forget `@ComponentScan` when using component annotations
- Don't mix XML and annotation configuration unnecessarily
- Don't create circular dependencies
- Don't forget to handle `null` when using `@Autowired(required = false)`