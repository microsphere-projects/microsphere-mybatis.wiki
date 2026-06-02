# MyBatisConfigurationBeanDefintionRegistrar

**Type:** `Class` | **Module:** `microsphere-mybatis-spring` | **Package:** `io.microsphere.mybatis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisConfigurationBeanDefintionRegistrar.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisConfigurationBeanDefintionRegistrar.java)

## Overview

The `ImportBeanDefinitionRegistrar` class for `MyBatisConfiguration`

### Example Usage
<pre>{@code
  // @MyBatisConfiguration triggers this registrar via
  // @Import(MyBatisConfigurationBeanDefintionRegistrar.class).
  // It registers a MyBatis `Configuration` bean named "configuration".

### Declaration

```java
public class MyBatisConfigurationBeanDefintionRegistrar extends BeanCapableImportCandidate implements ImportBeanDefinitionRegistrar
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
// @MyBatisConfiguration triggers this registrar via
  // @Import(MyBatisConfigurationBeanDefintionRegistrar.class).
  // It registers a MyBatis {@link Configuration} bean named "configuration".

  @MyBatisConfiguration(
      cacheEnabled = true,
      mapUnderscoreToCamelCase = true
  )
  @EnableMyBatis
  @Configuration
  public class AppConfig {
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
import io.microsphere.mybatis.spring.annotation.MyBatisConfigurationBeanDefintionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |

## See Also

- `MyBatisConfiguration`
- `ImportBeanDefinitionRegistrar`
- `EnableMyBatis`
- `Configuration`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
