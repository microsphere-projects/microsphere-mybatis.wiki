# ExecutorFilter

**Type:** `Interface` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorFilter.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorFilter.java)

## Overview

The invocation handler of `Executor`, these methods will be filtered:

    - `Executor#update(MappedStatement, Object)`
    - `Executor#query(MappedStatement, Object, RowBounds, ResultHandler, CacheKey, BoundSql)`
    - `Executor#query(MappedStatement, Object, RowBounds, ResultHandler)`
    - `Executor#queryCursor(MappedStatement, Object, RowBounds)`
    - `Executor#commit(boolean)`
    - `Executor#rollback(boolean)`
    - `Executor#createCacheKey(MappedStatement, Object, RowBounds, BoundSql)`
    - `Executor#deferLoad(MappedStatement, MetaObject, String, CacheKey, Class)`
    - `Executor#getTransaction()`
    - `Executor#close(boolean)`


### Example Usage
<pre>{@code
  public class MetricsExecutorFilter implements ExecutorFilter {

### Declaration

```java
public interface ExecutorFilter extends Prioritized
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
public class MetricsExecutorFilter implements ExecutorFilter {

      @Override
      public int update(MappedStatement ms, Object parameter, ExecutorFilterChain chain)
              throws SQLException {
          long start = System.currentTimeMillis();
          int rows = chain.update(ms, parameter);
          System.out.println("update took " + (System.currentTimeMillis() - start) + " ms");
          return rows;
      }
  }

  // Register via InterceptingExecutorInterceptor
  ExecutorFilter filter = new MetricsExecutorFilter();
  InterceptingExecutorInterceptor interceptor =
      new InterceptingExecutorInterceptor(new ExecutorFilter[]{filter});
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
import io.microsphere.mybatis.executor.ExecutorFilter;
```

## See Also

- `Executor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
