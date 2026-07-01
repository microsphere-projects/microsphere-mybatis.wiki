# Executors

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.executor` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/Executors.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/executor/Executors.java)

## Overview

The utilities class for `Executor`

### Example Usage
<pre>`// Retrieve the real delegate executor from a CachingExecutor
  Executor delegate = new SimpleExecutor(configuration, transaction);
  CachingExecutor cachingExecutor = new CachingExecutor(delegate);

  Executor retrieved = Executors.getDelegate(cachingExecutor);
  // retrieved == delegate
`</pre>

### Declaration

```java
public abstract class Executors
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
// Retrieve the real delegate executor from a CachingExecutor
  Executor delegate = new SimpleExecutor(configuration, transaction);
  CachingExecutor cachingExecutor = new CachingExecutor(delegate);

  Executor retrieved = Executors.getDelegate(cachingExecutor);
  // retrieved == delegate
```

### Method Examples

#### `getDelegate`

```java
Executor delegate = new SimpleExecutor(configuration, transaction);
  CachingExecutor cachingExecutor = new CachingExecutor(delegate);
  Executor retrieved = Executors.getDelegate(cachingExecutor);
  // retrieved == delegate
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
import io.microsphere.mybatis.executor.Executors;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDelegate` | Get the delegate `Executor` from the specified `CachingExecutor`. |

### Method Details

#### `getDelegate`

```java
public static Executor getDelegate(CachingExecutor cachingExecutor)
```

Get the delegate `Executor` from the specified `CachingExecutor`.

### Example Usage
<pre>`Executor delegate = new SimpleExecutor(configuration, transaction);
  CachingExecutor cachingExecutor = new CachingExecutor(delegate);
  Executor retrieved = Executors.getDelegate(cachingExecutor);
  // retrieved == delegate
`</pre>

## See Also

- `Executor`
- `CachingExecutor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
