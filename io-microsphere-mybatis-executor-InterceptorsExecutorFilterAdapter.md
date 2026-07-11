# InterceptorsExecutorFilterAdapter

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/InterceptorsExecutorFilterAdapter.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/InterceptorsExecutorFilterAdapter.java)

## Overview

`ExecutorFilter` Adapter based on the one or more `ExecutorInterceptor interceptors`

### Example Usage
<pre>`// Wrap one or more ExecutorInterceptors as a single ExecutorFilter
  ExecutorInterceptor logging = new LoggingExecutorInterceptor();
  InterceptorsExecutorFilterAdapter adapter =
      new InterceptorsExecutorFilterAdapter(new ExecutorInterceptor[]{logging`);

  // Use the adapter in an InterceptingExecutorInterceptor
  InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{adapter});
  configuration.addInterceptor(interceptor);
}</pre>

### Declaration

```java
public class InterceptorsExecutorFilterAdapter implements ExecutorFilter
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
// Wrap one or more ExecutorInterceptors as a single ExecutorFilter
  ExecutorInterceptor logging = new LoggingExecutorInterceptor();
  InterceptorsExecutorFilterAdapter adapter =
      new InterceptorsExecutorFilterAdapter(new ExecutorInterceptor[]{logging});

  // Use the adapter in an InterceptingExecutorInterceptor
  InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{adapter});
  configuration.addInterceptor(interceptor);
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
import io.microsphere.mybatis.executor.InterceptorsExecutorFilterAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `update` |  |
| `query` |  |
| `query` |  |
| `queryCursor` |  |
| `commit` |  |
| `rollback` |  |
| `createCacheKey` |  |
| `deferLoad` |  |
| `getTransaction` |  |
| `close` |  |

## See Also

- `ExecutorInterceptor`
- `ExecutorFilter`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
