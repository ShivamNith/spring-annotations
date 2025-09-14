# Spring Transaction Annotations 💱

Complete guide to Spring transaction management annotations for ensuring data consistency and integrity.

## Table of Contents
- [Core Transaction Annotations](#core-transaction-annotations)
- [Propagation Levels](#propagation-levels)
- [Isolation Levels](#isolation-levels)
- [Transaction Configuration](#transaction-configuration)
- [Reactive Transactions](#reactive-transactions)
- [Advanced Transaction Management](#advanced-transaction-management)

---

## Core Transaction Annotations

### @Transactional
**Package**: `org.springframework.transaction.annotation`

The most important annotation for declarative transaction management.

```java
@Service
public class UserService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private AuditService auditService;
    
    // Basic transactional method
    @Transactional
    public User createUser(UserDto userDto) {
        User user = new User(userDto);
        user = userRepository.save(user);
        auditService.logUserCreation(user);
        return user;
    }
    
    // Read-only transaction for better performance
    @Transactional(readOnly = true)
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    // Transaction with timeout
    @Transactional(timeout = 5) // 5 seconds timeout
    public void processLargeDataSet() {
        // Long-running operation
    }
    
    // Transaction with specific rollback rules
    @Transactional(
        rollbackFor = Exception.class,
        noRollbackFor = BusinessException.class
    )
    public void updateUserStatus(Long userId, String status) throws BusinessException {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new BusinessException("User not found"));
        user.setStatus(status);
        userRepository.save(user);
    }
    
    // Transaction with isolation and propagation
    @Transactional(
        isolation = Isolation.READ_COMMITTED,
        propagation = Propagation.REQUIRED
    )
    public void transferFunds(Long fromAccount, Long toAccount, BigDecimal amount) {
        debitAccount(fromAccount, amount);
        creditAccount(toAccount, amount);
    }
}
```

### @EnableTransactionManagement
**Package**: `org.springframework.transaction.annotation`

Enables Spring's annotation-driven transaction management.

```java
@Configuration
@EnableTransactionManagement(
    proxyTargetClass = true,  // Use CGLIB proxies
    mode = AdviceMode.PROXY,  // or AdviceMode.ASPECTJ
    order = 1                  // Order of transaction advisor
)
public class TransactionConfig {
    
    @Bean
    public PlatformTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
    
    // For JPA
    @Bean
    public PlatformTransactionManager jpaTransactionManager(EntityManagerFactory emf) {
        return new JpaTransactionManager(emf);
    }
    
    // For multiple data sources
    @Bean
    @Primary
    public PlatformTransactionManager primaryTransactionManager(
            @Qualifier("primaryDataSource") DataSource primaryDataSource) {
        return new DataSourceTransactionManager(primaryDataSource);
    }
    
    @Bean
    public PlatformTransactionManager secondaryTransactionManager(
            @Qualifier("secondaryDataSource") DataSource secondaryDataSource) {
        return new DataSourceTransactionManager(secondaryDataSource);
    }
}
```

---

## Propagation Levels

### Understanding Propagation

```java
@Service
public class OrderService {
    
    @Autowired
    private PaymentService paymentService;
    
    @Autowired
    private InventoryService inventoryService;
    
    // REQUIRED (default): Join existing transaction or create new one
    @Transactional(propagation = Propagation.REQUIRED)
    public Order createOrder(OrderDto orderDto) {
        Order order = new Order(orderDto);
        orderRepository.save(order);
        
        // These methods will join this transaction
        paymentService.processPayment(order);
        inventoryService.updateInventory(order);
        
        return order;
    }
    
    // REQUIRES_NEW: Always create a new transaction
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logAuditIndependently(String action) {
        // This will run in a separate transaction
        // Even if outer transaction rolls back, this will commit
        AuditLog log = new AuditLog(action, LocalDateTime.now());
        auditRepository.save(log);
    }
    
    // MANDATORY: Must be called within an existing transaction
    @Transactional(propagation = Propagation.MANDATORY)
    public void updateOrderStatus(Long orderId, String status) {
        // Throws exception if no transaction exists
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.setStatus(status);
    }
    
    // SUPPORTS: Execute within transaction if exists, otherwise non-transactional
    @Transactional(propagation = Propagation.SUPPORTS)
    public List<Order> findOrders(String status) {
        // Can run with or without transaction
        return orderRepository.findByStatus(status);
    }
    
    // NOT_SUPPORTED: Execute non-transactionally, suspend current transaction
    @Transactional(propagation = Propagation.NOT_SUPPORTED)
    public void sendEmailNotification(String email) {
        // Email sending should not be part of transaction
        emailService.send(email);
    }
    
    // NEVER: Execute non-transactionally, throw exception if transaction exists
    @Transactional(propagation = Propagation.NEVER)
    public void validateWithoutTransaction(Order order) {
        // Ensures this is never called within a transaction
        if (order.getTotal().compareTo(BigDecimal.ZERO) < 0) {
            throw new ValidationException("Invalid order total");
        }
    }
    
    // NESTED: Execute within nested transaction if exists
    @Transactional(propagation = Propagation.NESTED)
    public void processOrderItem(OrderItem item) {
        // Creates a savepoint, can rollback to this point
        try {
            processItem(item);
        } catch (Exception e) {
            // Only this nested transaction rolls back
            log.error("Failed to process item: " + item.getId());
        }
    }
}
```

### Propagation Examples

```java
@Service
public class TransactionPropagationExample {
    
    @Autowired
    private InnerService innerService;
    
    // Outer transaction
    @Transactional
    public void outerMethod() {
        // Transaction TX1 starts
        performDatabaseOperation();
        
        // REQUIRED: Joins TX1
        innerService.requiredMethod();
        
        // REQUIRES_NEW: Suspends TX1, starts TX2
        innerService.requiresNewMethod();
        
        // NESTED: Creates savepoint in TX1
        innerService.nestedMethod();
        
        // Transaction TX1 commits/rolls back
    }
}

@Service
public class InnerService {
    
    @Transactional(propagation = Propagation.REQUIRED)
    public void requiredMethod() {
        // Joins existing transaction
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void requiresNewMethod() {
        // Always creates new transaction
    }
    
    @Transactional(propagation = Propagation.NESTED)
    public void nestedMethod() {
        // Creates savepoint in existing transaction
    }
}
```

---

## Isolation Levels

### Understanding Isolation

```java
@Service
public class BankingService {
    
    // DEFAULT: Use default isolation of underlying datastore
    @Transactional(isolation = Isolation.DEFAULT)
    public void defaultIsolation() {
        // Uses database default (usually READ_COMMITTED)
    }
    
    // READ_UNCOMMITTED: Lowest isolation, allows dirty reads
    @Transactional(isolation = Isolation.READ_UNCOMMITTED)
    public BigDecimal getAccountBalanceQuick(Long accountId) {
        // Can read uncommitted changes from other transactions
        // Fastest but least safe
        return accountRepository.getBalance(accountId);
    }
    
    // READ_COMMITTED: Prevents dirty reads
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void transferMoney(Long fromId, Long toId, BigDecimal amount) {
        // Cannot read uncommitted changes
        // Can have non-repeatable reads
        Account from = accountRepository.findById(fromId).orElseThrow();
        Account to = accountRepository.findById(toId).orElseThrow();
        
        from.debit(amount);
        to.credit(amount);
        
        accountRepository.save(from);
        accountRepository.save(to);
    }
    
    // REPEATABLE_READ: Prevents dirty and non-repeatable reads
    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public void processAccountStatement(Long accountId) {
        // Same data if read multiple times in transaction
        // Can have phantom reads
        Account account = accountRepository.findById(accountId).orElseThrow();
        BigDecimal startBalance = account.getBalance();
        
        List<Transaction> transactions = transactionRepository.findByAccountId(accountId);
        
        BigDecimal endBalance = account.getBalance();
        // startBalance and endBalance will be same even if other transactions modified it
    }
    
    // SERIALIZABLE: Highest isolation, prevents all phenomena
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public void criticalFinancialOperation(Long accountId) {
        // Completely isolated from other transactions
        // Slowest but safest
        Account account = accountRepository.findById(accountId).orElseThrow();
        // Perform critical operations
    }
}
```

### Isolation Level Comparison

```java
@Service
public class IsolationComparisonService {
    
    /**
     * Isolation Levels and Phenomena Prevention:
     * 
     * Level              | Dirty Read | Non-Repeatable Read | Phantom Read
     * -------------------|------------|---------------------|-------------
     * READ_UNCOMMITTED   | Possible   | Possible            | Possible
     * READ_COMMITTED     | Prevented  | Possible            | Possible  
     * REPEATABLE_READ    | Prevented  | Prevented           | Possible
     * SERIALIZABLE       | Prevented  | Prevented           | Prevented
     */
    
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void demonstrateNonRepeatableRead(Long productId) {
        // First read
        Product product = productRepository.findById(productId).orElseThrow();
        BigDecimal price1 = product.getPrice();
        
        // Another transaction might update the price here
        
        // Second read - might be different
        product = productRepository.findById(productId).orElseThrow();
        BigDecimal price2 = product.getPrice();
        
        // price1 might not equal price2
    }
    
    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public void demonstratePhantomRead() {
        // Count products
        long count1 = productRepository.count();
        
        // Another transaction might insert new products here
        
        // Count again - might be different (phantom reads)
        long count2 = productRepository.count();
        
        // count1 might not equal count2
    }
}
```

---

## Transaction Configuration

### Multiple Transaction Managers

```java
@Configuration
@EnableTransactionManagement
public class MultipleTransactionManagerConfig {
    
    @Bean
    @Primary
    public PlatformTransactionManager primaryTransactionManager(
            @Qualifier("primaryDataSource") DataSource primaryDataSource) {
        return new DataSourceTransactionManager(primaryDataSource);
    }
    
    @Bean
    public PlatformTransactionManager secondaryTransactionManager(
            @Qualifier("secondaryDataSource") DataSource secondaryDataSource) {
        return new DataSourceTransactionManager(secondaryDataSource);
    }
}

@Service
public class MultiDataSourceService {
    
    // Use default (primary) transaction manager
    @Transactional
    public void primaryDatabaseOperation() {
        // Uses primary transaction manager
    }
    
    // Specify transaction manager explicitly
    @Transactional("secondaryTransactionManager")
    public void secondaryDatabaseOperation() {
        // Uses secondary transaction manager
    }
    
    // Using qualifier with value
    @Transactional(value = "secondaryTransactionManager", 
                  propagation = Propagation.REQUIRES_NEW)
    public void independentSecondaryOperation() {
        // New transaction with secondary manager
    }
}
```

### Programmatic Transaction Management

```java
@Service
public class ProgrammaticTransactionService {
    
    @Autowired
    private PlatformTransactionManager transactionManager;
    
    @Autowired
    private TransactionTemplate transactionTemplate;
    
    // Using TransactionTemplate
    public void executeInTransaction() {
        transactionTemplate.execute(status -> {
            try {
                // Perform database operations
                userRepository.save(new User());
                orderRepository.save(new Order());
                return "Success";
            } catch (Exception e) {
                status.setRollbackOnly();
                throw e;
            }
        });
    }
    
    // Using PlatformTransactionManager directly
    public void manualTransactionManagement() {
        DefaultTransactionDefinition def = new DefaultTransactionDefinition();
        def.setIsolationLevel(TransactionDefinition.ISOLATION_READ_COMMITTED);
        def.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
        def.setTimeout(30);
        
        TransactionStatus status = transactionManager.getTransaction(def);
        
        try {
            // Perform operations
            performDatabaseOperations();
            
            transactionManager.commit(status);
        } catch (Exception e) {
            transactionManager.rollback(status);
            throw e;
        }
    }
    
    // Configure TransactionTemplate
    @PostConstruct
    public void configureTransactionTemplate() {
        transactionTemplate.setIsolationLevel(
            TransactionDefinition.ISOLATION_READ_COMMITTED);
        transactionTemplate.setTimeout(30);
        transactionTemplate.setReadOnly(false);
    }
}
```

### Transaction Synchronization

```java
@Service
public class TransactionSynchronizationService {
    
    @Transactional
    public void performOperationWithSynchronization() {
        // Register synchronization callbacks
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                
                @Override
                public void suspend() {
                    log.info("Transaction suspended");
                }
                
                @Override
                public void resume() {
                    log.info("Transaction resumed");
                }
                
                @Override
                public void flush() {
                    log.info("Transaction flushed");
                }
                
                @Override
                public void beforeCommit(boolean readOnly) {
                    log.info("Before commit, readOnly: " + readOnly);
                    // Perform pre-commit operations
                }
                
                @Override
                public void beforeCompletion() {
                    log.info("Before completion");
                }
                
                @Override
                public void afterCommit() {
                    log.info("After commit - send notifications");
                    // Send emails, publish events, etc.
                    eventPublisher.publishEvent(new TransactionCommittedEvent());
                }
                
                @Override
                public void afterCompletion(int status) {
                    if (status == STATUS_COMMITTED) {
                        log.info("Transaction committed successfully");
                    } else if (status == STATUS_ROLLED_BACK) {
                        log.info("Transaction rolled back");
                    }
                }
            }
        );
        
        // Perform transactional operations
        performDatabaseOperations();
    }
}
```

---

## Reactive Transactions

### @Transactional with Reactive Streams

```java
@Service
public class ReactiveTransactionService {
    
    @Autowired
    private ReactiveUserRepository userRepository;
    
    // Reactive transaction with Mono
    @Transactional
    public Mono<User> createUserReactive(UserDto userDto) {
        return Mono.just(userDto)
            .map(dto -> new User(dto))
            .flatMap(userRepository::save)
            .doOnSuccess(user -> log.info("User created: " + user.getId()))
            .doOnError(error -> log.error("Failed to create user", error));
    }
    
    // Reactive transaction with Flux
    @Transactional
    public Flux<User> processUsersReactive(Flux<UserDto> userDtos) {
        return userDtos
            .map(dto -> new User(dto))
            .flatMap(userRepository::save)
            .onErrorResume(error -> {
                log.error("Error processing users", error);
                return Flux.empty();
            });
    }
    
    // Reactive transaction with timeout
    @Transactional(timeout = 5)
    public Mono<Order> processOrderReactive(OrderDto orderDto) {
        return createOrder(orderDto)
            .flatMap(this::validateOrder)
            .flatMap(this::saveOrder)
            .timeout(Duration.ofSeconds(5))
            .doOnSuccess(order -> publishOrderEvent(order));
    }
}

@Configuration
@EnableTransactionManagement
@EnableReactiveMongoRepositories
public class ReactiveTransactionConfig {
    
    @Bean
    public ReactiveTransactionManager transactionManager(
            ReactiveMongoDatabaseFactory factory) {
        return new ReactiveMongoTransactionManager(factory);
    }
}
```

---

## Advanced Transaction Management

### Event Publishing with Transactions

```java
@Service
public class TransactionalEventService {
    
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    @Transactional
    public Order createOrder(OrderDto orderDto) {
        Order order = new Order(orderDto);
        order = orderRepository.save(order);
        
        // Publish event - will be handled based on transaction phase
        eventPublisher.publishEvent(new OrderCreatedEvent(order));
        
        return order;
    }
}

@Component
public class TransactionalEventListener {
    
    // Execute after successful commit
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleOrderCreatedAfterCommit(OrderCreatedEvent event) {
        // Send email notification
        emailService.sendOrderConfirmation(event.getOrder());
    }
    
    // Execute after rollback
    @TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
    public void handleOrderCreatedAfterRollback(OrderCreatedEvent event) {
        // Log failed order creation
        log.error("Order creation rolled back: " + event.getOrder().getId());
    }
    
    // Execute after transaction completes (commit or rollback)
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMPLETION)
    public void handleOrderCreatedAfterCompletion(OrderCreatedEvent event) {
        // Cleanup temporary resources
        cleanupTempData(event.getOrder().getId());
    }
    
    // Execute before commit
    @TransactionalEventListener(phase = TransactionPhase.BEFORE_COMMIT)
    public void handleOrderCreatedBeforeCommit(OrderCreatedEvent event) {
        // Final validation before commit
        validateOrderBeforeCommit(event.getOrder());
    }
    
    // Conditional event handling
    @TransactionalEventListener(
        condition = "#event.order.total > 1000",
        phase = TransactionPhase.AFTER_COMMIT
    )
    public void handleLargeOrder(OrderCreatedEvent event) {
        // Special handling for large orders
        notifyManagement(event.getOrder());
    }
}
```

### Retry with Transactions

```java
@Service
public class RetryableTransactionService {
    
    @Retryable(
        value = {TransientDataAccessException.class},
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000)
    )
    @Transactional
    public void retryableTransaction() {
        // This method will be retried up to 3 times
        // Each retry starts a new transaction
        performDatabaseOperation();
    }
    
    @Transactional
    public void processWithManualRetry() {
        int maxAttempts = 3;
        int attempt = 0;
        
        while (attempt < maxAttempts) {
            try {
                performOperation();
                break;
            } catch (TransientException e) {
                attempt++;
                if (attempt >= maxAttempts) {
                    throw e;
                }
                // Transaction will rollback and retry
            }
        }
    }
}
```

### Custom Transaction Attributes

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 30,
    readOnly = false,
    rollbackFor = Exception.class
)
public @interface CustomTransactional {
    // Custom transaction annotation with default settings
}

@Service
public class CustomTransactionService {
    
    @CustomTransactional
    public void performCustomTransaction() {
        // Uses custom transaction settings
    }
}
```

---

## Best Practices Summary

1. **Use Declarative Transactions**: Prefer @Transactional over programmatic
2. **Choose Right Propagation**: Understand propagation levels
3. **Set Appropriate Isolation**: Balance consistency and performance
4. **Handle Rollback Rules**: Specify rollbackFor when needed
5. **Use Read-Only**: Mark read-only transactions for optimization
6. **Set Timeouts**: Prevent long-running transactions
7. **Test Transaction Boundaries**: Ensure transactions work as expected
8. **Monitor Transaction Performance**: Use appropriate monitoring tools

## Common Pitfalls to Avoid

- Don't use @Transactional on private methods (proxy limitation)
- Don't catch exceptions silently in transactional methods
- Don't ignore self-invocation issues (calling transactional method from same class)
- Don't use wrong isolation level for your use case
- Don't forget that checked exceptions don't trigger rollback by default
- Don't create long-running transactions (resource locking)
- Don't mix transaction managers without proper configuration