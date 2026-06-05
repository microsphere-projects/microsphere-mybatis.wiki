# InterceptingExecutor

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/InterceptingExecutor.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/InterceptingExecutor.java)

## Overview

Delegating `Executor`

### Example Usage
<pre>`// Wrap a real executor with filters and make it part of the plugin chain
  Executor delegate = configuration.newExecutor(transaction);
  ExecutorFilter filter = new LoggingExecutorFilter();
  InterceptingExecutor interceptingExecutor =
      new InterceptingExecutor(delegate, null, filter);

  // All Executor calls are now routed through the filter chain
  List users = interceptingExecutor.query(ms, param, RowBounds.DEFAULT,
      Executor.NO_RESULT_HANDLER);
`</pre>

### Declaration

```java
public class InterceptingExecutor implements Executor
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
// Wrap a real executor with filters and make it part of the plugin chain
  Executor delegate = configuration.newExecutor(transaction);
  ExecutorFilter filter = new LoggingExecutorFilter();
  InterceptingExecutor interceptingExecutor =
      new InterceptingExecutor(delegate, null, filter);

  // All Executor calls are now routed through the filter chain
  List<User> users = interceptingExecutor.query(ms, param, RowBounds.DEFAULT,
      Executor.NO_RESULT_HANDLER);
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
import io.microsphere.mybatis.executor.InterceptingExecutor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDelegate` | Construct an `InterceptingExecutor` that wraps the given delegate with the supplied filters. |
| `getProperties` | Get the `Properties` associated with this executor. |
| `getExecutorFilters` | Get the array of `ExecutorFilter` instances applied by this executor. |

### Method Details

#### `getDelegate`

```java
public Executor getDelegate()
```

Construct an `InterceptingExecutor` that wraps the given delegate with the supplied filters.

#### `getProperties`

```java
public Properties getProperties()
```

Get the `Properties` associated with this executor.

#### `getExecutorFilters`

```java
public ExecutorFilter[] getExecutorFilters()
```

Get the array of `ExecutorFilter` instances applied by this executor.

## See Also

- `Executor`
- `ExecutorInterceptor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
