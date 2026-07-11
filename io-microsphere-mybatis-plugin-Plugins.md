# Plugins

**Type:** `Class` | **Module:** `microsphere-mybatis-core` | **Package:** `io.microsphere.mybatis.plugin` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/plugin/Plugins.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-core/src/main/java/io/microsphere/mybatis/plugin/Plugins.java)

## Overview

The utilities class of `Plugin`

### Example Usage
<pre>{@code
  // Get the signature map from an @Intercepts-annotated interceptor

### Declaration

```java
public abstract class Plugins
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
// Get the signature map from an @Intercepts-annotated interceptor
  @Intercepts(@Signature(type = Executor.class, method = "update",
      args = {MappedStatement.class, Object.class}))
  class MyInterceptor implements Interceptor { ... }

  Map<Class<?>, Set<Method>> signatureMap = Plugins.getSignatureMap(new MyInterceptor());
  // signatureMap contains Executor.class -> {update method}

  // Retrieve the Plugin from a wrapped proxy
  Executor executor = new SimpleExecutor(configuration, transaction);
  Object proxy = Plugin.wrap(executor, new MyInterceptor());
  Plugin plugin = Plugins.getPlugin(proxy); // non-null Plugin instance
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
import io.microsphere.mybatis.plugin.Plugins;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getPlugin` | The valid target classes for `Interceptor` |

### Method Details

#### `getPlugin`

```java
public static Plugin getPlugin(Object proxy)
```

The valid target classes for `Interceptor`
/
public static final List> TARGET_CLASSES = ofList(Executor.class, ParameterHandler.class,
ResultSetHandler.class, StatementHandler.class);

/**
The size of `#TARGET_CLASSES`
/
public static final int TARGET_CLASSES_SIZE = TARGET_CLASSES.size();

/**
Get the `Signature` map from the specified `Interceptor` that was annotated `Intercepts`

## See Also

- `Plugin`
- `Intercepts`
- `Signature`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
