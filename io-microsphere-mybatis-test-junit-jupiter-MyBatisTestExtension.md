# MyBatisTestExtension

**Type:** `Class` | **Module:** `microsphere-mybatis-test` | **Package:** `io.microsphere.mybatis.test.junit.jupiter` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-test/src/main/java/io/microsphere/mybatis/test/junit/jupiter/MyBatisTestExtension.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-test/src/main/java/io/microsphere/mybatis/test/junit/jupiter/MyBatisTestExtension.java)

## Overview

The JUnit Jupiter Test `Extension` of MyBatis

### Declaration

```java
public class MyBatisTestExtension implements BeforeAllCallback, AfterAllCallback, AfterEachCallback,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.5-SNAPSHOT`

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
    <artifactId>microsphere-mybatis-test</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.test.junit.jupiter.MyBatisTestExtension;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `beforeAll` |  |
| `afterAll` |  |
| `postProcessTestInstance` |  |
| `afterEach` |  |
| `supportsParameter` |  |
| `isComponentType` |  |

## See Also

- `MyBatisTest`
- `MyBatisRuntime`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
