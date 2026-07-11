# EnableMyBatisExtension

**Type:** `Annotation` | **Module:** `microsphere-mybatis-spring` | **Package:** `io.microsphere.mybatis.spring.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/EnableMyBatisExtension.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring/src/main/java/io/microsphere/mybatis/spring/annotation/EnableMyBatisExtension.java)

## Overview

Enables Spring's annotation-driven MyBatis extension, allowing for the customization of MyBatis `Executor`
behavior through `ExecutorFilter` and `ExecutorInterceptor` beans.



This annotation imports `MyBatisExtensionBeanDefinitionRegistrar` to register necessary beans.

### Example Usage
<pre class="code">
&#064;Configuration
&#064;EnableMyBatisExtension(interceptExecutor = true)
public class MyBatisConfig {

    &#064;Bean
    public ExecutorInterceptor myCustomInterceptor() {
        return new MyCustomExecutorInterceptor();
    }
}
</pre>

### Declaration

```java
public @interface EnableMyBatisExtension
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
import io.microsphere.mybatis.spring.annotation.EnableMyBatisExtension;
```

## See Also

- `Plugin`
- `Executor`
- `ExecutorFilter`
- `ExecutorInterceptor`
- `InterceptingExecutor`
- `InterceptingExecutorInterceptor`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
