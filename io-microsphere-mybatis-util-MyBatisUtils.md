# MyBatisUtils

**Type:** `Class` | **Module:** `microsphere-mybatis-utils` | **Package:** `io.microsphere.mybatis.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-utils/src/main/java/io/microsphere/mybatis/util/MyBatisUtils.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-utils/src/main/java/io/microsphere/mybatis/util/MyBatisUtils.java)

## Overview

The utility class of MyBatis.

### Declaration

```java
public abstract class MyBatisUtils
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
| `openSession` |  |
| `getConnection` |  |
| `newTransaction` |  |
| `newExecutor` |  |
| `runScript` | Run Script |
| `runScript` | Run Script |
| `doInExecutor` | Do In Executor |
| `doInConnection` | Do In Connection |
| `doInSqlSession` | Do In SqlSession |

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
