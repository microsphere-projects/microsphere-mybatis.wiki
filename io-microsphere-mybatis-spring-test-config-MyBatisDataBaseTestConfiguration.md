# MyBatisDataBaseTestConfiguration

**Type:** `Class` | **Module:** `microsphere-mybatis-spring-test` | **Package:** `io.microsphere.mybatis.spring.test.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring-test/src/main/java/io/microsphere/mybatis/spring/test/config/MyBatisDataBaseTestConfiguration.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring-test/src/main/java/io/microsphere/mybatis/spring/test/config/MyBatisDataBaseTestConfiguration.java)

## Overview

The Spring `Configuration @Configuration` class for MyBatis Database test

### Declaration

```java
public class MyBatisDataBaseTestConfiguration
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-spring-test</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.spring.test.config.MyBatisDataBaseTestConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onContextRefreshedEvent` |  |
| `onContextClosedEvent` |  |

## See Also

- `Configuration`
- `DataSource`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
