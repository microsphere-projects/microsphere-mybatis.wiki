# ExecutorFilterChain

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorFilterChain.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorFilterChain.java)

## Overview

The chain of `ExecutorFilter`

### Example Usage
<pre>`// Build a chain manually (normally done by InterceptingExecutor)
  Executor delegate = configuration.newExecutor(transaction);
  Properties properties = new Properties();
  ExecutorFilter filter1 = new LoggingExecutorFilter();
  ExecutorFilterChain chain = new ExecutorFilterChain(delegate, properties, filter1);

  // Execute an update through the filter chain
  int rows = chain.update(mappedStatement, parameter);
`</pre>

### Declaration

```java
public class ExecutorFilterChain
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
// Build a chain manually (normally done by InterceptingExecutor)
  Executor delegate = configuration.newExecutor(transaction);
  Properties properties = new Properties();
  ExecutorFilter filter1 = new LoggingExecutorFilter();
  ExecutorFilterChain chain = new ExecutorFilterChain(delegate, properties, filter1);

  // Execute an update through the filter chain
  int rows = chain.update(mappedStatement, parameter);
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
import io.microsphere.mybatis.executor.ExecutorFilterChain;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `update` | Construct a new `ExecutorFilterChain`. |
| `query` | Execute `Executor#query(MappedStatement, Object, RowBounds, ResultHandler, CacheKey, BoundSql)` |
| `query` | Execute `Executor#query(MappedStatement, Object, RowBounds, ResultHandler)` |
| `queryCursor` | Execute `Executor#queryCursor(MappedStatement, Object, RowBounds)` |
| `commit` | Execute `Executor#commit(boolean)` through the filter chain. |
| `rollback` | Execute `Executor#rollback(boolean)` through the filter chain. |
| `createCacheKey` | Execute `Executor#createCacheKey(MappedStatement, Object, RowBounds, BoundSql)` |
| `deferLoad` | Execute `Executor#deferLoad(MappedStatement, MetaObject, String, CacheKey, Class)` |
| `getTransaction` | Execute `Executor#getTransaction()` through the filter chain. |
| `close` | Execute `Executor#close(boolean)` through the filter chain. |
| `getExecutor` | Consume (void) an `ExecutorFilter` operation, falling back to the `Executor` when |
| `getProperties` | Get the reference of `Interceptor#setProperties(Properties)` |
| `getFilters` | Get the copy of `ExecutorFilter filters` |
| `getSize` | Get the size of `ExecutorFilter filters` |
| `getPosition` | Get the current position of `ExecutorFilter filters` |

### Method Details

#### `query`

```java
public <E> List<E> query(MappedStatement ms, Object parameter, RowBounds rowBounds, ResultHandler resultHandler, CacheKey cacheKey, BoundSql boundSql)
```

Execute `Executor#query(MappedStatement, Object, RowBounds, ResultHandler, CacheKey, BoundSql)`
through the filter chain.

#### `query`

```java
public <E> List<E> query(MappedStatement ms, Object parameter, RowBounds rowBounds, ResultHandler resultHandler)
```

Execute `Executor#query(MappedStatement, Object, RowBounds, ResultHandler)`
through the filter chain.

#### `queryCursor`

```java
public <E> Cursor<E> queryCursor(MappedStatement ms, Object parameter, RowBounds rowBounds)
```

Execute `Executor#queryCursor(MappedStatement, Object, RowBounds)`
through the filter chain.

#### `commit`

```java
public void commit(boolean required)
```

Execute `Executor#commit(boolean)` through the filter chain.

#### `rollback`

```java
public void rollback(boolean required)
```

Execute `Executor#rollback(boolean)` through the filter chain.

#### `createCacheKey`

```java
public CacheKey createCacheKey(MappedStatement ms, Object parameter, RowBounds rowBounds, BoundSql boundSql)
```

Execute `Executor#createCacheKey(MappedStatement, Object, RowBounds, BoundSql)`
through the filter chain.

#### `deferLoad`

```java
public void deferLoad(MappedStatement ms, MetaObject resultObject, String property, CacheKey key, Class<?> targetType)
```

Execute `Executor#deferLoad(MappedStatement, MetaObject, String, CacheKey, Class)`
through the filter chain.

#### `getTransaction`

```java
public Transaction getTransaction()
```

Execute `Executor#getTransaction()` through the filter chain.

#### `close`

```java
public void close(boolean forceRollback)
```

Execute `Executor#close(boolean)` through the filter chain.

#### `getExecutor`

```java
public Executor getExecutor()
```

Consume (void) an `ExecutorFilter` operation, falling back to the `Executor` when
no more filters remain.  Any checked exception thrown by the consumers is wrapped into a
`RuntimeException`.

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
