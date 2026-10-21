# SourceCode

《Spring 实战（第 4 版）》—— 书中示例代码仓库。

本仓库收录了《Spring 实战（第 4 版）》（*Spring in Action, Fourth Edition*，Craig Walls 著）各章节的配套示例工程，覆盖从 Spring 核心容器、Spring MVC，到数据访问、缓存、安全、消息、REST、WebSocket、邮件以及 Spring Boot 的完整技术栈。

- 总计 **34** 个可独立构建的示例工程
- 约 **360** 个 Java 源文件，外加 Groovy / XML / HTML / SQL 等资源
- 构建方式以 **Gradle** 为主（Gradle 1.8 ~ 2.1），少量工程使用 **Maven**

---

## 目录结构

```
.
├── README.md                      # 本文档
└── spring-in-action-4th/          # 各章节示例
    ├── gradle.properties          # 全局依赖版本（Spring 4.0.7.RELEASE 等）
    ├── Chapter_01 ~ Chapter_21/   # 按书章节编号组织的示例
    └── ...
```

每个 `Chapter_XX` 目录下是其下各小节独立的 Gradle / Maven 工程，彼此之间没有依赖，可单独进入构建运行。

---

## 章节索引

| 章节 | 主题 | 子工程 | 关键技术点 |
| --- | --- | --- | --- |
| 01 | Spring 基础 | `knight` | 依赖注入、Bean 装配、XML 配置、SpEL、Bean 作用域与生命周期 |
| 02 | Bean 装配进阶 | `stereo-autoconfig`、`stereo-javaconfig`、`stereo-mixedconfig`、`stereo-xmlconfig` | 组件扫描与自动装配、JavaConfig、XML 与 Java 混合配置、集合/属性注入 |
| 03 | 进阶装配 | `conditional`、`externals`、`profiles`、`scopedbeans` | Profile 配置文件切换、条件装配、作用域 Bean、外部化配置与属性占位符 |
| 05 | Spring MVC 基础 | `Spittr` | DispatcherServlet、控制器、视图模型、表单绑定、数据校验、文件上传 |
| 06 | 视图层技术 | `jsp`、`thymeleaf`、`tiles` | JSP/JSTL、Thymeleaf 模板、Tiles 组合视图、视图解析器配置 |
| 07 | 超越 Spring MVC | `Spittr` | Servlet 过滤器、异常处理、文件上传、多部分解析 |
| 08 | Spring Boot 起步 | `SpringPizza` | 自动配置、Starter 依赖、注解配置、内嵌服务器、Spring Web Flow |
| 09 | Thymeleaf 模板引擎 | `thymeleaf` | Thymeleaf 表达式、布局与模板复用、Spring Security 集成 |
| 10 | JDBC 数据访问 | `jdbc` | JdbcTemplate、NamedParameterJdbcTemplate、DataSource 配置 |
| 11 | JPA / Hibernate | `hibernate4`、`jpa-hibernate`、`jpa-springdata` | 实体映射、Repository、Spring Data JPA、DAO 抽象 |
| 12 | 数据访问进阶 | `mongo`、`neo4j`、`redis` | MongoDB / Neo4j / Redis 集成，文档与图/键值数据访问 |
| 13 | 缓存 | `caching` | EhCache、JCache 抽象、缓存注解、缓存管理器配置 |
| 14 | 方法级安全 | `methodsecurity` | `@Secured`、`@RolesAllowed`、基于 SpEL 的表达式安全 |
| 16 | REST | `spitter-api-content-negotiation`、`spitter-api-message-converters` | 内容协商、消息转换器、RESTful 控制器、异常处理 |
| 17 | 消息 | `jms`、`amqp` | JMS/ActiveMQ、AMQP/RabbitMQ、消息监听器、消息转换器 |
| 18 | WebSocket | `WebSocket`、`STOMP`、`STOMPUser` | 底层 WebSocket、STOMP 消息协议、消息推送、WebSocket 认证 |
| 19 | 邮件 | `mail` | JavaMailSender、邮件模板、GreenMail 测试 |
| 21 | Spring Boot 进阶 | `contacts`、`contacts_cli`、`rest_hi` | Spring Boot 应用、命令行接口、Groovy CLI、Actuator 风格端点 |

---

## 环境要求

| 组件 | 版本 / 说明 |
| --- | --- |
| JDK | 1.7 ~ 1.8（Spring 4.x 时代产物；部分工程使用旧版 `compile`/`providedCompile` 配置，需 Gradle ≤ 2.x 或使用 Maven 编译） |
| Gradle | 1.8 / 1.10 / 1.11 / 2.0 / 2.1（各工程自带 `gradlew` 与 wrapper） |
| Maven | 3.x（用于 `Chapter_17/amqp`、`Chapter_21/contacts`） |
| Spring Framework | 4.0.7.RELEASE（部分章节单独指定 4.0.4 / 4.0.6） |

统一依赖版本集中在 `spring-in-action-4th/gradle.properties`（Spring、Jackson、Hibernate、Thymeleaf、Spring Security、ActiveMQ、EhCache 等），便于整体升降级。

---

## 构建与运行

进入任意子工程目录后按其构建方式执行：

```bash
# Gradle 工程
cd spring-in-action-4th/Chapter_05/Spittr
./gradlew build          # 编译 + 运行单元测试
./gradlew test           # 仅运行测试
./gradlew clean build    # 清理后重新构建
./gradlew tasks          # 查看可用任务

# 启动 Web 应用（Chapter_08 引入了 jetty 插件）
cd spring-in-action-4th/Chapter_08/SpringPizza
./gradlew jettyRun
```

其余 Web 章节产出 WAR 包，部署到 Tomcat 或导入 IDE 运行：

```bash
./gradlew war
# 产物位于 build/libs/ 下
```

```bash
# Maven 工程
cd spring-in-action-4th/Chapter_21/contacts
mvn clean package
mvn spring-boot:run
```

IDE 导入建议：

- Gradle 工程：直接以 *Gradle Project* 方式导入（Eclipse 需要 `eclipse-wtp` 插件支持动态 Web 工程）
- `Chapter_05/Spittr`、`Chapter_06/*`、`Chapter_07/Spittr`、`Chapter_09/thymeleaf`、`Chapter_16/*` 会产出 WAR，部署到 Tomcat 即可访问
- `Chapter_21/contacts` 为 Spring Boot 应用，可直接 `main` 方法运行

---

## 外部服务依赖

部分章节需要本地启动中间件服务，对应关系如下：

| 章节 | 依赖服务 | 默认连接 |
| --- | --- | --- |
| 12 | MongoDB | `localhost:27017` |
| 12 | Neo4j | 嵌入式数据库（`/tmp/graphdb`），无需外部服务 |
| 12 | Redis | `localhost:6379` |
| 17 | ActiveMQ | JMS Broker `localhost:61616` |
| 17 | RabbitMQ | AMQP `localhost:5672` |
| 19 | SMTP | GreenMail 内嵌 SMTP（端口见 `mail.properties`），无需外部服务 |
| 05 / 06 / 07 / 09 / 13 / 16 | H2 内存数据库 | 进程内启动，无需安装 |

---

## 示例应用说明

仓库中大部分示例围绕书中的 **Spittr**（微博客应用）展开，并逐步演进：

1. `Chapter_05` 搭建基础 Web 应用（领域模型、DAO、控制器、表单）
2. `Chapter_06` / `Chapter_09` 替换视图层为 JSP、Thymeleaf、Tiles
3. `Chapter_07` 引入文件上传与全局异常处理
4. `Chapter_10` ~ `Chapter_13` 将数据层从 JDBC 换成 JPA / Hibernate / Spring Data，并引入缓存
5. `Chapter_14` / `Chapter_16` 叠加安全与 REST 能力
6. `Chapter_17` ~ `Chapter_19` 增加消息、实时通信与邮件通知

另外几个独立示例：

- `Chapter_01/knight` —— 骑士救美人的经典 DI 入门示例
- `Chapter_08/SpringPizza` —— 披萨订购应用，演示 Spring Boot 自动配置与 Spring Web Flow
- `Chapter_12` 下的 `mongo` / `neo4j` / `redis` —— 以 `Order`、`Item`、`Product` 为模型的文档库、图数据库与键值存储示例
- `Chapter_21/contacts` —— 联系人管理应用，附带 CLI 与 Groovy 实现

---

## 说明

- 书中同一主题往往给出多种实现方式，仓库只保留了其中部分变体，建议结合书中正文对照阅读。
- 各章 `README`（如 `Chapter_02/README.md`、`Chapter_03/README.md`）提供了更细的章节内说明。
- 示例代码基于较老的 Spring 4.x / Gradle 1.x–2.x API，在新版 JDK / Gradle 下可能需要调整构建脚本。
- 部分工程依赖 `http://` 协议的旧 Maven 仓库地址，可能已失效，可按需替换为 `https://`。

## 许可

本仓库内容来自《Spring 实战（第 4 版）》原书示例代码，版权归原作者及出版方所有，仅供学习参考使用。
