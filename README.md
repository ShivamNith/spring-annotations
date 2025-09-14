# Spring & Spring Boot Annotations Master Guide 📚

A comprehensive cheat sheet for mastering Spring and Spring Boot annotations with practical examples and detailed explanations.

## 📋 Table of Contents

### Core Concepts
1. **[Core Spring Annotations](./01-core-spring-annotations.md)**
   - Dependency Injection (`@Autowired`, `@Inject`, `@Resource`)
   - Component Scanning (`@Component`, `@Service`, `@Repository`, `@Controller`)
   - Configuration (`@Configuration`, `@Bean`, `@Import`)
   - Scopes and Lifecycle

2. **[Spring Boot Specific Annotations](./02-spring-boot-annotations.md)**
   - `@SpringBootApplication` and its components
   - Auto-configuration annotations
   - Properties and Configuration
   - Conditional annotations

### Web Development
3. **[Spring Web & REST Annotations](./03-spring-web-annotations.md)**
   - Request Mapping (`@RequestMapping`, `@GetMapping`, etc.)
   - Request/Response handling
   - REST Controller annotations
   - Exception handling

### Data Access
4. **[Spring Data & JPA Annotations](./04-spring-data-jpa-annotations.md)**
   - Entity mapping
   - Repository annotations
   - Query annotations
   - Relationships and cascading

### Security
5. **[Spring Security Annotations](./05-spring-security-annotations.md)**
   - Method-level security
   - Authentication annotations
   - Authorization annotations

### Advanced Topics
6. **[Spring AOP Annotations](./06-spring-aop-annotations.md)**
   - Aspect-Oriented Programming
   - Pointcuts and Advices
   - Cross-cutting concerns

7. **[Spring Testing Annotations](./07-spring-testing-annotations.md)**
   - Unit testing
   - Integration testing
   - Mock annotations

8. **[Spring Validation Annotations](./08-spring-validation-annotations.md)**
   - Bean validation
   - Custom validators
   - Validation groups

9. **[Spring Transaction Annotations](./09-spring-transaction-annotations.md)**
   - Transaction management
   - Propagation and isolation
   - Rollback rules

## 🚀 Quick Start

Each section contains:
- **Annotation name and package**
- **Purpose and use cases**
- **Practical code examples**
- **Important attributes and their meanings**
- **Best practices and common pitfalls**

## 📖 How to Use This Guide

1. **For Beginners**: Start with Core Spring Annotations to understand the fundamentals
2. **For Web Development**: Focus on Spring Web & REST Annotations
3. **For Backend Development**: Prioritize Spring Data & JPA Annotations
4. **For Full-Stack**: Go through all sections in order

## 🎯 Learning Path

```mermaid
graph LR
    A[Core Spring] --> B[Spring Boot]
    B --> C[Spring Web]
    C --> D[Spring Data]
    D --> E[Spring Security]
    E --> F[Advanced Topics]
```

## 💡 Pro Tips

- Each annotation file includes real-world examples
- Code snippets are production-ready
- Common mistakes and how to avoid them are highlighted
- Best practices are emphasized throughout

## 🔧 Prerequisites

- Java 8 or higher
- Basic understanding of Java
- Maven or Gradle build tool knowledge (helpful but not required)

## 📚 Additional Resources

- [Official Spring Documentation](https://spring.io/docs)
- [Spring Boot Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Guides](https://spring.io/guides)

---

**Note**: This guide covers Spring Framework 5.x/6.x and Spring Boot 2.x/3.x annotations. Examples are compatible with the latest stable versions.