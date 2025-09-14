# Spring AOP (Aspect-Oriented Programming) Annotations 🎯

Complete guide to Spring AOP annotations for cross-cutting concerns like logging, security, transactions, and caching.

## Table of Contents
- [Core AOP Annotations](#core-aop-annotations)
- [Pointcut Expressions](#pointcut-expressions)
- [Advice Annotations](#advice-annotations)
- [AspectJ Annotations](#aspectj-annotations)
- [Practical Examples](#practical-examples)

---

## Core AOP Annotations

### @Aspect
**Package**: `org.aspectj.lang.annotation`

Marks a class as an aspect - a modularization of cross-cutting concerns.

```java
@Aspect
@Component
public class LoggingAspect {
    
    private static final Logger logger = LoggerFactory.getLogger(LoggingAspect.class);
    
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        logger.info("Executing: {}", joinPoint.getSignature().toShortString());
    }
}
```

### @EnableAspectJAutoProxy
**Package**: `org.springframework.context.annotation`

Enables support for handling components marked with @Aspect.

```java
@Configuration
@EnableAspectJAutoProxy(proxyTargetClass = true, exposeProxy = true)
public class AopConfig {
    // Configuration class enabling AOP
    // proxyTargetClass=true forces CGLIB proxies
    // exposeProxy=true exposes proxy via AopContext
}

@SpringBootApplication
@EnableAspectJAutoProxy
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### @Pointcut
**Package**: `org.aspectj.lang.annotation`

Defines a pointcut - a predicate that matches join points.

```java
@Aspect
@Component
public class SystemArchitecture {
    
    @Pointcut("within(@org.springframework.stereotype.Repository *)")
    public void inRepositoryLayer() {}
    
    @Pointcut("within(@org.springframework.stereotype.Service *)")
    public void inServiceLayer() {}
    
    @Pointcut("within(@org.springframework.web.bind.annotation.RestController *)")
    public void inWebLayer() {}
    
    @Pointcut("@annotation(org.springframework.transaction.annotation.Transactional)")
    public void transactionalMethod() {}
    
    @Pointcut("execution(public * *(..))")
    public void publicMethod() {}
    
    @Pointcut("execution(* com.example..*.*(..)) && !execution(* com.example.util..*.*(..))")
    public void applicationPackageExcludingUtil() {}
    
    @Pointcut("bean(*Service)")
    public void allServiceBeans() {}
    
    @Pointcut("@within(org.springframework.stereotype.Service)")
    public void allServiceClasses() {}
    
    @Pointcut("@args(com.example.annotation.Validated)")
    public void methodsWithValidatedArgs() {}
    
    @Pointcut("inServiceLayer() && publicMethod()")
    public void publicServiceMethods() {}
}
```

---

## Advice Annotations

### @Before
**Package**: `org.aspectj.lang.annotation`

Advice that executes before a join point.

```java
@Aspect
@Component
public class SecurityAspect {
    
    @Before("@annotation(secured)")
    public void checkSecurity(JoinPoint joinPoint, Secured secured) {
        String[] roles = secured.value();
        // Check if current user has required roles
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        boolean hasRole = Arrays.stream(roles)
            .anyMatch(role -> auth.getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_" + role)));
        
        if (!hasRole) {
            throw new AccessDeniedException("Insufficient privileges");
        }
    }
    
    @Before("execution(* com.example.service.*.save*(..)) && args(entity,..)")
    public void validateBeforeSave(JoinPoint joinPoint, Object entity) {
        logger.info("Validating entity before save: {}", entity);
        // Perform validation
    }
}
```

### @After
**Package**: `org.aspectj.lang.annotation`

Advice that executes after a join point (finally).

```java
@Aspect
@Component
public class ResourceCleanupAspect {
    
    @After("@annotation(com.example.annotation.CleanupRequired)")
    public void cleanup(JoinPoint joinPoint) {
        // Cleanup resources regardless of method outcome
        logger.info("Cleaning up after: {}", joinPoint.getSignature().getName());
        ResourceManager.cleanup();
    }
    
    @After("execution(* com.example.service.FileService.process*(..))")
    public void closeFileStreams() {
        // Ensure file streams are closed
        FileStreamManager.closeAll();
    }
}
```

### @AfterReturning
**Package**: `org.aspectj.lang.annotation`

Advice that executes after successful method execution.

```java
@Aspect
@Component
public class AuditingAspect {
    
    @AfterReturning(
        pointcut = "execution(* com.example.repository.*.save*(..))",
        returning = "result"
    )
    public void auditSaveOperation(JoinPoint joinPoint, Object result) {
        String methodName = joinPoint.getSignature().getName();
        String entityName = result.getClass().getSimpleName();
        
        AuditLog log = new AuditLog();
        log.setOperation("SAVE");
        log.setEntity(entityName);
        log.setEntityId(extractId(result));
        log.setUser(getCurrentUser());
        log.setTimestamp(LocalDateTime.now());
        
        auditRepository.save(log);
    }
    
    @AfterReturning(
        pointcut = "@annotation(cacheable)",
        returning = "result"
    )
    public void cacheResult(JoinPoint joinPoint, Object result, Cacheable cacheable) {
        String key = generateCacheKey(joinPoint);
        cacheManager.put(cacheable.value(), key, result);
    }
}
```

### @AfterThrowing
**Package**: `org.aspectj.lang.annotation`

Advice that executes when a method exits by throwing an exception.

```java
@Aspect
@Component
public class ExceptionHandlingAspect {
    
    private static final Logger logger = LoggerFactory.getLogger(ExceptionHandlingAspect.class);
    
    @AfterThrowing(
        pointcut = "execution(* com.example.service.*.*(..))",
        throwing = "exception"
    )
    public void logException(JoinPoint joinPoint, Exception exception) {
        logger.error("Exception in method: {} with message: {}", 
            joinPoint.getSignature().toShortString(), 
            exception.getMessage(), 
            exception);
        
        // Send alert for critical exceptions
        if (exception instanceof CriticalException) {
            alertingService.sendAlert(exception);
        }
    }
    
    @AfterThrowing(
        pointcut = "@annotation(retryable)",
        throwing = "exception"
    )
    public void handleRetryableException(JoinPoint joinPoint, Exception exception, Retryable retryable) {
        int maxAttempts = retryable.maxAttempts();
        Class<? extends Throwable>[] retryFor = retryable.value();
        
        if (shouldRetry(exception, retryFor)) {
            // Schedule retry
            retryScheduler.scheduleRetry(joinPoint, maxAttempts);
        }
    }
}
```

### @Around
**Package**: `org.aspectj.lang.annotation`

Advice that surrounds a join point - can control method execution.

```java
@Aspect
@Component
public class PerformanceMonitoringAspect {
    
    private static final Logger logger = LoggerFactory.getLogger(PerformanceMonitoringAspect.class);
    
    @Around("@annotation(com.example.annotation.Timed)")
    public Object measureExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long startTime = System.currentTimeMillis();
        
        try {
            // Proceed with method execution
            Object result = joinPoint.proceed();
            return result;
        } finally {
            long endTime = System.currentTimeMillis();
            long executionTime = endTime - startTime;
            
            logger.info("{} executed in {} ms", 
                joinPoint.getSignature().toShortString(), 
                executionTime);
            
            // Store metrics
            metricsCollector.recordExecutionTime(
                joinPoint.getSignature().toShortString(), 
                executionTime
            );
        }
    }
    
    @Around("@annotation(cacheable)")
    public Object cacheMethod(ProceedingJoinPoint joinPoint, Cacheable cacheable) throws Throwable {
        String key = generateCacheKey(joinPoint);
        Cache cache = cacheManager.getCache(cacheable.value());
        
        // Check cache
        Object cachedValue = cache.get(key);
        if (cachedValue != null) {
            logger.debug("Cache hit for key: {}", key);
            return cachedValue;
        }
        
        // Execute method and cache result
        Object result = joinPoint.proceed();
        cache.put(key, result);
        logger.debug("Cached result for key: {}", key);
        
        return result;
    }
    
    @Around("@annotation(retry)")
    public Object retryOperation(ProceedingJoinPoint joinPoint, Retry retry) throws Throwable {
        int maxAttempts = retry.maxAttempts();
        long delay = retry.delay();
        
        Exception lastException = null;
        
        for (int i = 0; i < maxAttempts; i++) {
            try {
                return joinPoint.proceed();
            } catch (Exception e) {
                lastException = e;
                logger.warn("Attempt {} failed: {}", i + 1, e.getMessage());
                
                if (i < maxAttempts - 1) {
                    Thread.sleep(delay);
                }
            }
        }
        
        throw new RetryExhaustedException("Failed after " + maxAttempts + " attempts", lastException);
    }
}
```

---

## AspectJ Annotations

### @DeclareParents
**Package**: `org.aspectj.lang.annotation`

Introduces new interfaces to existing classes.

```java
@Aspect
@Component
public class IntroductionAspect {
    
    @DeclareParents(
        value = "com.example.service.*+",
        defaultImpl = DefaultMonitorable.class
    )
    public static Monitorable mixin;
    
    @Before("execution(* com.example.service.*.*(..)) && this(monitorable)")
    public void monitor(JoinPoint joinPoint, Monitorable monitorable) {
        monitorable.incrementCallCount();
        logger.info("Method {} called {} times", 
            joinPoint.getSignature().getName(), 
            monitorable.getCallCount());
    }
}

interface Monitorable {
    void incrementCallCount();
    int getCallCount();
}

class DefaultMonitorable implements Monitorable {
    private AtomicInteger callCount = new AtomicInteger(0);
    
    public void incrementCallCount() {
        callCount.incrementAndGet();
    }
    
    public int getCallCount() {
        return callCount.get();
    }
}
```

### @DeclarePrecedence
**Package**: `org.aspectj.lang.annotation`

Declares precedence among aspects.

```java
@Aspect
@DeclarePrecedence("SecurityAspect, TransactionAspect, LoggingAspect")
public class AspectPrecedence {
    // Ensures SecurityAspect runs before TransactionAspect
    // and TransactionAspect runs before LoggingAspect
}
```

---

## Practical Examples

### Logging Aspect

```java
@Aspect
@Component
@Slf4j
public class LoggingAspect {
    
    @Pointcut("@within(org.springframework.stereotype.Service)")
    public void serviceLayer() {}
    
    @Before("serviceLayer()")
    public void logMethodEntry(JoinPoint joinPoint) {
        log.debug("Entering method: {} with arguments: {}", 
            joinPoint.getSignature().toShortString(),
            Arrays.toString(joinPoint.getArgs()));
    }
    
    @AfterReturning(pointcut = "serviceLayer()", returning = "result")
    public void logMethodExit(JoinPoint joinPoint, Object result) {
        log.debug("Exiting method: {} with result: {}", 
            joinPoint.getSignature().toShortString(),
            result);
    }
    
    @Around("@annotation(loggable)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint, Loggable loggable) throws Throwable {
        long start = System.currentTimeMillis();
        
        try {
            Object result = joinPoint.proceed();
            long executionTime = System.currentTimeMillis() - start;
            
            if (loggable.logResult()) {
                log.info("{} executed in {}ms with result: {}", 
                    joinPoint.getSignature().toShortString(), 
                    executionTime, 
                    result);
            } else {
                log.info("{} executed in {}ms", 
                    joinPoint.getSignature().toShortString(), 
                    executionTime);
            }
            
            return result;
        } catch (Exception e) {
            log.error("Exception in {}: {}", 
                joinPoint.getSignature().toShortString(), 
                e.getMessage());
            throw e;
        }
    }
}
```

### Caching Aspect

```java
@Aspect
@Component
public class CachingAspect {
    
    @Autowired
    private CacheManager cacheManager;
    
    @Around("@annotation(customCacheable)")
    public Object cache(ProceedingJoinPoint joinPoint, CustomCacheable customCacheable) throws Throwable {
        String cacheName = customCacheable.value();
        String key = generateKey(joinPoint, customCacheable.key());
        
        Cache cache = cacheManager.getCache(cacheName);
        Cache.ValueWrapper cached = cache.get(key);
        
        if (cached != null) {
            log.debug("Cache hit for key: {}", key);
            return cached.get();
        }
        
        Object result = joinPoint.proceed();
        
        if (result != null || customCacheable.cacheNull()) {
            cache.put(key, result);
            log.debug("Cached result for key: {}", key);
        }
        
        return result;
    }
    
    @After("@annotation(customCacheEvict)")
    public void evict(JoinPoint joinPoint, CustomCacheEvict customCacheEvict) {
        String cacheName = customCacheEvict.value();
        
        if (customCacheEvict.allEntries()) {
            cacheManager.getCache(cacheName).clear();
            log.debug("Cleared all entries from cache: {}", cacheName);
        } else {
            String key = generateKey(joinPoint, customCacheEvict.key());
            cacheManager.getCache(cacheName).evict(key);
            log.debug("Evicted key {} from cache: {}", key, cacheName);
        }
    }
    
    private String generateKey(JoinPoint joinPoint, String keyExpression) {
        if (StringUtils.isEmpty(keyExpression)) {
            return joinPoint.getSignature().toShortString() + 
                   Arrays.toString(joinPoint.getArgs());
        }
        
        // Use SpEL to evaluate key expression
        ExpressionParser parser = new SpelExpressionParser();
        Expression expression = parser.parseExpression(keyExpression);
        EvaluationContext context = new StandardEvaluationContext();
        
        Object[] args = joinPoint.getArgs();
        Parameter[] parameters = ((MethodSignature) joinPoint.getSignature())
            .getMethod().getParameters();
        
        for (int i = 0; i < parameters.length; i++) {
            context.setVariable(parameters[i].getName(), args[i]);
        }
        
        return expression.getValue(context, String.class);
    }
}
```

### Transaction Aspect

```java
@Aspect
@Component
public class TransactionAspect {
    
    @Autowired
    private PlatformTransactionManager transactionManager;
    
    @Around("@annotation(transactional)")
    public Object manageTransaction(ProceedingJoinPoint joinPoint, Transactional transactional) 
            throws Throwable {
        
        DefaultTransactionDefinition def = new DefaultTransactionDefinition();
        def.setPropagationBehavior(transactional.propagation().value());
        def.setIsolationLevel(transactional.isolation().value());
        def.setTimeout((int) transactional.timeout());
        def.setReadOnly(transactional.readOnly());
        
        TransactionStatus status = transactionManager.getTransaction(def);
        
        try {
            Object result = joinPoint.proceed();
            transactionManager.commit(status);
            return result;
        } catch (Exception e) {
            if (shouldRollback(e, transactional)) {
                transactionManager.rollback(status);
                log.error("Transaction rolled back due to: {}", e.getMessage());
            } else {
                transactionManager.commit(status);
            }
            throw e;
        }
    }
    
    private boolean shouldRollback(Exception e, Transactional transactional) {
        Class<?>[] rollbackFor = transactional.rollbackFor();
        Class<?>[] noRollbackFor = transactional.noRollbackFor();
        
        for (Class<?> clazz : noRollbackFor) {
            if (clazz.isAssignableFrom(e.getClass())) {
                return false;
            }
        }
        
        if (rollbackFor.length == 0) {
            return e instanceof RuntimeException;
        }
        
        for (Class<?> clazz : rollbackFor) {
            if (clazz.isAssignableFrom(e.getClass())) {
                return true;
            }
        }
        
        return false;
    }
}
```

### Security Aspect

```java
@Aspect
@Component
public class SecurityAspect {
    
    @Before("@annotation(requiresPermission)")
    public void checkPermission(JoinPoint joinPoint, RequiresPermission requiresPermission) {
        String permission = requiresPermission.value();
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        if (auth == null || !hasPermission(auth, permission)) {
            throw new AccessDeniedException("Permission denied: " + permission);
        }
        
        log.info("Permission {} granted for user {}", permission, auth.getName());
    }
    
    @Around("@annotation(rateLimited)")
    public Object enforceRateLimit(ProceedingJoinPoint joinPoint, RateLimited rateLimited) 
            throws Throwable {
        
        String key = getCurrentUserKey();
        int limit = rateLimited.limit();
        int windowSeconds = rateLimited.windowSeconds();
        
        if (!rateLimiter.tryAcquire(key, limit, windowSeconds)) {
            throw new RateLimitExceededException("Rate limit exceeded");
        }
        
        return joinPoint.proceed();
    }
    
    private boolean hasPermission(Authentication auth, String permission) {
        return auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals(permission));
    }
}
```

### Custom Annotations for AOP

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Loggable {
    boolean logResult() default false;
    boolean logArgs() default true;
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Retry {
    int maxAttempts() default 3;
    long delay() default 1000;
    Class<? extends Exception>[] retryFor() default {Exception.class};
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Timed {
    String value() default "";
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RequiresPermission {
    String value();
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RateLimited {
    int limit() default 10;
    int windowSeconds() default 60;
}
```

---

## Best Practices Summary

1. **Keep Aspects Focused**: Each aspect should handle one concern
2. **Use Appropriate Advice**: Choose the right advice type for your needs
3. **Order Aspects**: Use @Order or @DeclarePrecedence when order matters
4. **Avoid Circular Dependencies**: Be careful with aspects calling advised methods
5. **Performance Considerations**: Limit pointcut scope to minimize overhead
6. **Exception Handling**: Handle exceptions appropriately in aspects
7. **Testing**: Test aspects separately from business logic
8. **Documentation**: Document aspect behavior clearly

## Common Pitfalls to Avoid

- Don't use AOP for core business logic
- Don't create overly broad pointcuts
- Don't forget that aspects don't work on private methods
- Don't ignore proxy limitations (self-invocation issues)
- Don't forget to enable AspectJ auto-proxy
- Don't use field injection in aspects (use constructor injection)