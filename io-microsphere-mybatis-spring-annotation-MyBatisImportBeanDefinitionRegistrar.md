# MyBatisImportBeanDefinitionRegistrar

**Type:** `Class` | **Module:** `microsphere-mybatis-spring` | **Package:** `io.microsphere.mybatis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisImportBeanDefinitionRegistrar.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/MyBatisImportBeanDefinitionRegistrar.java)

## Overview

Abstract `ImportBeanDefinitionRegistrar` for Microsphere MyBatis @Enable Annotation-driven configuration

### Declaration

```java
abstract class MyBatisImportBeanDefinitionRegistrar<A extends Annotation> extends BeanCapableImportCandidate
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-spring</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.spring.annotation.MyBatisImportBeanDefinitionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |

## See Also

- `ImportBeanDefinitionRegistrar`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
