# Spring Security Annotations 🔐

Comprehensive guide to Spring Security annotations for authentication, authorization, and method-level security.

## Table of Contents
- [Configuration Annotations](#configuration-annotations)
- [Method Security Annotations](#method-security-annotations)
- [Authentication Annotations](#authentication-annotations)
- [Web Security Annotations](#web-security-annotations)
- [OAuth2 and JWT Annotations](#oauth2-and-jwt-annotations)
- [Security Testing Annotations](#security-testing-annotations)

---

## Configuration Annotations

### @EnableWebSecurity
**Package**: `org.springframework.security.config.annotation.web.configuration`

Enables Spring Security's web security support and provides Spring MVC integration.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/user/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .permitAll()
            )
            .csrf(csrf -> csrf
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
                .maximumSessions(1)
            );
        
        return http.build();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration authConfig) throws Exception {
        return authConfig.getAuthenticationManager();
    }
}
```

### @EnableGlobalMethodSecurity
**Package**: `org.springframework.security.config.annotation.method.configuration`

Enables method-level security annotations.

```java
@Configuration
@EnableWebSecurity
@EnableGlobalMethodSecurity(
    prePostEnabled = true,  // Enables @PreAuthorize and @PostAuthorize
    securedEnabled = true,  // Enables @Secured
    jsr250Enabled = true    // Enables @RolesAllowed
)
public class MethodSecurityConfig extends GlobalMethodSecurityConfiguration {
    
    @Override
    protected MethodSecurityExpressionHandler createExpressionHandler() {
        DefaultMethodSecurityExpressionHandler expressionHandler = 
            new DefaultMethodSecurityExpressionHandler();
        expressionHandler.setPermissionEvaluator(new CustomPermissionEvaluator());
        return expressionHandler;
    }
}
```

### @EnableMethodSecurity
**Package**: `org.springframework.security.config.annotation.method.configuration` (Spring Security 6+)

Modern replacement for @EnableGlobalMethodSecurity.

```java
@Configuration
@EnableMethodSecurity(
    prePostEnabled = true,
    securedEnabled = true,
    jsr250Enabled = true
)
public class MethodSecurityConfig {
    
    @Bean
    public MethodSecurityExpressionHandler methodSecurityExpressionHandler() {
        DefaultMethodSecurityExpressionHandler handler = 
            new DefaultMethodSecurityExpressionHandler();
        handler.setPermissionEvaluator(customPermissionEvaluator());
        return handler;
    }
    
    @Bean
    public PermissionEvaluator customPermissionEvaluator() {
        return new CustomPermissionEvaluator();
    }
}
```

---

## Method Security Annotations

### @PreAuthorize
**Package**: `org.springframework.security.access.prepost`

Performs authorization check before method execution.

```java
@Service
public class DocumentService {
    
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteDocument(Long documentId) {
        // Only ADMIN can delete documents
        documentRepository.deleteById(documentId);
    }
    
    @PreAuthorize("hasAnyRole('USER', 'ADMIN')")
    public Document getDocument(Long documentId) {
        return documentRepository.findById(documentId).orElseThrow();
    }
    
    @PreAuthorize("hasAuthority('WRITE_PRIVILEGE')")
    public Document createDocument(Document document) {
        return documentRepository.save(document);
    }
    
    @PreAuthorize("#username == authentication.principal.username")
    public User getUserProfile(String username) {
        // Users can only access their own profile
        return userRepository.findByUsername(username);
    }
    
    @PreAuthorize("@securityService.hasAccess(#documentId)")
    public Document updateDocument(Long documentId, Document document) {
        // Custom security check via service
        return documentRepository.save(document);
    }
    
    @PreAuthorize("hasRole('ADMIN') or (#document.owner == authentication.name)")
    public void modifyDocument(Document document) {
        // Admin or document owner can modify
        documentRepository.save(document);
    }
    
    @PreAuthorize("hasPermission(#document, 'write')")
    public Document saveDocument(Document document) {
        // Using custom permission evaluator
        return documentRepository.save(document);
    }
}
```

### @PostAuthorize
**Package**: `org.springframework.security.access.prepost`

Performs authorization check after method execution.

```java
@Service
public class UserService {
    
    @PostAuthorize("returnObject.username == authentication.principal.username")
    public User getUser(Long userId) {
        // Check after fetching that user can only see their own data
        return userRepository.findById(userId).orElseThrow();
    }
    
    @PostAuthorize("hasRole('ADMIN') or returnObject.owner == authentication.name")
    public Document getDocument(Long documentId) {
        // Return document only if user is admin or owner
        return documentRepository.findById(documentId).orElseThrow();
    }
    
    @PostAuthorize("@securityService.canView(returnObject)")
    public SensitiveData getSensitiveData(Long id) {
        return sensitiveDataRepository.findById(id).orElseThrow();
    }
}
```

### @PreFilter
**Package**: `org.springframework.security.access.prepost`

Filters collection arguments before method execution.

```java
@Service
public class BulkOperationService {
    
    @PreFilter("hasRole('ADMIN') or filterObject.owner == authentication.name")
    public void deleteDocuments(List<Document> documents) {
        // Only process documents owned by user or if user is admin
        documents.forEach(doc -> documentRepository.delete(doc));
    }
    
    @PreFilter(value = "filterObject.status == 'ACTIVE'", filterTarget = "items")
    public void processItems(List<Item> items, String operation) {
        // Only process active items
        items.forEach(item -> processItem(item, operation));
    }
}
```

### @PostFilter
**Package**: `org.springframework.security.access.prepost`

Filters returned collection after method execution.

```java
@Service
public class DataService {
    
    @PostFilter("filterObject.owner == authentication.name")
    public List<Document> getUserDocuments() {
        // Return only documents owned by current user
        return documentRepository.findAll();
    }
    
    @PostFilter("hasRole('ADMIN') or filterObject.isPublic")
    public List<Article> getArticles() {
        // Return public articles for users, all articles for admin
        return articleRepository.findAll();
    }
    
    @PostFilter("hasPermission(filterObject, 'read')")
    public List<SecureResource> getResources() {
        // Filter based on custom permission evaluator
        return resourceRepository.findAll();
    }
}
```

### @Secured
**Package**: `org.springframework.security.access.annotation`

Specifies security roles allowed to invoke a method.

```java
@Service
public class AdminService {
    
    @Secured("ROLE_ADMIN")
    public void performAdminTask() {
        // Only users with ROLE_ADMIN can execute
    }
    
    @Secured({"ROLE_USER", "ROLE_ADMIN"})
    public void performUserTask() {
        // Users with either ROLE_USER or ROLE_ADMIN can execute
    }
    
    @Secured("IS_AUTHENTICATED_FULLY")
    public void sensitiveOperation() {
        // Requires full authentication (not remember-me)
    }
}
```

### @RolesAllowed
**Package**: `javax.annotation.security` (JSR-250)

Standard Java annotation for role-based security.

```java
@Service
public class StandardSecurityService {
    
    @RolesAllowed("ADMIN")
    public void adminOnly() {
        // JSR-250 standard annotation
    }
    
    @RolesAllowed({"USER", "ADMIN"})
    public void userOrAdmin() {
        // Multiple roles allowed
    }
    
    @PermitAll
    public void publicMethod() {
        // Anyone can access
    }
    
    @DenyAll
    public void nobodyCanAccess() {
        // Method is blocked for everyone
    }
}
```

---

## Authentication Annotations

### @AuthenticationPrincipal
**Package**: `org.springframework.security.core.annotation`

Binds a method parameter to the current authentication principal.

```java
@RestController
@RequestMapping("/api/user")
public class UserController {
    
    @GetMapping("/profile")
    public UserProfile getProfile(@AuthenticationPrincipal UserDetails userDetails) {
        return userService.getProfileByUsername(userDetails.getUsername());
    }
    
    @GetMapping("/custom")
    public UserData getData(@AuthenticationPrincipal CustomUser customUser) {
        // Using custom principal object
        return userService.getUserData(customUser.getId());
    }
    
    @GetMapping("/jwt")
    public UserInfo getInfo(@AuthenticationPrincipal Jwt jwt) {
        // For JWT authentication
        String userId = jwt.getSubject();
        return userService.getUserInfo(userId);
    }
    
    @PutMapping("/settings")
    public void updateSettings(
            @AuthenticationPrincipal(expression = "username") String username,
            @RequestBody Settings settings) {
        // Extract specific field from principal
        userService.updateSettings(username, settings);
    }
}
```

### @CurrentUser (Custom Annotation)
**Package**: Custom

Creating a custom security annotation for cleaner code.

```java
@Target({ElementType.PARAMETER, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@AuthenticationPrincipal
public @interface CurrentUser {
}

@RestController
@RequestMapping("/api")
public class ApiController {
    
    @GetMapping("/me")
    public User getCurrentUser(@CurrentUser User user) {
        // Clean custom annotation
        return user;
    }
}

// Custom annotation with SpEL
@Target({ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@AuthenticationPrincipal(expression = "#this.id")
public @interface CurrentUserId {
}

@GetMapping("/data")
public Data getUserData(@CurrentUserId Long userId) {
    return dataService.getByUserId(userId);
}
```

### @WithMockUser (Testing)
**Package**: `org.springframework.security.test.context.support`

Creates mock authentication for testing.

```java
@SpringBootTest
@AutoConfigureMockMvc
public class SecurityControllerTest {
    
    @Test
    @WithMockUser(username = "admin", roles = {"ADMIN"})
    public void testAdminEndpoint() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
            .andExpect(status().isOk());
    }
    
    @Test
    @WithMockUser(
        username = "user",
        password = "password",
        authorities = {"READ_PRIVILEGE", "WRITE_PRIVILEGE"}
    )
    public void testUserWithAuthorities() throws Exception {
        mockMvc.perform(post("/api/data"))
            .andExpect(status().isOk());
    }
}
```

---

## Web Security Annotations

### @EnableOAuth2Sso
**Package**: `org.springframework.boot.autoconfigure.security.oauth2.client` (Deprecated in newer versions)

Enables OAuth2 Single Sign-On.

```java
@Configuration
@EnableOAuth2Sso
public class OAuth2SsoConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/", "/login**").permitAll()
                .anyRequest().authenticated();
    }
}
```

### @EnableResourceServer
**Package**: `org.springframework.security.oauth2.config.annotation.web.configuration`

Configures application as OAuth2 resource server.

```java
@Configuration
@EnableResourceServer
public class ResourceServerConfig extends ResourceServerConfigurerAdapter {
    
    @Override
    public void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/api/public/**").permitAll()
                .antMatchers("/api/**").authenticated();
    }
    
    @Override
    public void configure(ResourceServerSecurityConfigurer resources) {
        resources.resourceId("api");
    }
}
```

### @EnableAuthorizationServer
**Package**: `org.springframework.security.oauth2.config.annotation.web.configuration`

Configures application as OAuth2 authorization server.

```java
@Configuration
@EnableAuthorizationServer
public class AuthorizationServerConfig extends AuthorizationServerConfigurerAdapter {
    
    @Autowired
    private AuthenticationManager authenticationManager;
    
    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
        clients.inMemory()
            .withClient("client-id")
            .secret(passwordEncoder.encode("client-secret"))
            .authorizedGrantTypes("password", "authorization_code", "refresh_token")
            .scopes("read", "write")
            .accessTokenValiditySeconds(3600)
            .refreshTokenValiditySeconds(86400);
    }
    
    @Override
    public void configure(AuthorizationServerEndpointsConfigurer endpoints) {
        endpoints
            .authenticationManager(authenticationManager)
            .tokenStore(tokenStore())
            .accessTokenConverter(accessTokenConverter());
    }
}
```

---

## OAuth2 and JWT Annotations

### Modern OAuth2 Configuration (Spring Security 5+)

```java
@Configuration
@EnableWebSecurity
public class OAuth2LoginConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth2 -> oauth2
                .loginPage("/login")
                .defaultSuccessUrl("/home")
                .userInfoEndpoint(userInfo -> userInfo
                    .userService(customOAuth2UserService())
                )
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .decoder(jwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            );
        
        return http.build();
    }
    
    @Bean
    public JwtDecoder jwtDecoder() {
        return NimbusJwtDecoder.withJwkSetUri("https://example.com/.well-known/jwks.json")
            .build();
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter authoritiesConverter = 
            new JwtGrantedAuthoritiesConverter();
        authoritiesConverter.setAuthorityPrefix("ROLE_");
        authoritiesConverter.setAuthoritiesClaimName("roles");
        
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authoritiesConverter);
        return converter;
    }
}
```

### JWT Token Service

```java
@Service
public class JwtTokenService {
    
    @Value("${jwt.secret}")
    private String secret;
    
    @Value("${jwt.expiration}")
    private Long expiration;
    
    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("authorities", userDetails.getAuthorities());
        return createToken(claims, userDetails.getUsername());
    }
    
    private String createToken(Map<String, Object> claims, String subject) {
        return Jwts.builder()
            .setClaims(claims)
            .setSubject(subject)
            .setIssuedAt(new Date(System.currentTimeMillis()))
            .setExpiration(new Date(System.currentTimeMillis() + expiration))
            .signWith(SignatureAlgorithm.HS512, secret)
            .compact();
    }
    
    public Boolean validateToken(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
    }
}
```

---

## Security Testing Annotations

### @WithUserDetails
**Package**: `org.springframework.security.test.context.support`

Loads actual user details for testing.

```java
@SpringBootTest
@AutoConfigureMockMvc
public class UserControllerTest {
    
    @Test
    @WithUserDetails("testuser@example.com")
    public void testWithRealUser() throws Exception {
        // Uses UserDetailsService to load actual user
        mockMvc.perform(get("/api/user/profile"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.email").value("testuser@example.com"));
    }
    
    @Test
    @WithUserDetails(value = "admin", userDetailsServiceBeanName = "customUserDetailsService")
    public void testWithCustomService() throws Exception {
        // Uses specific UserDetailsService bean
        mockMvc.perform(delete("/api/admin/user/1"))
            .andExpect(status().isNoContent());
    }
}
```

### @WithAnonymousUser
**Package**: `org.springframework.security.test.context.support`

Runs test as anonymous user.

```java
@Test
@WithAnonymousUser
public void testPublicEndpoint() throws Exception {
    mockMvc.perform(get("/api/public/info"))
        .andExpect(status().isOk());
}

@Test
@WithAnonymousUser
public void testProtectedEndpointAsAnonymous() throws Exception {
    mockMvc.perform(get("/api/user/profile"))
        .andExpect(status().isUnauthorized());
}
```

### @WithSecurityContext
**Package**: `org.springframework.security.test.context.support`

Creates custom security context for testing.

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithMockCustomUserSecurityContextFactory.class)
public @interface WithMockCustomUser {
    String username() default "user";
    String[] roles() default {"USER"};
}

public class WithMockCustomUserSecurityContextFactory 
        implements WithSecurityContextFactory<WithMockCustomUser> {
    
    @Override
    public SecurityContext createSecurityContext(WithMockCustomUser annotation) {
        SecurityContext context = SecurityContextHolder.createEmptyContext();
        
        CustomUser principal = new CustomUser(
            annotation.username(), 
            "password", 
            Arrays.asList(annotation.roles())
        );
        
        Authentication auth = new UsernamePasswordAuthenticationToken(
            principal, "password", principal.getAuthorities()
        );
        
        context.setAuthentication(auth);
        return context;
    }
}

@Test
@WithMockCustomUser(username = "customuser", roles = {"ADMIN", "USER"})
public void testWithCustomAnnotation() throws Exception {
    mockMvc.perform(get("/api/admin/dashboard"))
        .andExpect(status().isOk());
}
```

---

## Custom Permission Evaluator

```java
@Component
public class CustomPermissionEvaluator implements PermissionEvaluator {
    
    @Autowired
    private PermissionService permissionService;
    
    @Override
    public boolean hasPermission(Authentication auth, Object targetDomainObject, Object permission) {
        if (auth == null || targetDomainObject == null || !(permission instanceof String)) {
            return false;
        }
        
        String username = auth.getName();
        String targetType = targetDomainObject.getClass().getSimpleName();
        
        return hasPrivilege(username, targetType, permission.toString());
    }
    
    @Override
    public boolean hasPermission(Authentication auth, Serializable targetId, 
                                String targetType, Object permission) {
        if (auth == null || targetType == null || !(permission instanceof String)) {
            return false;
        }
        
        return hasPrivilege(auth.getName(), targetType, permission.toString());
    }
    
    private boolean hasPrivilege(String username, String targetType, String permission) {
        return permissionService.hasPermission(username, targetType, permission);
    }
}
```

---

## Best Practices Summary

1. **Use Method Security**: Prefer method-level security for fine-grained control
2. **Principle of Least Privilege**: Grant minimum required permissions
3. **Secure by Default**: Deny access by default, explicitly grant permissions
4. **Use Strong Password Encoding**: Always use BCrypt or similar
5. **Implement CSRF Protection**: Enable for state-changing operations
6. **JWT Best Practices**: Use short expiration times and refresh tokens
7. **Audit Security Events**: Log authentication and authorization failures
8. **Test Security**: Write comprehensive security tests

## Common Pitfalls to Avoid

- Don't disable CSRF without understanding implications
- Don't store passwords in plain text
- Don't expose sensitive information in JWT claims
- Don't forget to secure actuator endpoints
- Don't use GET requests for state-changing operations
- Don't ignore security headers (HSTS, CSP, etc.)