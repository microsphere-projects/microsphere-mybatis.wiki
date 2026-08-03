# EnableMyBatis

**Type:** `Annotation` | **Module:** `microsphere-mybatis-spring` | **Package:** `io.microsphere.mybatis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/EnableMyBatis.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/EnableMyBatis.java)

## Overview

Enables Spring's annotation-driven MyBatis capability, similar to the offical
MyBatis Spring Boot Starter

### Example Usage
<pre>{@code
  // Minimal configuration – picks up the primary DataSource and Configuration beans

### Declaration

```java
public @interface EnableMyBatis
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.15-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Minimal configuration – picks up the primary DataSource and Configuration beans
  @EnableMyBatis
  @Configuration
  public class AppConfig {
  }

  // Explicit XML config, mapper locations and executor type
  @EnableMyBatis(
      configLocation = "classpath:/mybatis/config.xml",
      mapperLocations = {"classpath*:/mybatis/mapper/*.xml"},
      executorType = ExecutorType.REUSE
  )
  @Configuration
  public class MyBatisConfig {
  }
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-spring</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.spring.annotation.EnableMyBatis;
```

## See Also

- `MyBatisBeanDefinitionRegistrar`
- `MyBatisConfiguration`
- `MapperScan`
- `MapperScans`
- `Configuration`
- `SqlSessionFactoryBean`
- `SqlSessionTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
