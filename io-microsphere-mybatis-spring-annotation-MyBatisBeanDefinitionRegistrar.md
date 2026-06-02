# MyBatisBeanDefinitionRegistrar

**Type:** `Class` | **Module:** `microsphere-mybatis-spring` | **Package:** `io.microsphere.mybatis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisBeanDefinitionRegistrar.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisBeanDefinitionRegistrar.java)

## Overview

`ImportBeanDefinitionRegistrar` class for `EnableMyBatis`

### Example Usage
<pre>{@code
  // This registrar is triggered automatically when @EnableMyBatis is present.
  // It registers SqlSessionFactory, SqlSessionTemplate, and optionally
  // InterceptingExecutorInterceptor bean definitions.

### Declaration

```java
public class MyBatisBeanDefinitionRegistrar extends BeanCapableImportCandidate implements ImportBeanDefinitionRegistrar
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.8-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// This registrar is triggered automatically when @EnableMyBatis is present.
  // It registers SqlSessionFactory, SqlSessionTemplate, and optionally
  // InterceptingExecutorInterceptor bean definitions.

  @EnableMyBatis
  @Configuration
  public class AppConfig {
      // SqlSessionFactory  bean name: "sqlSessionFactory"
      // SqlSessionTemplate bean name: "sqlSessionTemplate"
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
import io.microsphere.mybatis.spring.annotation.MyBatisBeanDefinitionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |

## See Also

- `EnableMyBatis`
- `BeanCapableImportCandidate`
- `SqlSessionFactoryBean`
- `SqlSessionFactory`
- `SqlSessionTemplate`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
