# LoggingExecutorInterceptor

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/LoggingExecutorInterceptor.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/LoggingExecutorInterceptor.java)

## Overview

`InterceptingExecutor` for Logging with debug level

### Declaration

```java
public class LoggingExecutorInterceptor implements ExecutorInterceptor
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.4-SNAPSHOT`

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
import io.microsphere.mybatis.executor.LoggingExecutorInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `beforeUpdate` |  |
| `afterUpdate` |  |
| `beforeQuery` |  |
| `afterQuery` |  |
| `beforeQueryCursor` |  |
| `afterQueryCursor` |  |
| `beforeCommit` |  |
| `afterCommit` |  |
| `beforeRollback` |  |
| `afterRollback` |  |
| `beforeGetTransaction` |  |
| `afterGetTransaction` |  |
| `beforeCreateCacheKey` |  |
| `afterCreateCacheKey` |  |
| `beforeDeferLoad` |  |
| `afterDeferLoad` |  |
| `beforeClose` |  |
| `afterClose` |  |

## See Also

- `InterceptingExecutor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
