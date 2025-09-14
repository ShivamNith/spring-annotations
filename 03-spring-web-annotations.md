# Spring Web & REST Annotations 🌐

Comprehensive guide to Spring Web MVC and REST annotations for building web applications and RESTful services.

## Table of Contents
- [Controller Annotations](#controller-annotations)
- [Request Mapping Annotations](#request-mapping-annotations)
- [Request Parameter Annotations](#request-parameter-annotations)
- [Response Annotations](#response-annotations)
- [Exception Handling Annotations](#exception-handling-annotations)
- [CORS and Security Headers](#cors-and-security-headers)
- [Session and Cookie Annotations](#session-and-cookie-annotations)
- [Async and Streaming Annotations](#async-and-streaming-annotations)

---

## Controller Annotations

### @RestController
**Package**: `org.springframework.web.bind.annotation`

Combines `@Controller` and `@ResponseBody`, indicating that every method returns a domain object instead of a view.

```java
@RestController
@RequestMapping("/api/users")
public class UserRestController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll(); // Automatically serialized to JSON
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        return userService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User createUser(@RequestBody @Valid User user) {
        return userService.save(user);
    }
}
```

### @Controller
**Package**: `org.springframework.stereotype`

Marks a class as a Spring MVC controller that returns views.

```java
@Controller
@RequestMapping("/users")
public class UserViewController {
    
    @GetMapping
    public String listUsers(Model model) {
        model.addAttribute("users", userService.findAll());
        return "users/list"; // Returns view name
    }
    
    @GetMapping("/new")
    public String newUserForm(Model model) {
        model.addAttribute("user", new User());
        return "users/form";
    }
    
    @PostMapping
    public String saveUser(@ModelAttribute @Valid User user, 
                          BindingResult result) {
        if (result.hasErrors()) {
            return "users/form";
        }
        userService.save(user);
        return "redirect:/users";
    }
}
```

### @ResponseBody
**Package**: `org.springframework.web.bind.annotation`

Indicates that a method return value should be bound to the web response body.

```java
@Controller
@RequestMapping("/api")
public class MixedController {
    
    @GetMapping("/data")
    @ResponseBody
    public Map<String, Object> getData() {
        // This returns JSON, not a view
        return Map.of("status", "success", "data", Arrays.asList(1, 2, 3));
    }
    
    @GetMapping("/page")
    public String getPage(Model model) {
        // This returns a view name
        return "page-template";
    }
}
```

---

## Request Mapping Annotations

### @RequestMapping
**Package**: `org.springframework.web.bind.annotation`

Maps HTTP requests to handler methods of MVC and REST controllers.

```java
@RestController
@RequestMapping("/api/v1/products")
public class ProductController {
    
    @RequestMapping(
        method = RequestMethod.GET,
        produces = MediaType.APPLICATION_JSON_VALUE
    )
    public List<Product> list() {
        return productService.findAll();
    }
    
    @RequestMapping(
        value = "/{id}",
        method = RequestMethod.GET,
        produces = {MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE}
    )
    public Product get(@PathVariable Long id) {
        return productService.findById(id);
    }
    
    @RequestMapping(
        method = RequestMethod.POST,
        consumes = MediaType.APPLICATION_JSON_VALUE,
        produces = MediaType.APPLICATION_JSON_VALUE
    )
    public Product create(@RequestBody Product product) {
        return productService.save(product);
    }
    
    @RequestMapping(
        value = "/search",
        params = "name",
        headers = "X-API-VERSION=1"
    )
    public List<Product> search(@RequestParam String name) {
        return productService.findByName(name);
    }
}
```

### @GetMapping
**Package**: `org.springframework.web.bind.annotation`

Shortcut for `@RequestMapping(method = RequestMethod.GET)`.

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    @GetMapping
    public Page<Order> getAllOrders(Pageable pageable) {
        return orderService.findAll(pageable);
    }
    
    @GetMapping("/{id}")
    public Order getOrder(@PathVariable Long id) {
        return orderService.findById(id);
    }
    
    @GetMapping("/customer/{customerId}")
    public List<Order> getCustomerOrders(@PathVariable Long customerId) {
        return orderService.findByCustomerId(customerId);
    }
    
    @GetMapping(value = "/export", produces = "text/csv")
    public void exportOrders(HttpServletResponse response) throws IOException {
        response.setHeader("Content-Disposition", "attachment; filename=orders.csv");
        orderService.exportToCsv(response.getWriter());
    }
}
```

### @PostMapping
**Package**: `org.springframework.web.bind.annotation`

Shortcut for `@RequestMapping(method = RequestMethod.POST)`.

```java
@RestController
@RequestMapping("/api/articles")
public class ArticleController {
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Article createArticle(@RequestBody @Valid ArticleDto articleDto) {
        return articleService.create(articleDto);
    }
    
    @PostMapping("/bulk")
    public List<Article> createMultiple(@RequestBody List<ArticleDto> articles) {
        return articleService.createBatch(articles);
    }
    
    @PostMapping(value = "/upload", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public Article uploadArticle(@RequestPart("metadata") ArticleDto metadata,
                                 @RequestPart("file") MultipartFile file) {
        return articleService.createWithAttachment(metadata, file);
    }
}
```

### @PutMapping
**Package**: `org.springframework.web.bind.annotation`

Shortcut for `@RequestMapping(method = RequestMethod.PUT)`.

```java
@RestController
@RequestMapping("/api/users")
public class UserUpdateController {
    
    @PutMapping("/{id}")
    public User updateUser(@PathVariable Long id, 
                          @RequestBody @Valid UserDto userDto) {
        return userService.update(id, userDto);
    }
    
    @PutMapping("/{id}/status")
    public User updateStatus(@PathVariable Long id, 
                            @RequestParam UserStatus status) {
        return userService.updateStatus(id, status);
    }
}
```

### @DeleteMapping
**Package**: `org.springframework.web.bind.annotation`

Shortcut for `@RequestMapping(method = RequestMethod.DELETE)`.

```java
@RestController
@RequestMapping("/api/resources")
public class ResourceController {
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteResource(@PathVariable Long id) {
        resourceService.delete(id);
    }
    
    @DeleteMapping
    public DeleteResult deleteMultiple(@RequestParam List<Long> ids) {
        return resourceService.deleteAll(ids);
    }
}
```

### @PatchMapping
**Package**: `org.springframework.web.bind.annotation`

Shortcut for `@RequestMapping(method = RequestMethod.PATCH)`.

```java
@RestController
@RequestMapping("/api/profiles")
public class ProfileController {
    
    @PatchMapping("/{id}")
    public Profile partialUpdate(@PathVariable Long id,
                                @RequestBody Map<String, Object> updates) {
        return profileService.partialUpdate(id, updates);
    }
    
    @PatchMapping("/{id}/avatar")
    public Profile updateAvatar(@PathVariable Long id,
                               @RequestParam MultipartFile avatar) {
        return profileService.updateAvatar(id, avatar);
    }
}
```

---

## Request Parameter Annotations

### @PathVariable
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter to a URI template variable.

```java
@RestController
@RequestMapping("/api")
public class PathVariableController {
    
    @GetMapping("/users/{userId}/posts/{postId}")
    public Post getUserPost(@PathVariable Long userId,
                           @PathVariable Long postId) {
        return postService.findByUserIdAndPostId(userId, postId);
    }
    
    @GetMapping("/categories/{category:[a-z]+}")
    public List<Item> getByCategory(@PathVariable String category) {
        // Regex constraint on path variable
        return itemService.findByCategory(category);
    }
    
    @GetMapping("/{type}/{id}")
    public Resource getResource(@PathVariable Map<String, String> pathVars) {
        String type = pathVars.get("type");
        String id = pathVars.get("id");
        return resourceService.find(type, id);
    }
    
    @GetMapping("/optional/{id}")
    public String optionalPathVar(@PathVariable(required = false) String id) {
        return id != null ? "ID: " + id : "No ID provided";
    }
}
```

### @RequestParam
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter to a web request parameter.

```java
@RestController
@RequestMapping("/api/search")
public class SearchController {
    
    @GetMapping
    public SearchResult search(
            @RequestParam(defaultValue = "") String query,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(required = false) String sort,
            @RequestParam(name = "cat", required = false) List<String> categories) {
        
        return searchService.search(query, page, size, sort, categories);
    }
    
    @GetMapping("/advanced")
    public SearchResult advancedSearch(@RequestParam Map<String, String> allParams) {
        // All request parameters as a map
        return searchService.advancedSearch(allParams);
    }
    
    @GetMapping("/date-range")
    public List<Event> getEvents(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from,
            @RequestParam @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate to) {
        return eventService.findBetween(from, to);
    }
}
```

### @RequestBody
**Package**: `org.springframework.web.bind.annotation`

Binds the HTTP request body to a method parameter.

```java
@RestController
@RequestMapping("/api/data")
public class DataController {
    
    @PostMapping("/single")
    public Response processSingle(@RequestBody @Valid DataDto data) {
        return dataService.process(data);
    }
    
    @PostMapping("/batch")
    public List<Response> processBatch(@RequestBody List<@Valid DataDto> dataList) {
        return dataService.processBatch(dataList);
    }
    
    @PostMapping("/raw")
    public void processRaw(@RequestBody String rawJson) {
        // Process raw JSON string
        dataService.processRaw(rawJson);
    }
    
    @PostMapping("/typed")
    public void processTyped(@RequestBody Map<String, Object> data) {
        // Process as map
        dataService.processMap(data);
    }
}
```

### @RequestHeader
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter to a request header.

```java
@RestController
@RequestMapping("/api/secure")
public class SecureController {
    
    @GetMapping("/data")
    public Data getData(@RequestHeader("X-API-Key") String apiKey,
                       @RequestHeader(value = "X-Request-ID", required = false) String requestId) {
        // Validate API key
        if (!isValidApiKey(apiKey)) {
            throw new UnauthorizedException("Invalid API key");
        }
        return dataService.getData(requestId);
    }
    
    @GetMapping("/headers")
    public Map<String, String> getAllHeaders(@RequestHeader Map<String, String> headers) {
        // All headers as a map
        return headers;
    }
    
    @GetMapping("/multi-value")
    public void processMultiValue(@RequestHeader("Accept") List<MediaType> acceptTypes) {
        // Handle multi-value headers
        acceptTypes.forEach(System.out::println);
    }
}
```

### @CookieValue
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter to an HTTP cookie value.

```java
@RestController
@RequestMapping("/api/session")
public class SessionController {
    
    @GetMapping("/info")
    public SessionInfo getSessionInfo(
            @CookieValue(value = "JSESSIONID", defaultValue = "none") String sessionId,
            @CookieValue(value = "user-preferences", required = false) String preferences) {
        
        return new SessionInfo(sessionId, preferences);
    }
    
    @PostMapping("/preferences")
    public void savePreferences(@RequestBody Preferences prefs,
                               HttpServletResponse response) {
        Cookie cookie = new Cookie("user-preferences", prefs.toJson());
        cookie.setMaxAge(30 * 24 * 60 * 60); // 30 days
        cookie.setPath("/");
        cookie.setHttpOnly(true);
        cookie.setSecure(true);
        response.addCookie(cookie);
    }
}
```

### @ModelAttribute
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter or method return value to a named model attribute.

```java
@Controller
@RequestMapping("/forms")
public class FormController {
    
    @ModelAttribute("categories")
    public List<String> populateCategories() {
        // This method is called for every request handler in this controller
        return categoryService.getAllCategories();
    }
    
    @GetMapping("/product")
    public String showForm(@ModelAttribute("product") Product product) {
        // Product is automatically added to model
        return "product-form";
    }
    
    @PostMapping("/product")
    public String submitForm(@ModelAttribute @Valid Product product,
                            BindingResult result,
                            Model model) {
        if (result.hasErrors()) {
            return "product-form";
        }
        productService.save(product);
        return "redirect:/products";
    }
    
    @ModelAttribute
    public void addAttributes(Model model) {
        model.addAttribute("currentYear", Year.now().getValue());
        model.addAttribute("appVersion", applicationVersion);
    }
}
```

### @RequestPart
**Package**: `org.springframework.web.bind.annotation`

Associates a part of a multipart request with a method parameter.

```java
@RestController
@RequestMapping("/api/files")
public class FileUploadController {
    
    @PostMapping(value = "/upload", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public FileResponse uploadFile(
            @RequestPart("metadata") FileMetadata metadata,
            @RequestPart("file") MultipartFile file,
            @RequestPart(value = "thumbnail", required = false) MultipartFile thumbnail) {
        
        String fileId = fileService.store(file, metadata);
        if (thumbnail != null) {
            fileService.storeThumbnail(fileId, thumbnail);
        }
        
        return new FileResponse(fileId, file.getOriginalFilename());
    }
    
    @PostMapping("/multiple")
    public List<FileResponse> uploadMultiple(
            @RequestPart("files") List<MultipartFile> files,
            @RequestPart("data") @Valid UploadData data) {
        
        return files.stream()
            .map(file -> fileService.store(file, data))
            .collect(Collectors.toList());
    }
}
```

### @MatrixVariable
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter to name-value pairs within a path segment.

```java
@RestController
@RequestMapping("/api/matrix")
@Configuration
public class MatrixVariableController {
    
    // URL: /api/matrix/users/42;name=john;age=25
    @GetMapping("/users/{id}")
    public String getUser(@PathVariable String id,
                         @MatrixVariable String name,
                         @MatrixVariable int age) {
        return String.format("User %s: name=%s, age=%d", id, name, age);
    }
    
    // URL: /api/matrix/filter;brand=nike,adidas;size=M,L
    @GetMapping("/filter")
    public List<Product> filter(
            @MatrixVariable List<String> brand,
            @MatrixVariable List<String> size) {
        return productService.filter(brand, size);
    }
    
    @GetMapping("/products/{category}")
    public List<Product> getProducts(
            @PathVariable String category,
            @MatrixVariable Map<String, String> filters) {
        return productService.findByCategory(category, filters);
    }
}
```

---

## Response Annotations

### @ResponseStatus
**Package**: `org.springframework.web.bind.annotation`

Marks a method or exception class with the status code and reason message.

```java
@RestController
@RequestMapping("/api/items")
public class ItemController {
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Item createItem(@RequestBody Item item) {
        return itemService.create(item);
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteItem(@PathVariable Long id) {
        itemService.delete(id);
    }
    
    @GetMapping("/deprecated")
    @ResponseStatus(value = HttpStatus.GONE, reason = "This endpoint is no longer available")
    public void deprecatedEndpoint() {
        // This endpoint returns 410 GONE
    }
}

@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

### @ResponseHeader
**Package**: `org.springframework.web.bind.annotation` (Not a direct annotation, but achieved through HttpServletResponse or ResponseEntity)

```java
@RestController
@RequestMapping("/api/download")
public class DownloadController {
    
    @GetMapping("/file/{id}")
    public ResponseEntity<Resource> downloadFile(@PathVariable String id) {
        Resource file = fileService.loadAsResource(id);
        return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, 
                   "attachment; filename=\"" + file.getFilename() + "\"")
            .header("X-File-Size", String.valueOf(file.contentLength()))
            .contentType(MediaType.APPLICATION_OCTET_STREAM)
            .body(file);
    }
    
    @GetMapping("/data")
    public ResponseEntity<byte[]> getData() {
        byte[] data = dataService.getData();
        HttpHeaders headers = new HttpHeaders();
        headers.setCacheControl(CacheControl.maxAge(30, TimeUnit.MINUTES));
        headers.setETag("\"" + DigestUtils.md5DigestAsHex(data) + "\"");
        
        return new ResponseEntity<>(data, headers, HttpStatus.OK);
    }
}
```

---

## Exception Handling Annotations

### @ExceptionHandler
**Package**: `org.springframework.web.bind.annotation`

Handles exceptions thrown by request handling methods.

```java
@RestController
@RequestMapping("/api")
public class ApiController {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleResourceNotFound(ResourceNotFoundException ex) {
        return new ErrorResponse("NOT_FOUND", ex.getMessage());
    }
    
    @ExceptionHandler({IllegalArgumentException.class, IllegalStateException.class})
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleBadRequest(Exception ex) {
        return new ErrorResponse("BAD_REQUEST", ex.getMessage());
    }
    
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGenericException(Exception ex, WebRequest request) {
        logger.error("Unexpected error", ex);
        return new ErrorResponse(
            "INTERNAL_ERROR", 
            "An unexpected error occurred",
            request.getDescription(false)
        );
    }
}
```

### @ControllerAdvice / @RestControllerAdvice
**Package**: `org.springframework.web.bind.annotation`

Global exception handler for all controllers.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    private static final Logger logger = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    
    @ExceptionHandler(ValidationException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ValidationErrorResponse handleValidation(ValidationException ex) {
        return new ValidationErrorResponse(ex.getErrors());
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ValidationErrorResponse handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return new ValidationErrorResponse(errors);
    }
    
    @ExceptionHandler(HttpMessageNotReadableException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleHttpMessageNotReadable(HttpMessageNotReadableException ex) {
        return new ErrorResponse("MALFORMED_JSON", "Invalid request body");
    }
    
    @ExceptionHandler(AccessDeniedException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public ErrorResponse handleAccessDenied(AccessDeniedException ex) {
        return new ErrorResponse("ACCESS_DENIED", "You don't have permission to access this resource");
    }
    
    @ExceptionHandler(DataIntegrityViolationException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public ErrorResponse handleDataIntegrityViolation(DataIntegrityViolationException ex) {
        if (ex.getCause() instanceof ConstraintViolationException) {
            return new ErrorResponse("DATA_INTEGRITY", "Database constraint violation");
        }
        return new ErrorResponse("DATA_ERROR", "Database error occurred");
    }
}

@ControllerAdvice(annotations = RestController.class)
public class RestExceptionHandler {
    // Handles exceptions only for @RestController annotated classes
}

@ControllerAdvice(basePackages = "com.example.api")
public class ApiExceptionHandler {
    // Handles exceptions only for controllers in specified package
}
```

---

## CORS and Security Headers

### @CrossOrigin
**Package**: `org.springframework.web.bind.annotation`

Enables Cross-Origin Resource Sharing (CORS) on specific handler classes/methods.

```java
@RestController
@RequestMapping("/api/public")
@CrossOrigin(origins = "http://localhost:3000")
public class PublicApiController {
    
    @GetMapping("/data")
    public List<Data> getData() {
        return dataService.getPublicData();
    }
    
    @CrossOrigin(
        origins = {"http://localhost:3000", "https://app.example.com"},
        methods = {RequestMethod.GET, RequestMethod.POST},
        allowedHeaders = {"Content-Type", "Authorization"},
        exposedHeaders = {"X-Total-Count", "X-Page-Number"},
        allowCredentials = "true",
        maxAge = 3600
    )
    @PostMapping("/submit")
    public Response submitData(@RequestBody Data data) {
        return dataService.process(data);
    }
}

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("*")
            .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
            .allowedHeaders("*")
            .maxAge(3600);
    }
}
```

---

## Session and Cookie Annotations

### @SessionAttributes
**Package**: `org.springframework.web.bind.annotation`

Declares session attributes used by a specific handler.

```java
@Controller
@RequestMapping("/checkout")
@SessionAttributes({"cart", "user"})
public class CheckoutController {
    
    @ModelAttribute("cart")
    public ShoppingCart initializeCart() {
        return new ShoppingCart();
    }
    
    @GetMapping("/add")
    public String addToCart(@RequestParam Long productId,
                           @ModelAttribute("cart") ShoppingCart cart) {
        cart.addItem(productService.findById(productId));
        return "cart-view";
    }
    
    @PostMapping("/complete")
    public String completeOrder(@ModelAttribute("cart") ShoppingCart cart,
                               SessionStatus status) {
        orderService.processOrder(cart);
        status.setComplete(); // Clear session attributes
        return "order-complete";
    }
}
```

### @SessionAttribute
**Package**: `org.springframework.web.bind.annotation`

Binds a method parameter to a session attribute.

```java
@RestController
@RequestMapping("/api/user")
public class UserSessionController {
    
    @GetMapping("/profile")
    public UserProfile getProfile(@SessionAttribute("userId") Long userId) {
        return userService.getProfile(userId);
    }
    
    @GetMapping("/preferences")
    public Preferences getPreferences(
            @SessionAttribute(value = "preferences", required = false) Preferences prefs) {
        return prefs != null ? prefs : new Preferences();
    }
}
```

---

## Async and Streaming Annotations

### @Async (Used with Controllers)
**Package**: `org.springframework.scheduling.annotation`

```java
@RestController
@RequestMapping("/api/async")
public class AsyncController {
    
    @GetMapping("/deferred")
    public DeferredResult<String> getDeferredResult() {
        DeferredResult<String> result = new DeferredResult<>(5000L);
        
        CompletableFuture.supplyAsync(() -> {
            // Long running task
            return processData();
        }).whenComplete((data, throwable) -> {
            if (throwable != null) {
                result.setErrorResult(throwable);
            } else {
                result.setResult(data);
            }
        });
        
        return result;
    }
    
    @GetMapping("/callable")
    public Callable<List<Item>> getCallableResult() {
        return () -> {
            // This runs in a separate thread
            Thread.sleep(2000);
            return itemService.getExpensiveItems();
        };
    }
    
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> streamEvents() {
        return Flux.interval(Duration.ofSeconds(1))
            .map(sequence -> ServerSentEvent.<String>builder()
                .id(String.valueOf(sequence))
                .event("periodic-event")
                .data("Event " + sequence)
                .build());
    }
}
```

### ResponseBodyEmitter and SseEmitter
```java
@RestController
@RequestMapping("/api/streaming")
public class StreamingController {
    
    @GetMapping("/events")
    public SseEmitter streamSse() {
        SseEmitter emitter = new SseEmitter(60000L);
        
        ExecutorService executor = Executors.newSingleThreadExecutor();
        executor.execute(() -> {
            try {
                for (int i = 0; i < 10; i++) {
                    emitter.send(SseEmitter.event()
                        .name("message")
                        .data("Event " + i)
                        .id(String.valueOf(i)));
                    Thread.sleep(1000);
                }
                emitter.complete();
            } catch (Exception ex) {
                emitter.completeWithError(ex);
            }
        });
        executor.shutdown();
        
        return emitter;
    }
    
    @GetMapping("/download")
    public ResponseBodyEmitter download() {
        ResponseBodyEmitter emitter = new ResponseBodyEmitter();
        
        CompletableFuture.runAsync(() -> {
            try {
                for (int i = 0; i < 100; i++) {
                    emitter.send("Data chunk " + i + "\n");
                    Thread.sleep(100);
                }
                emitter.complete();
            } catch (Exception ex) {
                emitter.completeWithError(ex);
            }
        });
        
        return emitter;
    }
}
```

---

## Best Practices Summary

1. **Use Specific Mapping Annotations**: Use `@GetMapping`, `@PostMapping`, etc., instead of generic `@RequestMapping`
2. **Validate Input**: Always use `@Valid` with `@RequestBody` for validation
3. **Handle Exceptions Globally**: Use `@RestControllerAdvice` for centralized exception handling
4. **Use ResponseEntity**: For fine-grained control over HTTP response
5. **RESTful URLs**: Design URLs to be resource-oriented and hierarchical
6. **Content Negotiation**: Support multiple media types when appropriate
7. **CORS Configuration**: Configure CORS globally rather than per-controller when possible
8. **Async Processing**: Use async endpoints for long-running operations

## Common Pitfalls to Avoid

- Don't mix `@Controller` and `@RestController` responsibilities
- Don't forget to validate request bodies with `@Valid`
- Don't ignore proper HTTP status codes
- Don't expose sensitive information in error messages
- Don't forget to handle multipart file size limits
- Don't use synchronous processing for long-running tasks