# MyBatisConfiguration

**Type:** `Annotation` | **Module:** `microsphere-mybatis-spring` | **Package:** `io.microsphere.mybatis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisConfiguration.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisConfiguration.java)

## Overview

The annotation for mybatis core modules' configuration properties, which cannot be used at the same time with the
`EnableMyBatis#configLocation()`.

### Example Usage
<pre>{@code

### Declaration

```java
public @interface MyBatisConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.10-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@MyBatisConfiguration(
      cacheEnabled = true,
      lazyLoadingEnabled = true,
      mapUnderscoreToCamelCase = true,
      defaultExecutorType = ExecutorType.REUSE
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
import io.microsphere.mybatis.spring.annotation.MyBatisConfiguration;
```

## See Also

- `<a href="https://mybatis.org/mybatis-3/configuration.html">MyBatis Configuration</a>`
- `EnableMyBatis`
- `Configuration`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
