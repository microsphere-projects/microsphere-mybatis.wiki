# Microsphere MyBatis - API Documentation

Welcome to the **Microsphere MyBatis** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.15-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis)

## Modules

### microsphere-mybatis-core

**`io.microsphere.mybatis.constants`**

- 🔌 [PropertyConstants](io-microsphere-mybatis-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.mybatis.executor`**

- 🔌 [ExecutorFilter](io-microsphere-mybatis-executor-ExecutorFilter) - Interface - Since 1.0.0
- 📦 [ExecutorFilterChain](io-microsphere-mybatis-executor-ExecutorFilterChain) - Class - Since 1.0.0
- 🔌 [ExecutorInterceptor](io-microsphere-mybatis-executor-ExecutorInterceptor) - Interface - Since 1.0.0
- 📦 [Executors](io-microsphere-mybatis-executor-Executors) - Class - Since 1.0.0
- 📦 [InterceptingExecutor](io-microsphere-mybatis-executor-InterceptingExecutor) - Class - Since 1.0.0
- 📦 [InterceptorsExecutorFilterAdapter](io-microsphere-mybatis-executor-InterceptorsExecutorFilterAdapter) - Class - Since 1.0.0
- 📦 [LoggingExecutorFilter](io-microsphere-mybatis-executor-LoggingExecutorFilter) - Class - Since 1.0.0
- 📦 [LoggingExecutorInterceptor](io-microsphere-mybatis-executor-LoggingExecutorInterceptor) - Class - Since 1.0.0

**`io.microsphere.mybatis.plugin`**

- 📦 [InterceptingExecutorInterceptor](io-microsphere-mybatis-plugin-InterceptingExecutorInterceptor) - Class - Since 1.0.0
- 📦 [InterceptorContext](io-microsphere-mybatis-plugin-InterceptorContext) - Class - Since 1.0.0
- 📦 [Plugins](io-microsphere-mybatis-plugin-Plugins) - Class - Since 1.0.0

### microsphere-mybatis-spring

**`io.microsphere.mybatis.spring.annotation`**

- 🏷️ [EnableMyBatis](io-microsphere-mybatis-spring-annotation-EnableMyBatis) - Annotation - Since 1.0.0
- 🏷️ [EnableMyBatisExtension](io-microsphere-mybatis-spring-annotation-EnableMyBatisExtension) - Annotation - Since 1.0.0
- 📦 [MyBatisBeanDefinitionRegistrar](io-microsphere-mybatis-spring-annotation-MyBatisBeanDefinitionRegistrar) - Class - Since 1.0.0
- 🏷️ [MyBatisConfiguration](io-microsphere-mybatis-spring-annotation-MyBatisConfiguration) - Annotation - Since 1.0.0
- 📦 [MyBatisConfigurationBeanDefintionRegistrar](io-microsphere-mybatis-spring-annotation-MyBatisConfigurationBeanDefintionRegistrar) - Class - Since 1.0.0
- 📦 [MyBatisExtensionBeanDefinitionRegistrar](io-microsphere-mybatis-spring-annotation-MyBatisExtensionBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [MyBatisImportBeanDefinitionRegistrar](io-microsphere-mybatis-spring-annotation-MyBatisImportBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [SqlSessionFactoryBeanPostProcessor](io-microsphere-mybatis-spring-annotation-SqlSessionFactoryBeanPostProcessor) - Class - Since 1.0.0

### microsphere-mybatis-spring-boot

**`io.microsphere.mybatis.spring.boot.autoconfigure`**

- 📦 [MyBatisAutoConfiguration](io-microsphere-mybatis-spring-boot-autoconfigure-MyBatisAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.mybatis.spring.boot.autoconfigure.condition`**

- 🏷️ [ConditionalOnMyBatisAvailable](io-microsphere-mybatis-spring-boot-autoconfigure-condition-ConditionalOnMyBatisAvailable) - Annotation
- 🏷️ [ConditionalOnMyBatisEnabled](io-microsphere-mybatis-spring-boot-autoconfigure-condition-ConditionalOnMyBatisEnabled) - Annotation - Since 1.0.0

### microsphere-mybatis-spring-cloud

**`io.microsphere.mybatis.spring.cloud.autoconfigure`**

- 📦 [MyBatisCloudAutoConfiguration](io-microsphere-mybatis-spring-cloud-autoconfigure-MyBatisCloudAutoConfiguration) - Class - Since 1.0.0

### microsphere-mybatis-spring-test

**`io.microsphere.mybatis.spring.test.config`**

- 📦 [MyBatisDataBaseTestConfiguration](io-microsphere-mybatis-spring-test-config-MyBatisDataBaseTestConfiguration) - Class - Since 1.0.0
- 📦 [MyBatisDataSourceTestConfiguration](io-microsphere-mybatis-spring-test-config-MyBatisDataSourceTestConfiguration) - Class - Since 1.0.0
- 📦 [MyBatisTestConfiguration](io-microsphere-mybatis-spring-test-config-MyBatisTestConfiguration) - Class - Since 1.0.0

### microsphere-mybatis-test

**`io.microsphere.mybatis.test`**

- 📦 [AbstractExecutorTest](io-microsphere-mybatis-test-AbstractExecutorTest) - Class - Since 1.0.0
- 📦 [AbstractMapperTest](io-microsphere-mybatis-test-AbstractMapperTest) - Class - Since 1.0.0
- 📦 [AbstractMyBatisTest](io-microsphere-mybatis-test-AbstractMyBatisTest) - Class - Since 1.0.0
- 📦 [AbstractSqlSessionTest](io-microsphere-mybatis-test-AbstractSqlSessionTest) - Class - Since 1.0.0
- 📦 [MyBatisTestUtils](io-microsphere-mybatis-test-MyBatisTestUtils) - Class - Since 1.0.0

**`io.microsphere.mybatis.test.entity`**

- 📦 [Child](io-microsphere-mybatis-test-entity-Child) - Class
- 📦 [Father](io-microsphere-mybatis-test-entity-Father) - Class
- 📦 [User](io-microsphere-mybatis-test-entity-User) - Class - Since 1.0.0

**`io.microsphere.mybatis.test.junit.jupiter`**

- 🏷️ [MyBatisRuntime](io-microsphere-mybatis-test-junit-jupiter-MyBatisRuntime) - Annotation - Since 1.0.0
- 🏷️ [MyBatisTest](io-microsphere-mybatis-test-junit-jupiter-MyBatisTest) - Annotation - Since 1.0.0
- 📦 [MyBatisTestExtension](io-microsphere-mybatis-test-junit-jupiter-MyBatisTestExtension) - Class - Since 1.0.0

**`io.microsphere.mybatis.test.junit.jupiter.resolver`**

- 📦 [AbstractComponentResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-AbstractComponentResolver) - Class - Since 1.0.0
- 🔌 [ComponentResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-ComponentResolver) - Interface - Since 1.0.0
- 📦 [ConfigurationResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-ConfigurationResolver) - Class - Since 1.0.0
- 📦 [ConnectionResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-ConnectionResolver) - Class - Since 1.0.0
- 📦 [DataSourceResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-DataSourceResolver) - Class - Since 1.0.0
- 📦 [EnvironmentResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-EnvironmentResolver) - Class - Since 1.0.0
- 📦 [ExecutorResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-ExecutorResolver) - Class - Since 1.0.0
- 📦 [MapperComponentResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-MapperComponentResolver) - Class - Since 1.0.0
- 📦 [PropertiesResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-PropertiesResolver) - Class - Since 1.0.0
- 📦 [SqlSessionFactoryResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-SqlSessionFactoryResolver) - Class - Since 1.0.0
- 📦 [SqlSessionResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-SqlSessionResolver) - Class - Since 1.0.0
- 📦 [TransactionResolver](io-microsphere-mybatis-test-junit-jupiter-resolver-TransactionResolver) - Class - Since 1.0.0

**`io.microsphere.mybatis.test.mapper`**

- 🔌 [ChildMapper](io-microsphere-mybatis-test-mapper-ChildMapper) - Interface
- 🔌 [FatherMapper](io-microsphere-mybatis-test-mapper-FatherMapper) - Interface
- 🔌 [UserMapper](io-microsphere-mybatis-test-mapper-UserMapper) - Interface - Since 1.0.0

### microsphere-mybatis-utils

**`io.microsphere.mybatis.util`**

- 📦 [MyBatisUtils](io-microsphere-mybatis-util-MyBatisUtils) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-mybatis#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-mybatis#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-mybatis#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-mybatis](https://github.com/microsphere-projects/microsphere-mybatis). To update, trigger the `wiki-publish` workflow.*
