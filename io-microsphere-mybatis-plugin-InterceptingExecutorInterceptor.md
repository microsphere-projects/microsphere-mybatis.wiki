# InterceptingExecutorInterceptor

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.plugin` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/plugin/InterceptingExecutorInterceptor.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/plugin/InterceptingExecutorInterceptor.java)

## Overview

`Interceptor` class for `Executor` delegates to `ExecutorInterceptor` instances

### Example Usage
<pre>`// Create an interceptor with filters and interceptors
  ExecutorFilter loggingFilter = new LoggingExecutorFilter();
  ExecutorInterceptor loggingInterceptor = new LoggingExecutorInterceptor();
  InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{loggingFilter`, loggingInterceptor);

  // Register the interceptor as a MyBatis plugin
  configuration.addInterceptor(interceptor);
}</pre>

### Declaration

```java
public class InterceptingExecutorInterceptor implements Interceptor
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
// Create an interceptor with filters and interceptors
  ExecutorFilter loggingFilter = new LoggingExecutorFilter();
  ExecutorInterceptor loggingInterceptor = new LoggingExecutorInterceptor();
  InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{loggingFilter}, loggingInterceptor);

  // Register the interceptor as a MyBatis plugin
  configuration.addInterceptor(interceptor);
```

### Method Examples

#### `plugin`

```java
InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{new LoggingExecutorFilter()});
  configuration.addInterceptor(interceptor);
  // MyBatis will call plugin(executor) automatically when opening a session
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
import io.microsphere.mybatis.plugin.InterceptingExecutorInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `intercept` | Constructor with `ExecutorFilter` array and optional `ExecutorInterceptor` instances. |
| `plugin` | Wraps the target `Executor` in an `InterceptingExecutor` so that all registered |
| `setProperties` | Stores the given `Properties` so they can later be made available to filters and |

### Method Details

#### `intercept`

```java
public Object intercept(Invocation invocation)
```

Constructor with `ExecutorFilter` array and optional `ExecutorInterceptor` instances.

#### `plugin`

```java
public Object plugin(Object target)
```

Wraps the target `Executor` in an `InterceptingExecutor` so that all registered
`ExecutorFilter` and `ExecutorInterceptor` instances are applied.  Non-`Executor`
targets are returned unchanged.

### Example Usage
<pre>`InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{new LoggingExecutorFilter()`);
  configuration.addInterceptor(interceptor);
  // MyBatis will call plugin(executor) automatically when opening a session
}</pre>

#### `setProperties`

```java
public void setProperties(Properties properties)
```

Stores the given `Properties` so they can later be made available to filters and
interceptors via `InterceptorContext#getProperties()`.

## See Also

- `Interceptor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
