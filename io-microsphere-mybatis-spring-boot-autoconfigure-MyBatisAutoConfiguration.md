# MyBatisAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-mybatis-spring-boot` | **Package:** `io.microsphere.mybatis.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring-boot/src/main/java/io/microsphere/mybatis/spring/boot/autoconfigure/MyBatisAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring-boot/src/main/java/io/microsphere/mybatis/spring/boot/autoconfigure/MyBatisAutoConfiguration.java)

## Overview

The Auto-`Configuration` for MyBatis

### Example Usage
<pre>{@code
  // Automatically applied by Spring Boot when the dependency is on the classpath.
  // To disable, set the following property in application.properties:
  //   microsphere.mybatis.enabled=false

  // To customise, declare ExecutorFilter or ExecutorInterceptor beans:

### Declaration

```java
public class MyBatisAutoConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.17-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Automatically applied by Spring Boot when the dependency is on the classpath.
  // To disable, set the following property in application.properties:
  //   microsphere.mybatis.enabled=false

  // To customise, declare ExecutorFilter or ExecutorInterceptor beans:
  @SpringBootApplication
  public class Application {
      @Bean
      public LoggingExecutorFilter loggingExecutorFilter() {
          return new LoggingExecutorFilter();
      }
  }
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-spring-boot</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.spring.boot.autoconfigure.MyBatisAutoConfiguration;
```

## See Also

- `Configuration`
- `org.mybatis.spring.boot.autoconfigure.MybatisAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
