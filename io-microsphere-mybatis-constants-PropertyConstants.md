# PropertyConstants

**Type:** `Interface` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.constants` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/constants/PropertyConstants.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/constants/PropertyConstants.java)

## Overview

The constants class for MyBatis

### Example Usage
<pre>`// Check the fully-qualified property name used to enable/disable Microsphere MyBatis
  String name = PropertyConstants.MICROSPHERE_MYBATIS_ENABLED_PROPERTY_NAME;
  // "microsphere.mybatis.enabled"

  // application.properties:
  // microsphere.mybatis.enabled=true
`</pre>

### Declaration

```java
public interface PropertyConstants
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
// Check the fully-qualified property name used to enable/disable Microsphere MyBatis
  String name = PropertyConstants.MICROSPHERE_MYBATIS_ENABLED_PROPERTY_NAME;
  // "microsphere.mybatis.enabled"

  // application.properties:
  // microsphere.mybatis.enabled=true
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-core</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.constants.PropertyConstants;
```

## See Also

- `ConfigurationProperty`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
