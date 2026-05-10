# InterceptingExecutor

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/InterceptingExecutor.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/InterceptingExecutor.java)

## Overview

Delegating `Executor`

### Declaration

```java
public class InterceptingExecutor implements Executor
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
import io.microsphere.mybatis.executor.InterceptingExecutor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `update` |  |
| `query` |  |
| `query` |  |
| `queryCursor` |  |
| `flushStatements` |  |
| `commit` |  |
| `rollback` |  |
| `createCacheKey` |  |
| `isCached` |  |
| `clearLocalCache` |  |
| `deferLoad` |  |
| `getTransaction` |  |
| `close` |  |
| `isClosed` |  |
| `setExecutorWrapper` |  |
| `getDelegate` |  |
| `getProperties` |  |
| `getExecutorFilters` |  |

## See Also

- `Executor`
- `ExecutorInterceptor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
