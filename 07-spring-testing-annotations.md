# Spring Testing Annotations 🧪

Comprehensive guide to Spring testing annotations for unit tests, integration tests, and test configuration.

## Table of Contents
- [Core Testing Annotations](#core-testing-annotations)
- [Spring Boot Test Annotations](#spring-boot-test-annotations)
- [Web Layer Testing](#web-layer-testing)
- [Data Layer Testing](#data-layer-testing)
- [Mocking and Test Doubles](#mocking-and-test-doubles)
- [Test Configuration](#test-configuration)
- [Test Utilities](#test-utilities)

---

## Core Testing Annotations

### @SpringBootTest
**Package**: `org.springframework.boot.test.context`

Creates a complete application context for integration testing.

```java
@SpringBootTest
class ApplicationIntegrationTest {
    
    @Autowired
    private ApplicationContext context;
    
    @Test
    void contextLoads() {
        assertThat(context).isNotNull();
    }
}

@SpringBootTest(
    classes = {TestConfig.class},
    properties = {
        "spring.datasource.url=jdbc:h2:mem:testdb",
        "app.feature.enabled=true"
    },
    webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT
)
@ActiveProfiles("test")
class FullIntegrationTest {
    
    @LocalServerPort
    private int port;
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    void testEndpoint() {
        String url = "http://localhost:" + port + "/api/test";
        ResponseEntity<String> response = restTemplate.getForEntity(url, String.class);
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
}

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.MOCK)
@AutoConfigureMockMvc
class MockMvcIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void testController() throws Exception {
        mockMvc.perform(get("/api/users"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON));
    }
}
```

### @ExtendWith
**Package**: `org.junit.jupiter.api.extension` (JUnit 5)

Registers extensions for tests.

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = TestConfig.class)
class SpringExtensionTest {
    
    @Autowired
    private UserService userService;
    
    @Test
    void testService() {
        assertThat(userService).isNotNull();
    }
}

@ExtendWith(MockitoExtension.class)
class MockitoTest {
    
    @Mock
    private UserRepository userRepository;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void testWithMocks() {
        when(userRepository.findById(1L)).thenReturn(Optional.of(new User()));
        User user = userService.findById(1L);
        assertThat(user).isNotNull();
    }
}
```

### @RunWith (JUnit 4)
**Package**: `org.junit.runner`

Specifies the test runner (JUnit 4).

```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class JUnit4Test {
    
    @Autowired
    private ApplicationContext context;
    
    @Test
    public void contextLoads() {
        assertNotNull(context);
    }
}
```

---

## Spring Boot Test Annotations

### @WebMvcTest
**Package**: `org.springframework.boot.test.autoconfigure.web.servlet`

Tests Spring MVC controllers with minimal configuration.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetUser() throws Exception {
        User user = new User(1L, "John", "john@example.com");
        when(userService.findById(1L)).thenReturn(user);
        
        mockMvc.perform(get("/users/1")
                .accept(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").value("John"))
            .andExpect(jsonPath("$.email").value("john@example.com"));
    }
    
    @Test
    void testCreateUser() throws Exception {
        User user = new User(null, "Jane", "jane@example.com");
        User savedUser = new User(2L, "Jane", "jane@example.com");
        
        when(userService.save(any(User.class))).thenReturn(savedUser);
        
        mockMvc.perform(post("/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {
                        "name": "Jane",
                        "email": "jane@example.com"
                    }
                    """))
            .andExpect(status().isCreated())
            .andExpect(header().string("Location", "/users/2"))
            .andExpect(jsonPath("$.id").value(2));
    }
    
    @Test
    @WithMockUser(roles = "ADMIN")
    void testDeleteUser() throws Exception {
        doNothing().when(userService).deleteById(1L);
        
        mockMvc.perform(delete("/users/1"))
            .andExpect(status().isNoContent());
        
        verify(userService, times(1)).deleteById(1L);
    }
}
```

### @DataJpaTest
**Package**: `org.springframework.boot.test.autoconfigure.orm.jpa`

Tests JPA repositories with an embedded database.

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class UserRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    void testFindByEmail() {
        // Given
        User user = new User();
        user.setName("John");
        user.setEmail("john@example.com");
        entityManager.persistAndFlush(user);
        
        // When
        Optional<User> found = userRepository.findByEmail("john@example.com");
        
        // Then
        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("John");
    }
    
    @Test
    @Sql("/test-data.sql")
    void testWithSqlScript() {
        List<User> users = userRepository.findAll();
        assertThat(users).hasSize(3);
    }
    
    @Test
    @Rollback(false)
    void testPersistence() {
        User user = new User();
        user.setName("Jane");
        user.setEmail("jane@example.com");
        
        User saved = userRepository.save(user);
        assertThat(saved.getId()).isNotNull();
        
        entityManager.clear();
        
        Optional<User> retrieved = userRepository.findById(saved.getId());
        assertThat(retrieved).isPresent();
    }
}
```

### @RestClientTest
**Package**: `org.springframework.boot.test.autoconfigure.web.client`

Tests REST clients with mock responses.

```java
@RestClientTest(ExternalApiClient.class)
class ExternalApiClientTest {
    
    @Autowired
    private ExternalApiClient client;
    
    @Autowired
    private MockRestServiceServer server;
    
    @Test
    void testGetData() {
        // Given
        server.expect(requestTo("https://api.example.com/data"))
            .andExpect(method(HttpMethod.GET))
            .andRespond(withSuccess("""
                {
                    "id": 1,
                    "value": "test"
                }
                """, MediaType.APPLICATION_JSON));
        
        // When
        ApiResponse response = client.getData();
        
        // Then
        assertThat(response.getId()).isEqualTo(1);
        assertThat(response.getValue()).isEqualTo("test");
        
        server.verify();
    }
    
    @Test
    void testPostData() {
        server.expect(requestTo("https://api.example.com/data"))
            .andExpect(method(HttpMethod.POST))
            .andExpect(content().json("""
                {
                    "name": "test"
                }
                """))
            .andRespond(withCreatedEntity(URI.create("/data/1")));
        
        ApiRequest request = new ApiRequest("test");
        URI location = client.createData(request);
        
        assertThat(location.toString()).isEqualTo("/data/1");
    }
}
```

### @JsonTest
**Package**: `org.springframework.boot.test.autoconfigure.json`

Tests JSON serialization and deserialization.

```java
@JsonTest
class UserJsonTest {
    
    @Autowired
    private JacksonTester<User> json;
    
    @Test
    void testSerialize() throws Exception {
        User user = new User(1L, "John", "john@example.com");
        
        JsonContent<User> result = json.write(user);
        
        assertThat(result).extractingJsonPathNumberValue("$.id").isEqualTo(1);
        assertThat(result).extractingJsonPathStringValue("$.name").isEqualTo("John");
        assertThat(result).extractingJsonPathStringValue("$.email")
            .isEqualTo("john@example.com");
        
        assertThat(result).isEqualToJson("/expected-user.json");
    }
    
    @Test
    void testDeserialize() throws Exception {
        String content = """
            {
                "id": 2,
                "name": "Jane",
                "email": "jane@example.com"
            }
            """;
        
        User user = json.parseObject(content);
        
        assertThat(user.getId()).isEqualTo(2L);
        assertThat(user.getName()).isEqualTo("Jane");
        assertThat(user.getEmail()).isEqualTo("jane@example.com");
    }
}
```

### @WebFluxTest
**Package**: `org.springframework.boot.test.autoconfigure.web.reactive`

Tests Spring WebFlux controllers.

```java
@WebFluxTest(ReactiveController.class)
class ReactiveControllerTest {
    
    @Autowired
    private WebTestClient webTestClient;
    
    @MockBean
    private ReactiveService reactiveService;
    
    @Test
    void testGetFlux() {
        when(reactiveService.getItems())
            .thenReturn(Flux.just("Item1", "Item2", "Item3"));
        
        webTestClient.get()
            .uri("/items")
            .exchange()
            .expectStatus().isOk()
            .expectBodyList(String.class)
            .hasSize(3)
            .contains("Item1", "Item2", "Item3");
    }
    
    @Test
    void testGetMono() {
        when(reactiveService.getItem(1L))
            .thenReturn(Mono.just(new Item(1L, "Test Item")));
        
        webTestClient.get()
            .uri("/items/1")
            .exchange()
            .expectStatus().isOk()
            .expectBody(Item.class)
            .value(item -> {
                assertThat(item.getId()).isEqualTo(1L);
                assertThat(item.getName()).isEqualTo("Test Item");
            });
    }
}
```

---

## Web Layer Testing

### @AutoConfigureMockMvc
**Package**: `org.springframework.boot.test.autoconfigure.web.servlet`

Auto-configures MockMvc for testing.

```java
@SpringBootTest
@AutoConfigureMockMvc
class WebLayerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void testWithAuthentication() throws Exception {
        mockMvc.perform(get("/api/secure")
                .with(user("admin").roles("ADMIN")))
            .andExpect(status().isOk());
    }
    
    @Test
    void testWithCsrf() throws Exception {
        mockMvc.perform(post("/api/data")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"name\":\"test\"}")
                .with(csrf()))
            .andExpect(status().isCreated());
    }
    
    @Test
    void testMultipart() throws Exception {
        MockMultipartFile file = new MockMultipartFile(
            "file",
            "test.txt",
            MediaType.TEXT_PLAIN_VALUE,
            "Test content".getBytes()
        );
        
        mockMvc.perform(multipart("/api/upload")
                .file(file)
                .param("description", "Test file"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.filename").value("test.txt"));
    }
}
```

### @AutoConfigureWebTestClient
**Package**: `org.springframework.boot.test.autoconfigure.web.reactive`

Auto-configures WebTestClient for reactive testing.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureWebTestClient
class ReactiveIntegrationTest {
    
    @Autowired
    private WebTestClient webTestClient;
    
    @Test
    void testServerSentEvents() {
        webTestClient.get()
            .uri("/events")
            .accept(MediaType.TEXT_EVENT_STREAM)
            .exchange()
            .expectStatus().isOk()
            .returnResult(String.class)
            .getResponseBody()
            .take(3)
            .collectList()
            .block();
    }
}
```

---

## Data Layer Testing

### @DataMongoTest
**Package**: `org.springframework.boot.test.autoconfigure.data.mongo`

Tests MongoDB repositories.

```java
@DataMongoTest
class UserDocumentRepositoryTest {
    
    @Autowired
    private MongoTemplate mongoTemplate;
    
    @Autowired
    private UserDocumentRepository repository;
    
    @Test
    void testSaveAndFind() {
        UserDocument user = new UserDocument();
        user.setName("John");
        user.setEmail("john@example.com");
        
        repository.save(user);
        
        Optional<UserDocument> found = repository.findByEmail("john@example.com");
        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("John");
    }
}
```

### @DataRedisTest
**Package**: `org.springframework.boot.test.autoconfigure.data.redis`

Tests Redis repositories.

```java
@DataRedisTest
class CacheRepositoryTest {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    @Autowired
    private CacheRepository repository;
    
    @Test
    void testCacheOperations() {
        CacheEntry entry = new CacheEntry("key1", "value1");
        repository.save(entry);
        
        Optional<CacheEntry> retrieved = repository.findById("key1");
        assertThat(retrieved).isPresent();
        assertThat(retrieved.get().getValue()).isEqualTo("value1");
    }
}
```

### @JdbcTest
**Package**: `org.springframework.boot.test.autoconfigure.jdbc`

Tests JDBC-based components.

```java
@JdbcTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class JdbcRepositoryTest {
    
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    @Test
    void testQuery() {
        String sql = "SELECT COUNT(*) FROM users";
        Integer count = jdbcTemplate.queryForObject(sql, Integer.class);
        assertThat(count).isGreaterThanOrEqualTo(0);
    }
    
    @Test
    @Sql({"/schema.sql", "/test-data.sql"})
    void testWithSqlScripts() {
        List<Map<String, Object>> users = jdbcTemplate.queryForList("SELECT * FROM users");
        assertThat(users).isNotEmpty();
    }
}
```

---

## Mocking and Test Doubles

### @MockBean
**Package**: `org.springframework.boot.test.mock.mockito`

Creates and injects Mockito mocks as Spring beans.

```java
@SpringBootTest
class ServiceIntegrationTest {
    
    @MockBean
    private ExternalService externalService;
    
    @Autowired
    private BusinessService businessService;
    
    @Test
    void testWithMockBean() {
        when(externalService.getData()).thenReturn("mocked data");
        
        String result = businessService.processData();
        
        assertThat(result).contains("mocked data");
        verify(externalService, times(1)).getData();
    }
}
```

### @SpyBean
**Package**: `org.springframework.boot.test.mock.mockito`

Creates Mockito spies of existing beans.

```java
@SpringBootTest
class SpyBeanTest {
    
    @SpyBean
    private UserService userService;
    
    @Test
    void testWithSpy() {
        // Real method is called but can be verified
        User user = userService.findById(1L);
        
        verify(userService).findById(1L);
        
        // Can also stub specific methods
        doReturn(new User()).when(userService).findById(2L);
    }
}
```

### @Mock and @InjectMocks
**Package**: `org.mockito`

Standard Mockito annotations for unit testing.

```java
@ExtendWith(MockitoExtension.class)
class UserServiceUnitTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private EmailService emailService;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void testCreateUser() {
        // Given
        User user = new User("John", "john@example.com");
        when(userRepository.save(any(User.class))).thenReturn(user);
        doNothing().when(emailService).sendWelcomeEmail(anyString());
        
        // When
        User created = userService.createUser("John", "john@example.com");
        
        // Then
        assertThat(created.getName()).isEqualTo("John");
        verify(userRepository).save(any(User.class));
        verify(emailService).sendWelcomeEmail("john@example.com");
    }
}
```

---

## Test Configuration

### @TestConfiguration
**Package**: `org.springframework.boot.test.context`

Provides additional beans or overrides for tests.

```java
@TestConfiguration
public class TestConfig {
    
    @Bean
    @Primary
    public Clock testClock() {
        return Clock.fixed(Instant.parse("2023-01-01T00:00:00Z"), ZoneOffset.UTC);
    }
    
    @Bean
    public RestTemplate testRestTemplate() {
        return new RestTemplateBuilder()
            .setConnectTimeout(Duration.ofSeconds(1))
            .setReadTimeout(Duration.ofSeconds(1))
            .build();
    }
}

@SpringBootTest
@Import(TestConfig.class)
class ApplicationTestWithConfig {
    
    @Autowired
    private Clock clock;
    
    @Test
    void testWithFixedClock() {
        Instant now = clock.instant();
        assertThat(now).isEqualTo(Instant.parse("2023-01-01T00:00:00Z"));
    }
}
```

### @TestPropertySource
**Package**: `org.springframework.test.context`

Configures property sources for tests.

```java
@SpringBootTest
@TestPropertySource(
    locations = "classpath:test.properties",
    properties = {
        "app.feature.enabled=true",
        "spring.datasource.url=jdbc:h2:mem:testdb"
    }
)
class PropertySourceTest {
    
    @Value("${app.feature.enabled}")
    private boolean featureEnabled;
    
    @Test
    void testPropertyOverride() {
        assertThat(featureEnabled).isTrue();
    }
}
```

### @ActiveProfiles
**Package**: `org.springframework.test.context`

Activates specific profiles for tests.

```java
@SpringBootTest
@ActiveProfiles({"test", "integration"})
class ProfileBasedTest {
    
    @Autowired
    private DataSource dataSource;
    
    @Test
    void testWithProfiles() {
        // Uses configuration from test and integration profiles
        assertThat(dataSource).isNotNull();
    }
}
```

### @DirtiesContext
**Package**: `org.springframework.test.annotation`

Indicates that the test dirties the application context.

```java
@SpringBootTest
class ContextDirtyingTest {
    
    @Autowired
    private CacheManager cacheManager;
    
    @Test
    @DirtiesContext(methodMode = DirtiesContext.MethodMode.AFTER_METHOD)
    void testThatDirtiesContext() {
        // Test that modifies application context
        cacheManager.getCacheNames().forEach(name -> 
            cacheManager.getCache(name).clear()
        );
    }
    
    @Test
    @DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)
    void anotherTest() {
        // Context will be recreated after this class
    }
}
```

---

## Test Utilities

### @Sql
**Package**: `org.springframework.test.context.jdbc`

Executes SQL scripts for test data setup.

```java
@DataJpaTest
class SqlScriptTest {
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    @Sql("/create-users.sql")
    @Sql(scripts = "/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
    void testWithSqlScripts() {
        List<User> users = userRepository.findAll();
        assertThat(users).hasSize(5);
    }
    
    @Test
    @SqlGroup({
        @Sql(scripts = "/schema.sql", config = @SqlConfig(commentPrefix = "--")),
        @Sql("/test-data.sql")
    })
    void testWithMultipleScripts() {
        // Test with multiple SQL scripts
    }
}
```

### @Commit / @Rollback
**Package**: `org.springframework.test.annotation`

Controls transaction commit/rollback behavior.

```java
@DataJpaTest
class TransactionTest {
    
    @Autowired
    private UserRepository repository;
    
    @Test
    @Rollback(false)
    @Commit
    void testPersistData() {
        User user = new User("John", "john@example.com");
        repository.save(user);
        // Data will be committed to database
    }
    
    @Test
    @Rollback // Default behavior
    void testRollbackData() {
        User user = new User("Jane", "jane@example.com");
        repository.save(user);
        // Data will be rolled back after test
    }
}
```

### @Timed
**Package**: `org.springframework.test.annotation`

Fails test if execution exceeds time limit.

```java
@SpringBootTest
class PerformanceTest {
    
    @Test
    @Timed(millis = 1000)
    void testPerformance() {
        // Test must complete within 1 second
        performExpensiveOperation();
    }
}
```

### @Repeat
**Package**: `org.springframework.test.annotation`

Repeats test execution multiple times.

```java
@SpringBootTest
class RepeatableTest {
    
    @Test
    @Repeat(5)
    void testMultipleTimes() {
        // This test will run 5 times
        // Useful for testing concurrency or random behavior
    }
}
```

---

## Best Practices Summary

1. **Use Appropriate Test Slices**: Use `@WebMvcTest`, `@DataJpaTest` for focused testing
2. **Mock External Dependencies**: Use `@MockBean` for Spring beans
3. **Test Data Management**: Use `@Sql` or `@TestEntityManager` for test data
4. **Profile-Specific Testing**: Use `@ActiveProfiles` for environment-specific tests
5. **Transaction Management**: Understand rollback behavior in tests
6. **Test Isolation**: Use `@DirtiesContext` when needed
7. **Assertion Libraries**: Use AssertJ for readable assertions
8. **Test Naming**: Use descriptive test method names

## Common Pitfalls to Avoid

- Don't use `@SpringBootTest` for unit tests (too heavy)
- Don't forget to mock time-dependent code
- Don't test framework code, test your business logic
- Don't ignore test transaction boundaries
- Don't share mutable test data between tests
- Don't forget to verify mock interactions