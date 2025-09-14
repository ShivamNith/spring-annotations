# Spring Data & JPA Annotations 💾

Complete guide to Spring Data and JPA annotations for database operations, entity mapping, and repository management.

## Table of Contents
- [Entity Mapping Annotations](#entity-mapping-annotations)
- [Primary Key Annotations](#primary-key-annotations)
- [Relationship Annotations](#relationship-annotations)
- [Query Annotations](#query-annotations)
- [Spring Data Repository Annotations](#spring-data-repository-annotations)
- [Auditing Annotations](#auditing-annotations)
- [Lifecycle Callbacks](#lifecycle-callbacks)
- [Advanced Mapping Annotations](#advanced-mapping-annotations)

---

## Entity Mapping Annotations

### @Entity
**Package**: `javax.persistence` / `jakarta.persistence`

Specifies that a class is an entity and is mapped to a database table.

```java
@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "username", unique = true, nullable = false, length = 50)
    private String username;
    
    @Column(name = "email", unique = true, nullable = false)
    private String email;
    
    @Column(columnDefinition = "TEXT")
    private String biography;
    
    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "created_at", updatable = false)
    private Date createdAt;
    
    @Enumerated(EnumType.STRING)
    @Column(length = 20)
    private UserStatus status;
    
    @Transient
    private String temporaryData; // Not persisted
    
    // Constructors, getters, setters
}
```

### @Table
**Package**: `javax.persistence` / `jakarta.persistence`

Specifies the table details for an entity.

```java
@Entity
@Table(
    name = "products",
    schema = "inventory",
    catalog = "shop_db",
    uniqueConstraints = {
        @UniqueConstraint(columnNames = {"sku"}),
        @UniqueConstraint(columnNames = {"category", "name"})
    },
    indexes = {
        @Index(name = "idx_name", columnList = "name"),
        @Index(name = "idx_category_price", columnList = "category, price DESC")
    }
)
public class Product {
    
    @Id
    private Long id;
    
    @Column(unique = true)
    private String sku;
    
    private String name;
    private String category;
    private BigDecimal price;
}
```

### @Column
**Package**: `javax.persistence` / `jakarta.persistence`

Specifies the mapped column for a persistent property or field.

```java
@Entity
public class Employee {
    
    @Id
    private Long id;
    
    @Column(
        name = "full_name",
        nullable = false,
        length = 100,
        unique = false,
        insertable = true,
        updatable = true,
        columnDefinition = "VARCHAR(100) DEFAULT 'Unknown'",
        precision = 0,  // For decimal
        scale = 0       // For decimal
    )
    private String fullName;
    
    @Column(name = "salary", precision = 10, scale = 2)
    private BigDecimal salary;
    
    @Column(name = "is_active", columnDefinition = "BOOLEAN DEFAULT true")
    private Boolean active;
    
    @Lob
    @Column(name = "photo", columnDefinition = "BLOB")
    private byte[] photo;
    
    @Lob
    @Column(name = "resume", columnDefinition = "CLOB")
    private String resume;
}
```

### @Embedded / @Embeddable
**Package**: `javax.persistence` / `jakarta.persistence`

Used for embedding value types into entities.

```java
@Embeddable
public class Address {
    private String street;
    private String city;
    private String state;
    
    @Column(name = "zip_code")
    private String zipCode;
    
    private String country;
    
    // Getters and setters
}

@Entity
@Table(name = "customers")
public class Customer {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street", column = @Column(name = "billing_street")),
        @AttributeOverride(name = "city", column = @Column(name = "billing_city")),
        @AttributeOverride(name = "state", column = @Column(name = "billing_state")),
        @AttributeOverride(name = "zipCode", column = @Column(name = "billing_zip")),
        @AttributeOverride(name = "country", column = @Column(name = "billing_country"))
    })
    private Address billingAddress;
    
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street", column = @Column(name = "shipping_street")),
        @AttributeOverride(name = "city", column = @Column(name = "shipping_city")),
        @AttributeOverride(name = "state", column = @Column(name = "shipping_state")),
        @AttributeOverride(name = "zipCode", column = @Column(name = "shipping_zip")),
        @AttributeOverride(name = "country", column = @Column(name = "shipping_country"))
    })
    private Address shippingAddress;
}
```

---

## Primary Key Annotations

### @Id
**Package**: `javax.persistence` / `jakarta.persistence`

Specifies the primary key of an entity.

```java
@Entity
public class Book {
    
    @Id
    private String isbn; // Natural key
    
    private String title;
    private String author;
}
```

### @GeneratedValue
**Package**: `javax.persistence` / `jakarta.persistence`

Provides specification of generation strategies for primary keys.

```java
@Entity
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id; // Auto-increment
}

@Entity
public class Invoice {
    
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "invoice_seq")
    @SequenceGenerator(name = "invoice_seq", sequenceName = "invoice_sequence", allocationSize = 1)
    private Long id;
}

@Entity
public class Document {
    
    @Id
    @GeneratedValue(strategy = GenerationType.TABLE, generator = "doc_gen")
    @TableGenerator(
        name = "doc_gen",
        table = "id_generator",
        pkColumnName = "gen_name",
        valueColumnName = "gen_value",
        pkColumnValue = "document_id",
        allocationSize = 10
    )
    private Long id;
}

@Entity
public class Token {
    
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO) // Provider chooses strategy
    private Long id;
}

@Entity
public class Ticket {
    
    @Id
    @GeneratedValue(generator = "uuid2")
    @GenericGenerator(name = "uuid2", strategy = "uuid2")
    @Column(columnDefinition = "VARCHAR(36)")
    private String id; // UUID
}
```

### @IdClass / @EmbeddedId
**Package**: `javax.persistence` / `jakarta.persistence`

Used for composite primary keys.

```java
// Using @IdClass
@Entity
@IdClass(OrderItemId.class)
public class OrderItem {
    
    @Id
    private Long orderId;
    
    @Id
    private Long productId;
    
    private Integer quantity;
    private BigDecimal price;
}

public class OrderItemId implements Serializable {
    private Long orderId;
    private Long productId;
    
    // Equals and hashCode methods required
}

// Using @EmbeddedId
@Embeddable
public class CourseRegistrationId implements Serializable {
    
    @Column(name = "student_id")
    private Long studentId;
    
    @Column(name = "course_id")
    private Long courseId;
    
    // Constructors, equals, hashCode
}

@Entity
@Table(name = "course_registrations")
public class CourseRegistration {
    
    @EmbeddedId
    private CourseRegistrationId id;
    
    @Column(name = "registration_date")
    private LocalDate registrationDate;
    
    private String grade;
    
    @ManyToOne
    @MapsId("studentId")
    @JoinColumn(name = "student_id")
    private Student student;
    
    @ManyToOne
    @MapsId("courseId")
    @JoinColumn(name = "course_id")
    private Course course;
}
```

---

## Relationship Annotations

### @OneToOne
**Package**: `javax.persistence` / `jakarta.persistence`

Defines a one-to-one relationship between two entities.

```java
@Entity
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    
    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "profile_id", referencedColumnName = "id")
    private UserProfile profile;
}

@Entity
public class UserProfile {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String bio;
    
    @OneToOne(mappedBy = "profile")
    private User user;
}

// Bidirectional with shared primary key
@Entity
public class Employee {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @OneToOne(cascade = CascadeType.ALL)
    @PrimaryKeyJoinColumn
    private EmployeeDetail detail;
}
```

### @OneToMany / @ManyToOne
**Package**: `javax.persistence` / `jakarta.persistence`

Defines one-to-many and many-to-one relationships.

```java
@Entity
@Table(name = "departments")
public class Department {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @OneToMany(
        mappedBy = "department",
        cascade = CascadeType.ALL,
        orphanRemoval = true,
        fetch = FetchType.LAZY
    )
    @OrderBy("lastName ASC, firstName ASC")
    private List<Employee> employees = new ArrayList<>();
    
    public void addEmployee(Employee employee) {
        employees.add(employee);
        employee.setDepartment(this);
    }
    
    public void removeEmployee(Employee employee) {
        employees.remove(employee);
        employee.setDepartment(null);
    }
}

@Entity
@Table(name = "employees")
public class Employee {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String firstName;
    private String lastName;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id", nullable = false)
    private Department department;
}
```

### @ManyToMany
**Package**: `javax.persistence` / `jakarta.persistence`

Defines a many-to-many relationship.

```java
@Entity
@Table(name = "students")
public class Student {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();
    
    public void enrollInCourse(Course course) {
        courses.add(course);
        course.getStudents().add(this);
    }
}

@Entity
@Table(name = "courses")
public class Course {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    
    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();
}

// With additional attributes in join table
@Entity
@Table(name = "book_authors")
public class BookAuthor {
    
    @EmbeddedId
    private BookAuthorId id;
    
    @ManyToOne
    @MapsId("bookId")
    @JoinColumn(name = "book_id")
    private Book book;
    
    @ManyToOne
    @MapsId("authorId")
    @JoinColumn(name = "author_id")
    private Author author;
    
    @Column(name = "author_order")
    private Integer authorOrder;
    
    private String contribution;
}
```

### @JoinColumn / @JoinColumns
**Package**: `javax.persistence` / `jakarta.persistence`

Specifies a column for joining an entity association.

```java
@Entity
public class Article {
    
    @Id
    private Long id;
    
    @ManyToOne
    @JoinColumn(
        name = "author_id",
        referencedColumnName = "id",
        nullable = false,
        unique = false,
        insertable = true,
        updatable = true,
        foreignKey = @ForeignKey(name = "FK_ARTICLE_AUTHOR")
    )
    private Author author;
    
    @ManyToOne
    @JoinColumns({
        @JoinColumn(name = "publisher_id", referencedColumnName = "id"),
        @JoinColumn(name = "publisher_country", referencedColumnName = "country")
    })
    private Publisher publisher;
}
```

---

## Query Annotations

### @Query
**Package**: `org.springframework.data.jpa.repository`

Defines custom queries directly on repository methods.

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    @Query("SELECT u FROM User u WHERE u.email = ?1")
    Optional<User> findByEmail(String email);
    
    @Query(value = "SELECT * FROM users WHERE status = ?1", nativeQuery = true)
    List<User> findByStatusNative(String status);
    
    @Query("SELECT u FROM User u WHERE u.firstName = :firstName AND u.lastName = :lastName")
    List<User> findByName(@Param("firstName") String firstName, 
                         @Param("lastName") String lastName);
    
    @Query("SELECT new com.example.dto.UserDto(u.id, u.username, u.email) FROM User u")
    List<UserDto> findAllUserDtos();
    
    @Modifying
    @Query("UPDATE User u SET u.status = :status WHERE u.id = :id")
    int updateUserStatus(@Param("id") Long id, @Param("status") String status);
    
    @Modifying
    @Query("DELETE FROM User u WHERE u.status = :status")
    void deleteByStatus(@Param("status") String status);
    
    @Query(value = "SELECT u FROM User u",
           countQuery = "SELECT COUNT(u) FROM User u")
    Page<User> findAllPaged(Pageable pageable);
    
    @Query("SELECT DISTINCT u.status FROM User u")
    List<String> findAllStatuses();
    
    @Query("SELECT u FROM User u JOIN FETCH u.roles WHERE u.id = :id")
    Optional<User> findByIdWithRoles(@Param("id") Long id);
}
```

### @NamedQuery / @NamedQueries
**Package**: `javax.persistence` / `jakarta.persistence`

Defines named queries on entity classes.

```java
@Entity
@NamedQueries({
    @NamedQuery(
        name = "Product.findByCategory",
        query = "SELECT p FROM Product p WHERE p.category = :category"
    ),
    @NamedQuery(
        name = "Product.findExpensive",
        query = "SELECT p FROM Product p WHERE p.price > :minPrice ORDER BY p.price DESC"
    )
})
@NamedNativeQueries({
    @NamedNativeQuery(
        name = "Product.findByCategoryNative",
        query = "SELECT * FROM products WHERE category = :category",
        resultClass = Product.class
    )
})
public class Product {
    @Id
    private Long id;
    private String name;
    private String category;
    private BigDecimal price;
}

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByCategory(@Param("category") String category);
    List<Product> findExpensive(@Param("minPrice") BigDecimal minPrice);
}
```

### @Procedure
**Package**: `org.springframework.data.jpa.repository`

Maps a repository method to a stored procedure.

```java
@Entity
@NamedStoredProcedureQueries({
    @NamedStoredProcedureQuery(
        name = "User.calculateAge",
        procedureName = "calculate_user_age",
        parameters = {
            @StoredProcedureParameter(mode = ParameterMode.IN, name = "userId", type = Long.class),
            @StoredProcedureParameter(mode = ParameterMode.OUT, name = "age", type = Integer.class)
        }
    )
})
public class User {
    // Entity fields
}

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    @Procedure(name = "User.calculateAge")
    Integer calculateAge(@Param("userId") Long userId);
    
    @Procedure(procedureName = "get_user_count")
    Integer getUserCount();
}
```

### @QueryHints
**Package**: `javax.persistence` / `org.springframework.data.jpa.repository`

Provides JPA query hints.

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    @QueryHints({
        @QueryHint(name = "org.hibernate.fetchSize", value = "50"),
        @QueryHint(name = "org.hibernate.readOnly", value = "true"),
        @QueryHint(name = "org.hibernate.cacheable", value = "true")
    })
    @Query("SELECT o FROM Order o WHERE o.status = :status")
    List<Order> findByStatusOptimized(@Param("status") String status);
}
```

---

## Spring Data Repository Annotations

### @Repository
**Package**: `org.springframework.stereotype`

Indicates that a class is a repository (DAO).

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Query methods by method name
    Optional<User> findByUsername(String username);
    List<User> findByEmailContaining(String emailPart);
    List<User> findByStatusAndCreatedAtAfter(String status, Date date);
    List<User> findTop10ByOrderByCreatedAtDesc();
    
    @Query("SELECT u FROM User u WHERE u.active = true")
    List<User> findActiveUsers();
}
```

### @NoRepositoryBean
**Package**: `org.springframework.data.repository`

Excludes repository interfaces from being picked up as a bean.

```java
@NoRepositoryBean
public interface BaseRepository<T, ID> extends JpaRepository<T, ID> {
    
    Optional<T> findByIdAndDeletedFalse(ID id);
    
    @Modifying
    @Query("UPDATE #{#entityName} e SET e.deleted = true WHERE e.id = :id")
    void softDelete(@Param("id") ID id);
}

@Repository
public interface UserRepository extends BaseRepository<User, Long> {
    // Inherits base repository methods
}
```

### @RepositoryDefinition
**Package**: `org.springframework.data.repository`

Alternative to extending repository interfaces.

```java
@RepositoryDefinition(domainClass = Customer.class, idClass = Long.class)
public interface CustomerRepository {
    
    Optional<Customer> findById(Long id);
    Customer save(Customer customer);
    List<Customer> findByLastName(String lastName);
}
```

### @Param
**Package**: `org.springframework.data.repository.query`

Binds method parameters to query parameters.

```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    
    @Query("SELECT p FROM Product p WHERE p.name LIKE %:name% AND p.price BETWEEN :minPrice AND :maxPrice")
    List<Product> searchProducts(@Param("name") String name,
                                @Param("minPrice") BigDecimal minPrice,
                                @Param("maxPrice") BigDecimal maxPrice);
}
```

### @Modifying
**Package**: `org.springframework.data.jpa.repository`

Indicates that a query method modifies the database.

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    @Modifying
    @Transactional
    @Query("UPDATE User u SET u.lastLogin = :date WHERE u.id = :id")
    int updateLastLogin(@Param("id") Long id, @Param("date") LocalDateTime date);
    
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("DELETE FROM User u WHERE u.createdAt < :date")
    void deleteOldUsers(@Param("date") LocalDate date);
}
```

---

## Auditing Annotations

### @CreatedDate / @LastModifiedDate
**Package**: `org.springframework.data.annotation`

Automatically populates creation and modification timestamps.

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Article {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String title;
    
    @CreatedDate
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(nullable = false)
    private LocalDateTime updatedAt;
    
    @CreatedBy
    @Column(updatable = false)
    private String createdBy;
    
    @LastModifiedBy
    private String modifiedBy;
}

@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorProvider")
public class JpaConfig {
    
    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext())
            .map(SecurityContext::getAuthentication)
            .filter(Authentication::isAuthenticated)
            .map(Authentication::getName);
    }
}
```

### @EntityListeners
**Package**: `javax.persistence` / `jakarta.persistence`

Specifies callback listener classes for an entity.

```java
@EntityListeners(AuditingEntityListener.class)
@MappedSuperclass
public abstract class BaseEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @CreatedDate
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    private LocalDateTime updatedAt;
    
    @Version
    private Long version;
}

@Entity
public class Customer extends BaseEntity {
    private String name;
    private String email;
}
```

---

## Lifecycle Callbacks

### JPA Lifecycle Annotations
**Package**: `javax.persistence` / `jakarta.persistence`

```java
@Entity
@EntityListeners(UserEntityListener.class)
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String password;
    
    @PrePersist
    public void prePersist() {
        System.out.println("Before persisting user: " + username);
        if (createdAt == null) {
            createdAt = LocalDateTime.now();
        }
    }
    
    @PostPersist
    public void postPersist() {
        System.out.println("After persisting user with ID: " + id);
    }
    
    @PreUpdate
    public void preUpdate() {
        updatedAt = LocalDateTime.now();
        System.out.println("Before updating user: " + username);
    }
    
    @PostUpdate
    public void postUpdate() {
        System.out.println("After updating user: " + username);
    }
    
    @PreRemove
    public void preRemove() {
        System.out.println("Before removing user: " + username);
    }
    
    @PostRemove
    public void postRemove() {
        System.out.println("After removing user: " + username);
    }
    
    @PostLoad
    public void postLoad() {
        System.out.println("After loading user: " + username);
    }
}

public class UserEntityListener {
    
    @PrePersist
    public void beforePersist(User user) {
        // Encrypt password before saving
        user.setPassword(passwordEncoder.encode(user.getPassword()));
    }
    
    @PostLoad
    public void afterLoad(User user) {
        // Calculate derived fields
        user.setFullName(user.getFirstName() + " " + user.getLastName());
    }
}
```

---

## Advanced Mapping Annotations

### @Inheritance
**Package**: `javax.persistence` / `jakarta.persistence`

Defines inheritance strategy for entity hierarchies.

```java
// Single Table Strategy
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "vehicle_type", discriminatorType = DiscriminatorType.STRING)
public abstract class Vehicle {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String manufacturer;
}

@Entity
@DiscriminatorValue("CAR")
public class Car extends Vehicle {
    private Integer numberOfDoors;
}

@Entity
@DiscriminatorValue("TRUCK")
public class Truck extends Vehicle {
    private Double loadCapacity;
}

// Joined Table Strategy
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class Payment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private BigDecimal amount;
}

@Entity
@PrimaryKeyJoinColumn(name = "payment_id")
public class CreditCardPayment extends Payment {
    private String cardNumber;
}

// Table Per Class Strategy
@Entity
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
public abstract class BillingDetails {
    @Id
    @GeneratedValue(strategy = GenerationType.TABLE)
    private Long id;
    private String owner;
}
```

### @MappedSuperclass
**Package**: `javax.persistence` / `jakarta.persistence`

Designates a class whose mapping information is applied to entities that inherit from it.

```java
@MappedSuperclass
public abstract class BaseEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "created_at", nullable = false, updatable = false)
    @CreatedDate
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    @LastModifiedDate
    private LocalDateTime updatedAt;
    
    @Version
    private Long version;
    
    // Getters and setters
}

@Entity
@Table(name = "orders")
public class Order extends BaseEntity {
    private String orderNumber;
    private BigDecimal totalAmount;
}
```

### @Convert / @Converter
**Package**: `javax.persistence` / `jakarta.persistence`

Custom type conversions between database and Java types.

```java
@Converter(autoApply = true)
public class BooleanToYNConverter implements AttributeConverter<Boolean, String> {
    
    @Override
    public String convertToDatabaseColumn(Boolean attribute) {
        return (attribute != null && attribute) ? "Y" : "N";
    }
    
    @Override
    public Boolean convertToEntityAttribute(String dbData) {
        return "Y".equals(dbData);
    }
}

@Entity
public class User {
    
    @Id
    private Long id;
    
    @Convert(converter = BooleanToYNConverter.class)
    private Boolean active;
    
    @Convert(converter = JsonConverter.class)
    @Column(columnDefinition = "json")
    private Map<String, Object> preferences;
}

@Converter
public class JsonConverter implements AttributeConverter<Map<String, Object>, String> {
    
    private final ObjectMapper objectMapper = new ObjectMapper();
    
    @Override
    public String convertToDatabaseColumn(Map<String, Object> attribute) {
        try {
            return objectMapper.writeValueAsString(attribute);
        } catch (JsonProcessingException e) {
            throw new RuntimeException(e);
        }
    }
    
    @Override
    public Map<String, Object> convertToEntityAttribute(String dbData) {
        try {
            return objectMapper.readValue(dbData, new TypeReference<Map<String, Object>>() {});
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```

---

## Best Practices Summary

1. **Use Lazy Loading**: Default to `FetchType.LAZY` for associations
2. **Bidirectional Relationships**: Always keep both sides in sync
3. **Cascading**: Be careful with `CascadeType.ALL` and `orphanRemoval`
4. **Query Optimization**: Use JOIN FETCH for N+1 problems
5. **Auditing**: Use Spring Data JPA auditing for tracking changes
6. **DTOs**: Use projection/DTOs for read-only operations
7. **Transactions**: Always use `@Transactional` for write operations
8. **Indexing**: Define database indexes for frequently queried columns

## Common Pitfalls to Avoid

- Don't use `FetchType.EAGER` unless absolutely necessary
- Don't forget to override `equals()` and `hashCode()` for entities
- Don't use entity objects in API responses directly
- Don't ignore the N+1 query problem
- Don't forget `@Transactional` for modifying queries
- Don't use native queries unless necessary