# ConditionalOnMyBatisEnabled

**Type:** `Annotation` | **Module:** `microsphere-mybatis-spring-boot` | **Package:** `io.microsphere.mybatis.spring.boot.autoconfigure.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring-boot/src/main/java/io/microsphere/mybatis/spring/boot/autoconfigure/condition/ConditionalOnMyBatisEnabled.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring-boot/src/main/java/io/microsphere/mybatis/spring/boot/autoconfigure/condition/ConditionalOnMyBatisEnabled.java)

## Overview

The `ConditionalOnProperty @ConditionalOnProperty` variant for MyBatis : "microsphere.mybatis.enabled" .

### Example Usage
<pre>{@code
  // Annotate a Spring Boot auto-configuration class to make it conditional on
  // the "microsphere.mybatis.enabled" property (defaults to true when absent):

### Declaration

```java
public @interface ConditionalOnMyBatisEnabled
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.13-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Annotate a Spring Boot auto-configuration class to make it conditional on
  // the "microsphere.mybatis.enabled" property (defaults to true when absent):

  @ConditionalOnMyBatisEnabled
  @Configuration
  public class MyBatisRelatedAutoConfiguration {
      // This configuration is activated by default, or when:
      // microsphere.mybatis.enabled=true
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
import io.microsphere.mybatis.spring.boot.autoconfigure.condition.ConditionalOnMyBatisEnabled;
```

## See Also

- `ConditionalOnProperty`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
