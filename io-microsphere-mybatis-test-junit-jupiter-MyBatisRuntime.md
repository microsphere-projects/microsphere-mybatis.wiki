# MyBatisRuntime

**Type:** `Annotation` | **Module:** `microsphere-mybatis-test` | **Package:** `io.microsphere.mybatis.test.junit.jupiter` | **Since:** `1.0.0`

> **Source:** [`microsphere-mybatis-test/src/main/java/io/microsphere/mybatis/test/junit/jupiter/MyBatisRuntime.java`](https://github.com/microsphere-projects/microsphere-mybatis/blob/main/microsphere-mybatis-test/src/main/java/io/microsphere/mybatis/test/junit/jupiter/MyBatisRuntime.java)

## Overview

`MyBatisRuntime` annotation is used in conjunction with the `MyBatisTest` annotation to inject one of
MyBatis's runtime component into test class fields or method parameters, the injection supports are as below:


    
        Component
        Static Field
        Instance Field
        Method Parameter
    
    
        `Configuration`
        Y
        Y
        Y
    
    
        `Environment`
        Y
        Y
        Y
    
    
        `SqlSessionFactory`
        Y
        Y
        Y
    
    
        `DataSource`
        Y
        Y
        Y
    
    
        `Properties`
        Y
        Y
        Y
    
    
        `SqlSession`
        N
        Y
        Y
    
    
        `Transaction`
        N
        Y
        Y
    
    
        `Executor`
        N
        Y
        Y
    
    
        Mapper
        N
        Y
        Y
    
    
        `Connection`
        N
        Y
        Y

### Declaration

```java
public @interface MyBatisRuntime
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.10-SNAPSHOT`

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
import io.microsphere.mybatis.test.junit.jupiter.MyBatisRuntime;
```

## See Also

- `Environment`
- `Configuration`
- `SqlSessionFactory`

---

*This documentation was auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis).*
