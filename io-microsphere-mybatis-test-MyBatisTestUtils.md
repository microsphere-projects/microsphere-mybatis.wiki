# MyBatisTestUtils

**Type:** `Class` | **Module:** `microsphere-mybatis-test` | **Package:** `io.microsphere.mybatis.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-test/src/main/java/io/microsphere/mybatis/test/MyBatisTestUtils.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-test/src/main/java/io/microsphere/mybatis/test/MyBatisTestUtils.java)

## Overview

The constants interface of MyBatis Test.

### Declaration

```java
public abstract class MyBatisTestUtils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.17-SNAPSHOT`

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
    <artifactId>microsphere-mybatis-test</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.test.MyBatisTestUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `loadDefaultProperties` | Default MyBatis Configuration Resource Name |
| `getDefaultConfiguration` | Get Default MyBatis Configuration |
| `getDefaultDataSource` | Get Default MyBatis DataSource |
| `getDefaultEnvironment` | Get Default MyBatis Environment |
| `buildDefaultSqlSessionFactory` | Build Default MyBatis SqlSessionFactory |
| `runCreateDatabaseScript` | Run Create Database Script |
| `runDestroyDatabaseScript` | Run Destroy Database Script |

### Method Details

#### `loadDefaultProperties`

```java
public static Properties loadDefaultProperties()
```

Default MyBatis Configuration Resource Name
/
public static final String DEFAULT_CONFIG_RESOURCE_NAME = "META-INF/mybatis/config.xml";

/**
Empty MyBatis Configuration Resource Name
/
public static final String EMPTY_CONFIG_RESOURCE_NAME = "META-INF/mybatis/empty-config.xml";

/**
Default MyBatis Environment ID
/
public static final String DEFAULT_ENVIRONMENT_ID = "testing";

/**
Default MyBatis Properties Resource Name
/
public static final String DEFAULT_PROPERTIES_RESOURCE_NAME = "META-INF/mybatis/mybatis.properties";

/**
Initialization DB Script Resource Name
/
public static final String INIT_DB_SCRIPT_RESOURCE_NAME = "META-INF/sql/init-db.sql";

/**
Destroy DB Script Resource Name
/
public static final String DESTROY_DB_SCRIPT_RESOURCE_NAME = "META-INF/sql/destroy-db.sql";

/**
The type alias of `User`
/
public static final String USER_TYPE_ALIAS = "user";

/**
The type alias of `Child`
/
public static final String CHILD_TYPE_ALIAS = "child";

/**
The type alias of `Father`
/
public static final String FATHER_TYPE_ALIAS = "father";

/**
Load Default MyBatis Properties

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
