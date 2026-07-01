# MyBatisCloudAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-mybatis-spring-cloud` | **Package:** `io.microsphere.mybatis.spring.cloud.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring-cloud/src/main/java/io/microsphere/mybatis/spring/cloud/autoconfigure/MyBatisCloudAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring-cloud/src/main/java/io/microsphere/mybatis/spring/cloud/autoconfigure/MyBatisCloudAutoConfiguration.java)

## Overview

The Auto-`Configuration` for MyBatis Spring Cloud

### Example Usage
<pre>`// Automatically applied by Spring Cloud when the dependency is on the classpath
  // and microsphere.mybatis.enabled is true (default).
  // Exposes MyBatis feature information via Spring Cloud Actuator HasFeatures.

  // application.properties:
  // microsphere.mybatis.enabled=true
`</pre>

### Declaration

```java
public class MyBatisCloudAutoConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.11-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Automatically applied by Spring Cloud when the dependency is on the classpath
  // and microsphere.mybatis.enabled is true (default).
  // Exposes MyBatis feature information via Spring Cloud Actuator HasFeatures.

  // application.properties:
  // microsphere.mybatis.enabled=true
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-spring-cloud</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.spring.cloud.autoconfigure.MyBatisCloudAutoConfiguration;
```

## See Also

- `Configuration`
- `org.mybatis.spring.boot.autoconfigure.MybatisAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
