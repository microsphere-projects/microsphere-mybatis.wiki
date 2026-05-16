# ExecutorFilterChain

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorFilterChain.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorFilterChain.java)

## Overview

The chain of `ExecutorFilter`

### Declaration

```java
public class ExecutorFilterChain
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.6-SNAPSHOT`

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
import io.microsphere.mybatis.executor.ExecutorFilterChain;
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
| `getExecutor` | Get the `Executor` |
| `getProperties` | Get the reference of `Interceptor#setProperties(Properties)` |
| `getFilters` | Get the copy of `ExecutorFilter filters` |
| `getSize` | Get the size of `ExecutorFilter filters` |
| `getPosition` | Get the current position of `ExecutorFilter filters` |

### Method Details

#### `getProperties`

```java
public Properties getProperties()
```

Get the reference of `Interceptor#setProperties(Properties)`

#### `getPosition`

```java
public int getPosition()
```

Get the current position of `ExecutorFilter filters`

## See Also

- `Executor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
