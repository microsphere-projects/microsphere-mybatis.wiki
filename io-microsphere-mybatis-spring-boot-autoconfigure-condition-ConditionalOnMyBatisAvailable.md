# ConditionalOnMyBatisAvailable

**Type:** `Annotation` | **Module:** `microsphere-mybatis-spring-boot` | **Package:** `io.microsphere.mybatis.spring.boot.autoconfigure.condition`

> **Source:** [`microsphere-mybatis-spring-boot/src/main/java/io/microsphere/mybatis/spring/boot/autoconfigure/condition/ConditionalOnMyBatisAvailable.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-spring-boot/src/main/java/io/microsphere/mybatis/spring/boot/autoconfigure/condition/ConditionalOnMyBatisAvailable.java)

## Overview

`org.springframework.context.annotation.Conditional` that only matches when MyBatis is available.



Specifically, it checks if:

    - The property `microsphere.mybatis.enabled` is set to `true` (or not explicitly disabled).
    - The class `org.apache.ibatis.session.SqlSessionFactory` is present on the classpath.


### Example Usage
<pre>{@code

### Declaration

```java
public @interface ConditionalOnMyBatisAvailable
```

## Version Information

- **Introduced in:** `0.2.10-SNAPSHOT` (current)
- **Current Project Version:** `0.2.10-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@Configuration
@ConditionalOnMyBatisAvailable
public class MyBatisAutoConfiguration {

    @Bean
    public MyService myService(SqlSessionFactory sqlSessionFactory) {
        return new MyService(sqlSessionFactory);
    }
}
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-mybatis-spring-boot</artifactId>
    <version>${microsphere-mybatis.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-mybatis-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started) guide.

### Import

```java
import io.microsphere.mybatis.spring.boot.autoconfigure.condition.ConditionalOnMyBatisAvailable;
```

## See Also

- `ConditionalOnMyBatisEnabled`
- `org.springframework.boot.autoconfigure.condition.ConditionalOnClass`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
