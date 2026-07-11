# ExecutorInterceptor

**Type:** `Interface` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorInterceptor.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/ExecutorInterceptor.java)

## Overview

The Interceptor of `Executor`, these methods will be intercepted:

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
  public class AuditExecutorInterceptor implements ExecutorInterceptor {

### Declaration

```java
public interface ExecutorInterceptor extends Prioritized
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
public class AuditExecutorInterceptor implements ExecutorInterceptor {

      @Override
      public void beforeUpdate(InterceptorContext<Executor> context,
              MappedStatement ms, Object parameter) {
          System.out.println("Before update: " + ms.getId());
      }

      @Override
      public void afterUpdate(InterceptorContext<Executor> context,
              MappedStatement ms, Object parameter,
              Integer result, SQLException failure) {
          System.out.println("After update, affected rows: " + result);
      }
  }

  // Register via InterceptingExecutorInterceptor
  ExecutorInterceptor interceptor = new AuditExecutorInterceptor();
  InterceptingExecutorInterceptor plugin =
      new InterceptingExecutorInterceptor(new ExecutorFilter[0], interceptor);
  configuration.addInterceptor(plugin);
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
import io.microsphere.mybatis.executor.ExecutorInterceptor;
```

## See Also

- `Executor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
