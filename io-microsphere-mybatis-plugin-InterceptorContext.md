# InterceptorContext

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.plugin` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/plugin/InterceptorContext.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/plugin/InterceptorContext.java)

## Overview

The Context of `Interceptor`

### Declaration

```java
public class InterceptorContext<T>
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
    <artifactId>microsphere-mybatis-core</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.plugin.InterceptorContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getTarget` | The intercepted target, e.g: `Executor` |
| `getProperties` | Get the reference of `Interceptor#setProperties(Properties)` |
| `setStartTime` | Set the start time of the execution. |
| `getStartTime` | Get the start time of the execution. |
| `setAttribute` | Set the attribute name and value. |
| `hasAttribute` | Check whether the attribute exists by name. |
| `getAttribute` | Get the attribute value by name. |
| `getAttribute` | Get the attribute value by name. |
| `removeAttribute` | Remove the attribute by name. |
| `removeAttributes` | Remove all attributes. |

### Method Details

#### `getTarget`

```java
public T getTarget()
```

The intercepted target, e.g: `Executor`
/
private final T target;

/**
the copy `Map` of `Interceptor#setProperties(Properties)`
/

#### `getProperties`

```java
public Properties getProperties()
```

Get the reference of `Interceptor#setProperties(Properties)`

## See Also

- `Interceptor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
