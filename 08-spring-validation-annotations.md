# Spring Validation Annotations ✅

Complete guide to validation annotations in Spring for input validation, custom validators, and error handling.

## Table of Contents
- [Bean Validation Annotations (JSR-303/JSR-380)](#bean-validation-annotations)
- [Spring-Specific Validation](#spring-specific-validation)
- [Custom Validation Annotations](#custom-validation-annotations)
- [Validation Groups](#validation-groups)
- [Error Handling](#error-handling)
- [Method Validation](#method-validation)

---

## Bean Validation Annotations

### Basic Validation Annotations

```java
public class UserDto {
    
    @NotNull(message = "ID cannot be null")
    private Long id;
    
    @NotEmpty(message = "Name cannot be empty")
    @NotBlank(message = "Name cannot be blank")
    @Size(min = 2, max = 50, message = "Name must be between 2 and 50 characters")
    private String name;
    
    @Email(message = "Email should be valid")
    @NotBlank(message = "Email is required")
    private String email;
    
    @Pattern(regexp = "^\\+?[1-9]\\d{1,14}$", message = "Invalid phone number")
    private String phoneNumber;
    
    @Min(value = 18, message = "Age must be at least 18")
    @Max(value = 120, message = "Age must not exceed 120")
    private Integer age;
    
    @Positive(message = "Salary must be positive")
    @DecimalMin(value = "1000.00", message = "Minimum salary is 1000")
    @DecimalMax(value = "1000000.00", message = "Maximum salary is 1000000")
    private BigDecimal salary;
    
    @AssertTrue(message = "Terms must be accepted")
    private Boolean termsAccepted;
    
    @AssertFalse(message = "Account should not be locked for new users")
    private Boolean accountLocked;
    
    @Past(message = "Birth date must be in the past")
    @NotNull(message = "Birth date is required")
    private LocalDate birthDate;
    
    @Future(message = "Expiry date must be in the future")
    private LocalDate expiryDate;
    
    @PastOrPresent(message = "Registration date cannot be in the future")
    private LocalDateTime registrationDate;
    
    @FutureOrPresent(message = "Start date cannot be in the past")
    private LocalDateTime startDate;
}
```

### @NotNull / @Null
**Package**: `javax.validation.constraints`

```java
public class Product {
    
    @NotNull(message = "Product ID is required")
    private Long id;
    
    @Null(message = "Created date should be null for new products")
    private LocalDateTime createdDate;
    
    @NotNull(groups = UpdateValidation.class)
    @Null(groups = CreateValidation.class)
    private Long version;
}
```

### @NotEmpty / @NotBlank
**Package**: `javax.validation.constraints` / `org.hibernate.validator.constraints`

```java
public class Article {
    
    @NotEmpty(message = "Title cannot be empty") // Checks not null and size > 0
    private String title;
    
    @NotBlank(message = "Content cannot be blank") // Checks not null, not empty, not whitespace only
    private String content;
    
    @NotEmpty(message = "At least one tag is required")
    private List<String> tags;
    
    @NotEmpty(message = "Metadata cannot be empty")
    private Map<String, String> metadata;
}
```

### @Size
**Package**: `javax.validation.constraints`

```java
public class Comment {
    
    @Size(min = 1, max = 500, message = "Comment must be between 1 and 500 characters")
    private String text;
    
    @Size(min = 1, max = 5, message = "You can attach 1 to 5 images")
    private List<String> imageUrls;
    
    @Size(max = 10, message = "Maximum 10 tags allowed")
    private Set<String> tags;
}
```

### @Pattern
**Package**: `javax.validation.constraints`

```java
public class Account {
    
    @Pattern(regexp = "^[a-zA-Z0-9_]{3,20}$", 
             message = "Username must be 3-20 characters, alphanumeric and underscore only")
    private String username;
    
    @Pattern(regexp = "^(?=.*[0-9])(?=.*[a-z])(?=.*[A-Z])(?=.*[@#$%^&+=])(?=\\S+$).{8,}$",
             message = "Password must be at least 8 characters with uppercase, lowercase, digit and special character")
    private String password;
    
    @Pattern(regexp = "^[A-Z]{2}\\d{6}$", 
             message = "Account number must be 2 uppercase letters followed by 6 digits")
    private String accountNumber;
}
```

### Numeric Validations

```java
public class FinancialData {
    
    @Positive(message = "Amount must be positive")
    private Double amount;
    
    @PositiveOrZero(message = "Balance cannot be negative")
    private BigDecimal balance;
    
    @Negative(message = "Discount must be negative")
    private Double discount;
    
    @NegativeOrZero(message = "Loss cannot be positive")
    private BigDecimal loss;
    
    @Min(value = 0, message = "Quantity cannot be negative")
    @Max(value = 1000, message = "Maximum quantity is 1000")
    private Integer quantity;
    
    @DecimalMin(value = "0.01", inclusive = true, message = "Price must be at least 0.01")
    @DecimalMax(value = "999999.99", inclusive = true, message = "Price cannot exceed 999999.99")
    @Digits(integer = 6, fraction = 2, message = "Price must have max 6 integer and 2 fraction digits")
    private BigDecimal price;
}
```

### Date/Time Validations

```java
public class Event {
    
    @Past(message = "Creation date must be in the past")
    private Date createdDate;
    
    @PastOrPresent(message = "Last modified date cannot be in the future")
    private LocalDateTime lastModified;
    
    @Future(message = "Event date must be in the future")
    private LocalDate eventDate;
    
    @FutureOrPresent(message = "Deadline cannot be in the past")
    private ZonedDateTime deadline;
}
```

---

## Spring-Specific Validation

### @Valid
**Package**: `javax.validation`

Triggers validation of nested objects.

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    @PostMapping
    public ResponseEntity<Order> createOrder(@Valid @RequestBody OrderDto orderDto) {
        // Validation is triggered automatically
        Order order = orderService.create(orderDto);
        return ResponseEntity.ok(order);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<Order> updateOrder(
            @PathVariable Long id,
            @Valid @RequestBody OrderDto orderDto) {
        Order order = orderService.update(id, orderDto);
        return ResponseEntity.ok(order);
    }
}

public class OrderDto {
    
    @NotNull
    private String orderNumber;
    
    @Valid // Triggers validation of nested object
    @NotNull
    private CustomerDto customer;
    
    @Valid // Triggers validation of collection elements
    @NotEmpty
    private List<@Valid OrderItemDto> items;
}

public class CustomerDto {
    
    @NotBlank
    private String name;
    
    @Email
    private String email;
}
```

### @Validated
**Package**: `org.springframework.validation.annotation`

Spring's variant of @Valid with support for validation groups.

```java
@RestController
@RequestMapping("/api/users")
@Validated // Can be used at class level
public class UserController {
    
    @PostMapping
    public User createUser(@Validated(CreateValidation.class) @RequestBody UserDto user) {
        return userService.create(user);
    }
    
    @PutMapping("/{id}")
    public User updateUser(
            @PathVariable Long id,
            @Validated(UpdateValidation.class) @RequestBody UserDto user) {
        return userService.update(id, user);
    }
    
    @PatchMapping("/{id}")
    public User partialUpdate(
            @PathVariable Long id,
            @Validated(PartialUpdateValidation.class) @RequestBody UserDto user) {
        return userService.partialUpdate(id, user);
    }
}

@Service
@Validated // Enables method-level validation
public class UserService {
    
    public User create(@Valid UserDto userDto) {
        // Method-level validation
        return userRepository.save(convertToEntity(userDto));
    }
}
```

---

## Custom Validation Annotations

### Creating Custom Validator

```java
// Custom annotation
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = UniqueEmailValidator.class)
@Documented
public @interface UniqueEmail {
    String message() default "Email already exists";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator implementation
@Component
public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public void initialize(UniqueEmail constraintAnnotation) {
        // Initialization logic if needed
    }
    
    @Override
    public boolean isValid(String email, ConstraintValidatorContext context) {
        if (email == null) {
            return true; // Let @NotNull handle null check
        }
        
        return !userRepository.existsByEmail(email);
    }
}

// Usage
public class UserRegistrationDto {
    
    @NotBlank
    @Email
    @UniqueEmail
    private String email;
}
```

### Cross-Field Validation

```java
// Annotation for class-level validation
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PasswordMatchesValidator.class)
@Documented
public @interface PasswordMatches {
    String message() default "Passwords don't match";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator
public class PasswordMatchesValidator implements ConstraintValidator<PasswordMatches, PasswordDto> {
    
    @Override
    public boolean isValid(PasswordDto dto, ConstraintValidatorContext context) {
        if (dto.getPassword() == null || dto.getConfirmPassword() == null) {
            return false;
        }
        
        boolean valid = dto.getPassword().equals(dto.getConfirmPassword());
        
        if (!valid) {
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate("Passwords must match")
                   .addPropertyNode("confirmPassword")
                   .addConstraintViolation();
        }
        
        return valid;
    }
}

// Usage
@PasswordMatches
public class PasswordDto {
    
    @NotBlank
    @Size(min = 8)
    private String password;
    
    @NotBlank
    private String confirmPassword;
}
```

### Conditional Validation

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = ConditionalValidator.class)
public @interface ConditionalValidation {
    String message() default "Conditional validation failed";
    String conditionalProperty();
    String[] requiredProperties();
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class ConditionalValidator implements ConstraintValidator<ConditionalValidation, Object> {
    
    private String conditionalProperty;
    private String[] requiredProperties;
    
    @Override
    public void initialize(ConditionalValidation annotation) {
        this.conditionalProperty = annotation.conditionalProperty();
        this.requiredProperties = annotation.requiredProperties();
    }
    
    @Override
    public boolean isValid(Object object, ConstraintValidatorContext context) {
        try {
            Object conditionalValue = BeanUtils.getProperty(object, conditionalProperty);
            
            if (Boolean.TRUE.equals(conditionalValue)) {
                for (String property : requiredProperties) {
                    Object value = BeanUtils.getProperty(object, property);
                    if (value == null || (value instanceof String && ((String) value).isEmpty())) {
                        context.disableDefaultConstraintViolation();
                        context.buildConstraintViolationWithTemplate(
                                property + " is required when " + conditionalProperty + " is true")
                               .addPropertyNode(property)
                               .addConstraintViolation();
                        return false;
                    }
                }
            }
            return true;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

---

## Validation Groups

### Defining and Using Groups

```java
// Validation group interfaces
public interface CreateValidation {}
public interface UpdateValidation {}
public interface FullValidation extends CreateValidation, UpdateValidation {}

// Entity with grouped validations
public class ProductDto {
    
    @Null(groups = CreateValidation.class)
    @NotNull(groups = UpdateValidation.class)
    private Long id;
    
    @NotBlank(groups = {CreateValidation.class, UpdateValidation.class})
    private String name;
    
    @NotNull(groups = CreateValidation.class)
    @Null(groups = UpdateValidation.class)
    private String sku;
    
    @Min(value = 0, groups = CreateValidation.class)
    @Min(value = 1, groups = UpdateValidation.class)
    private Integer quantity;
}

// Controller using validation groups
@RestController
@RequestMapping("/api/products")
public class ProductController {
    
    @PostMapping
    public Product create(@Validated(CreateValidation.class) @RequestBody ProductDto dto) {
        return productService.create(dto);
    }
    
    @PutMapping("/{id}")
    public Product update(
            @PathVariable Long id,
            @Validated(UpdateValidation.class) @RequestBody ProductDto dto) {
        return productService.update(id, dto);
    }
}
```

### Group Sequences

```java
// Define validation sequence
@GroupSequence({BasicValidation.class, AdvancedValidation.class})
public interface OrderedValidation {}

public interface BasicValidation {}
public interface AdvancedValidation {}

public class ComplexDto {
    
    @NotNull(groups = BasicValidation.class)
    private String id;
    
    @Size(min = 10, groups = AdvancedValidation.class)
    private String description;
    
    // Advanced validation only runs if basic validation passes
}
```

---

## Error Handling

### Global Exception Handler for Validation

```java
@RestControllerAdvice
public class ValidationExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ValidationErrorResponse handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        
        Map<String, List<String>> errors = new HashMap<>();
        
        ex.getBindingResult().getFieldErrors().forEach(error -> {
            String fieldName = error.getField();
            String errorMessage = error.getDefaultMessage();
            errors.computeIfAbsent(fieldName, k -> new ArrayList<>()).add(errorMessage);
        });
        
        ex.getBindingResult().getGlobalErrors().forEach(error -> {
            String objectName = error.getObjectName();
            String errorMessage = error.getDefaultMessage();
            errors.computeIfAbsent(objectName, k -> new ArrayList<>()).add(errorMessage);
        });
        
        return new ValidationErrorResponse(
            "Validation failed",
            errors,
            LocalDateTime.now()
        );
    }
    
    @ExceptionHandler(ConstraintViolationException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ValidationErrorResponse handleConstraintViolation(
            ConstraintViolationException ex) {
        
        Map<String, List<String>> errors = new HashMap<>();
        
        ex.getConstraintViolations().forEach(violation -> {
            String propertyPath = violation.getPropertyPath().toString();
            String message = violation.getMessage();
            errors.computeIfAbsent(propertyPath, k -> new ArrayList<>()).add(message);
        });
        
        return new ValidationErrorResponse(
            "Constraint violation",
            errors,
            LocalDateTime.now()
        );
    }
}

@Data
@AllArgsConstructor
public class ValidationErrorResponse {
    private String message;
    private Map<String, List<String>> errors;
    private LocalDateTime timestamp;
}
```

### Custom Error Messages

```java
public class UserDto {
    
    @NotBlank(message = "{user.email.notblank}")
    @Email(message = "{user.email.invalid}")
    private String email;
    
    @Size(min = 8, max = 20, message = "{user.password.size}")
    private String password;
}

// ValidationMessages.properties
// user.email.notblank=Email is required
// user.email.invalid=Please provide a valid email address
// user.password.size=Password must be between {min} and {max} characters
```

---

## Method Validation

### Enabling Method Validation

```java
@Configuration
@EnableMethodValidation // Spring 6+
// @EnableGlobalMethodSecurity(prePostEnabled = true) // Spring 5
public class MethodValidationConfig {
    
    @Bean
    public MethodValidationPostProcessor methodValidationPostProcessor() {
        return new MethodValidationPostProcessor();
    }
}
```

### Using Method Validation

```java
@Service
@Validated
public class CalculationService {
    
    public BigDecimal calculate(
            @NotNull @Positive BigDecimal amount,
            @Min(0) @Max(100) Integer percentage) {
        return amount.multiply(BigDecimal.valueOf(percentage))
                     .divide(BigDecimal.valueOf(100));
    }
    
    @NotNull
    public List<@Valid Result> processData(
            @NotEmpty List<@Valid DataItem> items) {
        return items.stream()
                   .map(this::process)
                   .collect(Collectors.toList());
    }
    
    public void validateAndSave(
            @Valid @NotNull Entity entity) {
        repository.save(entity);
    }
}
```

### Validation in Repository Methods

```java
@Repository
@Validated
public interface UserRepository extends JpaRepository<User, Long> {
    
    Optional<User> findByEmail(@Email @NotBlank String email);
    
    List<User> findByAgeGreaterThan(@Min(0) @Max(150) Integer age);
    
    @Modifying
    @Query("UPDATE User u SET u.status = :status WHERE u.id = :id")
    int updateStatus(
        @NotNull Long id, 
        @Pattern(regexp = "ACTIVE|INACTIVE|SUSPENDED") String status
    );
}
```

---

## Best Practices Summary

1. **Use Built-in Constraints**: Prefer standard annotations over custom ones
2. **Validate at Boundaries**: Validate input at API endpoints
3. **Group Validations**: Use validation groups for different scenarios
4. **Meaningful Messages**: Provide clear, actionable error messages
5. **Null Handling**: Let @NotNull handle null checks in custom validators
6. **Fail Fast**: Validate early in the request lifecycle
7. **Document Constraints**: Document validation rules in API documentation
8. **Test Validations**: Write tests for validation logic

## Common Pitfalls to Avoid

- Don't forget @Valid for nested object validation
- Don't mix validation groups incorrectly
- Don't perform expensive operations in validators
- Don't forget to handle validation exceptions globally
- Don't use validation for business logic
- Don't ignore internationalization for error messages