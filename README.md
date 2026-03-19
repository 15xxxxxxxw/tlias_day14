# tlias_day14
# 一、单体 `pom` 是什么状态

你原来的项目本质上是：

- 一个 Spring Boot 应用
- 所有代码都混在一起
- 所有依赖都写在一个 `pom.xml` 里

这种方式在项目小的时候很好用，问题少，跑得也快。
但项目一大，就会开始出现：

- 实体类和 Web 层混在一起
- 工具类和业务类混在一起
- 模块边界不清楚
- 依赖越来越重
- 改一点东西，整个项目都重新编译

所以才会想拆成多模块。

------

# 二、多模块的核心目标是什么

## 1. 按职责拆分

比如：

- `pojo`：实体类、DTO、VO、公共模型
- `utils`：公共工具类
- `web-management`：controller、service、mapper、启动类

## 2. 降低耦合

比如 `web-management` 依赖 `pojo`，但 `pojo` 不应该反过来依赖 `web-management`。

## 3. 复用

比如以后你还有：

- `tlias-admin-web`
- `tlias-app-api`

都可以共用 `pojo` 和 `utils`。

## 4. 更清晰的构建关系

一个模块失败，不会把所有代码逻辑都搅在一起不好排查。

------

# 三、Maven 多模块里最核心的 4 个概念

## 1）聚合（Aggregation）

就是顶层工程通过 `<modules>` 把多个子模块组织在一起。

例如：

```xml
<packaging>pom</packaging>

<modules>
    <module>tlias-pojo</module>
    <module>tlias-utils</module>
    <module>tlias-web-management</module>
</modules>
```

作用是：

- 一次命令构建所有模块
- 控制构建顺序
- 统一项目结构

这个顶层工程就叫：**聚合工程**。

------

## 2）继承（Inheritance）

子模块通过 `<parent>` 继承父工程的配置。

例如：

```xml
<parent>
    <groupId>com.example</groupId>
    <artifactId>Management</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <relativePath>../pom.xml</relativePath>
</parent>
```

作用是继承：

- `groupId`
- `version`
- `properties`
- `dependencyManagement`
- `pluginManagement`

这就是：**父工程**。

------

## 3）依赖管理（dependencyManagement）

这个特别重要。

它的作用不是“自动引入依赖”，而是：

**统一管理依赖版本。**

比如父工程里写：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.34</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

子模块里就可以写：

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

不用再写版本。

### 注意

`dependencyManagement` 只是“管版本”，**不会自动下载依赖**。

------

## 4）模块依赖

比如：

- `tlias-web-management` 依赖 `tlias-pojo`
- `tlias-web-management` 依赖 `tlias-utils`

就写：

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>tlias-pojo</artifactId>
</dependency>

<dependency>
    <groupId>com.example</groupId>
    <artifactId>tlias-utils</artifactId>
</dependency>
```

这才是真正的模块之间“整合”。

------

# 四、一般工程开发里，多模块是怎么拆的

------

## 常见拆法 1：按分层拆

### 例子

- `xxx-common`：公共类
- `xxx-model` / `xxx-pojo`：实体对象
- `xxx-service`：业务逻辑
- `xxx-dao`：持久层
- `xxx-web`：Controller / 启动模块

这种适合传统分层项目。

------

## 常见拆法 2：按业务域拆

### 例子

- `user-service`
- `order-service`
- `product-service`

每个模块自己带一套 controller/service/dao/model

这种更适合中大型项目、微服务前期架构。

------

## 常见拆法 3：混合拆法

你现在这种就更像：

- `pojo`
- `utils`
- `web-management`

这是很常见的“公共模块 + 启动模块”模式。

------

# 五、从“一个大 pom”改造成“多模块”，正确步骤应该是什么

## 第一步：先划分模块职责

先不要急着改 Maven。

先想清楚：

- 哪些类属于公共实体
- 哪些类属于公共工具
- 哪些类属于业务启动模块
- 哪些类不应该被抽出去

例如：

### 适合放 `pojo`

- `Emp`
- `Dept`
- `Clazz`
- `PageResult`
- `Result`

### 不太适合放 `pojo`

- `EmpQueryParam`
- `ClazzQueryParam`

因为它们带 Spring Web 注解，更偏接口层。

### 适合放 `utils`

- JWT 工具
- 文件工具
- 通用字符串工具

### 需要谨慎放 `utils`

- `@Component`
- `@ConfigurationProperties`
- `@Autowired`

这种已经不是纯工具了，是 Spring Bean。

------

## 第二步：建立顶层父工程

也就是你现在的 `Management/pom.xml`。

它应该负责：

- `packaging=pom`
- `<modules>`
- `<properties>`
- `<dependencyManagement>`

------

## 第三步：创建子模块

比如：

- `tlias-pojo`
- `tlias-utils`
- `tlias-web-management`

每个子模块都：

- 有自己的 `pom.xml`
- 继承父工程
- 只声明自己真正需要的依赖

------

## 第四步：先迁“最干净的代码”

比如先迁：

- 实体类到 `pojo`
- 真正纯工具类到 `utils`

不要一开始就把带大量 Spring 注解的类全拆出去，不然依赖爆炸。

------

## 第五步：补模块依赖

例如：

- `web-management` 依赖 `pojo`
- `web-management` 依赖 `utils`

如果 `utils` 里用到了 `pojo` 的类，那 `utils` 也要依赖 `pojo`。

------

## 第六步：编译一次，补一次依赖

典型现象就是：

- `pojo` 缺 Spring 依赖
- `utils` 缺 Lombok 依赖
- `utils` 缺 Spring Boot 依赖

这是正常过程。

------

## 第七步：最后再回头优化边界

等项目能跑了，再看：

- 哪些类其实不该放 `pojo`
- 哪些类不该放 `utils`
- 哪些依赖太重，应该挪回 `web-management`

这一步才是“优化架构”。

------

# 七、你这次拆模块里，最典型的几个问题

## 1. 模块边界没有完全切干净

比如：

- `pojo` 里出现了 `@DateTimeFormat`
- `utils` 里出现了 `@Component`、`@Autowired`

这说明你的模块不是“纯粹的 pojo / utils”，而是混入了 Web 或 Spring 组件职责。

------

## 2. 依赖关系方向容易写反

正确方向一般是：

```text
web-management --> pojo
web-management --> utils
utils --> pojo   （可选）
pojo --> web-management   （不应该）
pojo --> utils            （通常不建议）
```

------

# 八、你现在这个项目，推荐的模块依赖关系

更清楚一点写就是：

```text
Management
 ├── tlias-pojo
 ├── tlias-utils
 └── tlias-web-management
```

依赖方向：

```text
tlias-web-management  -->  tlias-pojo
tlias-web-management  -->  tlias-utils
tlias-utils           -->  tlias-pojo   （如果工具类用到实体）
```

不要反过来。

------

# 九、父工程里一般放什么，不放什么

## 放什么

### 1. modules

```xml
<modules>...</modules>
```

### 2. properties

```xml
<java.version>17</java.version>
<lombok.version>1.18.34</lombok.version>
```

### 3. dependencyManagement

统一依赖版本

### 4. pluginManagement

统一插件版本时可以放

------

## 不建议放什么

### 1. 大量业务依赖到 `<dependencies>`

父工程是 `pom` 时，不建议塞一堆实际业务依赖。

### 2. 业务代码

父工程别放 `src/main/java`

### 3. 启动类

启动类应该在 `tlias-web-management`

# 十、总结

你现在这个阶段，Maven 多模块最该掌握的是：

- `packaging=pom` 的作用
- `modules` 是聚合
- `parent` 是继承
- `dependencyManagement` 是管版本，不是自动引依赖
- 子模块只写自己需要的依赖
- 模块依赖方向不能乱
- 公共模块尽量少依赖 Web / Spring
- 启动类必须在真正可运行模块里

