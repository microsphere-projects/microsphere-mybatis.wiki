# MyBatisUtils

**Type:** `Class` | **Module:** `microsphere-mybatis-utils` | **Package:** `io.microsphere.mybatis.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-utils/src/main/java/io/microsphere/mybatis/util/MyBatisUtils.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-utils/src/main/java/io/microsphere/mybatis/util/MyBatisUtils.java)

## Overview

The utility class of MyBatis.

### Example Usage
<pre>`// Load properties
  Properties props = MyBatisUtils.loadProperties("META-INF/mybatis/mybatis.properties");

  // Build a Configuration
  Configuration configuration = MyBatisUtils.getConfiguration(
      "META-INF/mybatis/config.xml", "default", props);

  // Run a DDL/DML script
  MyBatisUtils.runScript(MyBatisUtils.getDataSource(configuration),
      "META-INF/mybatis/schema.sql");

  // Execute logic inside an Executor
  MyBatisUtils.doInExecutor(configuration, executor -> {
      Transaction tx = executor.getTransaction();
      // ... use executor
  `);
}</pre>

### Declaration

```java
public abstract class MyBatisUtils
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
// Load properties
  Properties props = MyBatisUtils.loadProperties("META-INF/mybatis/mybatis.properties");

  // Build a Configuration
  Configuration configuration = MyBatisUtils.getConfiguration(
      "META-INF/mybatis/config.xml", "default", props);

  // Run a DDL/DML script
  MyBatisUtils.runScript(MyBatisUtils.getDataSource(configuration),
      "META-INF/mybatis/schema.sql");

  // Execute logic inside an Executor
  MyBatisUtils.doInExecutor(configuration, executor -> {
      Transaction tx = executor.getTransaction();
      // ... use executor
  });
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-utils</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.util.MyBatisUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `loadProperties` | Load Default MyBatis Properties |
| `getConfiguration` | Get MyBatis Configuration |
| `getConfiguration` | Get MyBatis Configuration |
| `getConfiguration` | Get MyBatis Configuration |
| `getEnvironment` | Get MyBatis Environment from MyBatis Configuration |
| `getDataSource` | Get MyBatis DataSource from MyBatis Configuration |
| `getDataSource` | Get MyBatis DataSource from MyBatis Environment |
| `buildSqlSessionFactory` | Build MyBatis SqlSessionFactory |
| `openSession` | Open a new `SqlSession` from the given `Configuration`. |
| `getConnection` | Get a `Connection` from the `SqlSession` opened for the given `Configuration`. |
| `newTransaction` | Create a new `Transaction` for the given `Configuration` and `Connection`. |
| `newExecutor` | Create a new `Executor` from the given `Configuration` and `Connection`. |
| `runScript` | Run Script |
| `runScript` | Run Script |
| `doInExecutor` | Do In Executor |
| `doInConnection` | Do In Connection |
| `doInSqlSession` | Do In SqlSession |

### Method Details

#### `openSession`

```java
public static SqlSession openSession(Configuration configuration)
```

Open a new `SqlSession` from the given `Configuration`.

#### `getConnection`

```java
public static Connection getConnection(Configuration configuration)
```

Get a `Connection` from the `SqlSession` opened for the given `Configuration`.


**Note:** The returned connection is not automatically closed.

#### `newTransaction`

```java
public static Transaction newTransaction(Configuration configuration, Connection connection)
```

Create a new `Transaction` for the given `Configuration` and `Connection`.

#### `newExecutor`

```java
public static Executor newExecutor(Configuration configuration, Connection connection)
```

Create a new `Executor` from the given `Configuration` and `Connection`.

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
