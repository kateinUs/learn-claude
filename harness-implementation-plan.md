# MaaS 工程 Harness 化实施计划

> 状态：待实施
>
> 更新日期：2026-07-24
>
> 适用仓库：`computing-resource-workspace`

## 1. 文档目标

本文面向主要具备 Java 开发经验、对冒烟测试和 CI/CD 不熟悉的团队，提供一套可以分阶段执行的 Harness 化方案。

这里的 Harness 可以理解为一个“自动化开发实验箱”：

- 自动准备 MySQL、Redis 等真实基础软件。
- 使用 Mock 服务模拟外部推理服务、HiDevLab 等外部系统。
- 自动启动 MaaS 应用。
- 自动写入固定测试数据。
- 自动执行单元测试、集成测试和冒烟测试。
- 自动保存日志、请求、响应和测试报告。
- 自动删除测试容器及临时数据。

最终目标是：

> 开发者、AI 和流水线执行同一个命令，就可以创建隔离环境、验证 MaaS 核心链路、输出明确结果并清理临时资源。只有这个命令成功，代码才允许合并。

目标命令：

```powershell
pwsh ./harness.ps1 check
```

## 2. 总体路线

整个建设过程按以下顺序推进：

```text
本地可重复启动
→ 自动判断功能正确与否
→ 代码提交后自动检查
→ 自动部署测试环境
→ 受控发布生产环境
```

不要一开始就实现生产环境自动发布。推荐拆成四个独立合并请求：

| 阶段 | 目标 | 预计时间 |
|---|---|---:|
| 合并请求 1 | 建立可重复启动的本地环境 | 3～5 天 |
| 合并请求 2 | 建立完整测试闭环 | 4～7 天 |
| 合并请求 3 | 接入代码提交自动检查 | 1～3 天 |
| 合并请求 4 | 构建镜像并部署测试环境 | 3～5 天 |

生产发布至少应在测试环境稳定运行两周后再实施。

## 3. 必要概念

| 名词 | 简单解释 |
|---|---|
| Harness | 项目的自动化开发实验箱 |
| Mock 服务 | 假的外部服务，可以按要求返回成功、失败、超时或流式数据 |
| 单元测试 | 只测试一个 Java 类，其他依赖通常用假对象替代 |
| 集成测试 | 启动 Spring，并连接测试专用 MySQL、Redis 和 Mock 服务 |
| 冒烟测试 | 服务启动后，快速调用最重要的接口，判断系统是否基本可用 |
| CI | 代码提交后，由服务器自动编译并运行测试 |
| CD | 测试通过后，将已经验证过的程序部署到指定环境 |
| 门禁 | 某一步失败后立即停止后续步骤，例如测试失败时禁止合并代码 |
| 测试数据 | 每次测试都可以重新生成的一组固定数据 |

## 4. Harness 中哪些依赖使用真实软件

Harness 并不是把所有依赖都做成假的。

| 组件 | Harness 中的处理方式 | 原因 |
|---|---|---|
| MaaS 应用 | 本机 Java/IDE 或临时容器启动 | 这是被验证对象 |
| MySQL | 启动真实 MySQL 容器 | 需要验证 Liquibase、SQL、字段类型和事务 |
| Redis | 启动真实 Redis 容器 | 需要验证锁、TTL、缓存和限流 |
| 外部推理服务 | 使用 WireMock 等 Mock 服务 | 避免费用和外部波动，并可模拟异常 |
| HiDevLab | 第二阶段使用 Mock 服务 | 避免操作真实计算资源 |
| 用户中心、权限接口 | 使用 Mock 或固定测试身份 | 避免依赖企业环境 |
| SSH 主机 | 后续使用专用 SSH 容器 | 验证任务和安装流程 |
| Apollo | Harness 中关闭 | 本地配置由 `application-harness.yaml` 提供 |
| Maven 私有仓库 | 保留网络访问 | 构建时仍需要下载公司依赖 |

一次完整验证的生命周期如下：

```text
创建临时 MySQL、Redis 和 Mock 服务
→ 启动 MaaS
→ Liquibase 创建数据库表
→ 写入固定测试数据
→ 执行测试
→ 保存日志和报告
→ 删除容器、网络和测试数据
```

开发者日常调试可以暂时保留容器；AI 和 CI 每次必须从空环境开始，结束后自动删除。

## 5. 当前仓库基线

当前已验证：

```text
mvn -s settings.xml test

Tests run: 559
Failures: 0
Errors: 0
Skipped: 0
BUILD SUCCESS
```

当前测试大致情况：

- 46 个测试源文件。
- 559 个测试用例。
- 行覆盖率约 35.92%。
- 分支覆盖率约 24.02%。
- 测试主要是 JUnit 5 和 Mockito 单元测试。
- 没有完整启动 Spring 的 `@SpringBootTest`。
- 没有真实 MySQL、Redis 集成测试。
- 没有外部推理服务的 Mock 契约测试。
- 没有 MaaS HTTP 全链路冒烟测试。

当前已知的工程阻塞点：

1. `application.yaml` 默认激活 `local`，但仓库没有可复用的 `application-local.yaml`。
2. 应用启动会加载公司外部配置初始化器。
3. MySQL 和 Redis 的大量配置项没有默认值。
4. 数据库密码会通过公司 SDK 解密，干净环境缺少对应 key 文件。
5. `HealthController.health()` 没有 HTTP 路径映射。
6. `ModelHealthScheduler` 没有真正使用配置中的启停开关。
7. 默认日志目录可能指向本机无写权限的位置。
8. 当前生产 `Dockerfile` 依赖仓库中不存在的证书、RASP 包和 key 文件。
9. Maven 依赖包含公司私有包，干净环境需要私有 Maven 仓库配置。
10. H2 无法可靠替代 MySQL 验证当前 Liquibase 和 Mapper。

## 6. 环境假设

第一阶段按以下条件设计：

- 开发机主要使用 Windows。
- 开发机可以安装 Docker Desktop。
- Java 固定为 JDK 21。
- 使用 Maven Wrapper 固定 Maven 版本。
- CI 执行机建议使用 Linux。
- Linux CI 执行机安装 PowerShell 7，以便和 Windows 执行同一个脚本。
- CI 平台暂未限定，可以是 Jenkins、GitLab CI、CodeArts 或其他平台。
- Maven 私有仓库和 Docker 镜像仓库由公司提供。

CI 平台只影响最后一个流水线配置文件，不影响 Harness 本身。

## 7. 最终命令约定

仓库根目录新增 `harness.ps1`：

```powershell
.\harness.ps1 doctor
.\harness.ps1 infra-up
.\harness.ps1 up
.\harness.ps1 status
.\harness.ps1 reset
.\harness.ps1 unit
.\harness.ps1 integration
.\harness.ps1 smoke
.\harness.ps1 check
.\harness.ps1 logs
.\harness.ps1 down
```

| 命令 | 作用 |
|---|---|
| `doctor` | 检查 JDK、Docker、Docker Compose、Maven Wrapper |
| `infra-up` | 只启动 MySQL、Redis 和 Mock，供 IDEA 调试 |
| `up` | 构建并启动完整 Harness 环境 |
| `status` | 查看全部服务状态 |
| `reset` | 清除数据并恢复固定初始状态 |
| `unit` | 执行快速单元测试 |
| `integration` | 执行完整 Spring、MySQL、Redis 集成测试 |
| `smoke` | 对已启动应用执行核心 HTTP 验证 |
| `check` | 执行提交代码前的所有检查 |
| `logs` | 查看或导出应用和依赖日志 |
| `down` | 停止并删除 Harness 临时资源 |

开发者日常调试：

```powershell
.\harness.ps1 infra-up
# 然后从 IDEA 启动 WorkspaceApplication
.\harness.ps1 logs
.\harness.ps1 down
```

AI 和 CI：

```powershell
pwsh ./harness.ps1 check
```

## 8. 目标目录结构

```text
.
├── mvnw
├── mvnw.cmd
├── harness.ps1
├── Dockerfile.harness
├── src/
│   ├── main/
│   │   └── resources/
│   │       └── application-harness.yaml
│   └── test/
│       ├── java/
│       │   └── com/workspace/integration/
│       └── resources/
│           └── application-test.yaml
├── harness/
│   ├── compose.yaml
│   ├── env/
│   │   └── harness.env.example
│   ├── fixtures/
│   │   └── baseline.sql
│   ├── wiremock/
│   │   ├── mappings/
│   │   └── __files/
│   └── artifacts/
└── docs/
    ├── development.md
    ├── testing.md
    ├── release-runbook.md
    └── harness-implementation-plan.md
```

运行过程中写入 `harness/artifacts/` 的文件需要加入 `.gitignore`。

## 9. 合并请求 1：建立可重复启动环境

### Step 1：固定 Maven

生成并提交：

```text
mvnw
mvnw.cmd
.mvn/wrapper/maven-wrapper.properties
```

以后 Windows 统一使用：

```powershell
.\mvnw.cmd -s settings.xml test
```

私有 Maven 配置规则：

- 仓库提交不含密码的 `settings-example.xml`。
- 开发者使用自己的 `settings.xml`。
- CI 通过受保护文件变量提供 `settings.xml`。
- 任何密码、token 都不能提交 Git。

验收标准：

- 新电脑不需要单独安装 Maven。
- 所有人使用同一个 Maven 版本。
- 现有 559 个测试全部通过。

### Step 2：实现环境检查

`harness.ps1 doctor` 至少检查：

```text
java -version
docker version
docker compose version
.\mvnw.cmd -version
```

额外检查：

- Java 主版本必须是 21。
- Docker daemon 必须可用。
- Maven 私有仓库配置文件必须存在。
- 本地端口 `8065`、`13306`、`16379`、`18080` 没有被占用。

任意检查失败时，输出明确的修复提示并返回非零状态码。

### Step 3：启动 MySQL、Redis 和 Mock

新增 `harness/compose.yaml`，第一版只包含：

- MySQL 8.4。
- Redis 7.4。
- WireMock 3.x。

示例：

```yaml
name: workspace-harness

services:
  mysql:
    image: mysql:8.4
    container_name: workspace-harness-mysql
    environment:
      MYSQL_DATABASE: workspace
      MYSQL_USER: workspace
      MYSQL_PASSWORD: workspace
      MYSQL_ROOT_PASSWORD: harness-root
    ports:
      - "13306:3306"
    healthcheck:
      test:
        - CMD-SHELL
        - mysqladmin ping -h 127.0.0.1 -uworkspace -pworkspace
      interval: 5s
      timeout: 3s
      retries: 30

  redis:
    image: redis:7.4-alpine
    container_name: workspace-harness-redis
    ports:
      - "16379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 30

  wiremock:
    image: wiremock/wiremock:3.13.1
    container_name: workspace-harness-wiremock
    ports:
      - "18080:8080"
    volumes:
      - ./wiremock:/home/wiremock:ro
```

具体版本可以根据公司镜像仓库调整，但要固定版本，不使用 `latest`。

验收命令：

```powershell
docker compose -f harness/compose.yaml up -d --wait
docker compose -f harness/compose.yaml ps
Invoke-RestMethod http://localhost:18080/__admin/mappings
```

验收标准：

- MySQL、Redis 显示 `healthy`。
- WireMock 管理接口可以访问。
- 没有连接任何企业或生产运行时服务。

### Step 4：新增 Harness 配置

新增：

```text
src/main/resources/application-harness.yaml
```

核心配置示例：

```yaml
server:
  port: 8065
  ssl:
    enabled: false

spring:
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:13306/workspace?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai}
    username: ${DB_USER:workspace}
    password: ${DB_PASSWORD:workspace}
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      minimum-idle: 1
      maximum-pool-size: 5
      idle-timeout: 30000
      auto-commit: true
      pool-name: harness-pool
      max-lifetime: 600000
      connection-timeout: 10000
      connection-test-query: SELECT 1

  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:16379}
      password: ""
      ssl:
        enabled: false
      lettuce:
        pool:
          max-active: 8
          max-idle: 4
          min-idle: 1

  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog.xml

workspace:
  auth:
    use-openlibing: false
    jwt-enabled: false
  env:
    is-enabled: false
  scheduling:
    enabled: false

maas:
  health:
    rate-limit:
      enabled: false

lingshu:
  test:
    whitelist: harness-user
```

当前代码创建 Bean 时还需要下列配置。Harness 中全部使用无生产价值的假值：

```text
security.part1
crypto.password
crypto.salt

hidevlab.base.url
hidevlab.apig.app.id
hidevlab.apig.app.key
hidevlab.apig.sign.key
hidevlab.apig.referer
hidevlab.workspace.login.id
hidevlab.permission.uri
hidevlab.permission.referer
hidevlab.permission.whitelist

resource.usage.api.url
resource.usage.app.code
resource.usage.model.code
resource.usage.apig.app.code

workspace.ssh.private.key
workspace.ssh.public.key
```

所有外部 URL 默认指向：

```text
http://localhost:18080
```

### Step 5：允许 Harness 跳过外部配置中心

当前 `WorkspaceApplication` 会无条件添加 `ConfigContextInitializer`。

增加一个默认开启的系统开关：

```java
boolean externalConfigEnabled = Boolean.parseBoolean(
        System.getProperty("workspace.external-config.enabled", "true"));

if (externalConfigEnabled) {
    app.addInitializers(new ConfigContextInitializer());
}
```

Harness 启动时：

```powershell
$env:JAVA_TOOL_OPTIONS = "-Dworkspace.external-config.enabled=false"
$env:SPRING_PROFILES_ACTIVE = "harness"
.\mvnw.cmd spring-boot:run
```

默认值保持 `true`，避免改变现有生产行为。

### Step 6：隔离生产数据库密码解密

当前 `DataSourceConfig` 无条件使用公司 SDK 解密数据库密码。Harness 不能复制生产 key。

建议：

1. 给当前 `DataSourceConfig` 增加 `@Profile("!harness")`。
2. Harness 使用 Spring Boot 标准数据源配置或独立的 `HarnessDataSourceConfig`。
3. `pom.xml` 显式增加 MySQL 驱动。

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

验收标准：

- Harness 只使用 `workspace/workspace` 假密码。
- 不需要生产加密 key。
- 非 Harness 环境继续使用原解密逻辑。

### Step 7：关闭 Harness 中的后台任务

给定时任务增加统一开关：

```java
@ConditionalOnProperty(
    name = "workspace.scheduling.enabled",
    havingValue = "true",
    matchIfMissing = true
)
```

至少覆盖：

- `ModelHealthScheduler`
- `EnvStatusScheduler`
- `ThreadPoolMonitor`

生产默认开启，Harness 配置为关闭。

### Step 8：提供健康检查

保留两个地址：

#### `/health`

只表示 Java 服务还活着。

给现有健康检查方法增加：

```java
@GetMapping("/health")
```

#### `/actuator/health`

检查应用、MySQL 和 Redis 是否准备好。

`pom.xml` 增加：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Harness 配置增加：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      show-details: always
```

验收标准：

```text
GET /health           → HTTP 200
GET /actuator/health  → HTTP 200，status=UP
```

### Step 9：准备固定数据

新增：

```text
harness/fixtures/baseline.sql
```

至少包含：

- 测试用户 `harness-user`。
- 一个项目。
- 一个固定 API Key。
- 一个健康模型实例。
- 模型地址指向 WireMock。
- 健康检查地址指向 WireMock。

建议测试 API Key：

```text
harness-api-key
```

数据库保存与 `MaasAuthInterceptor` 相同算法生成的 SHA-256 值。

`reset` 顺序：

```text
停止旧环境
→ 删除本地 MySQL 数据
→ 启动 MySQL、Redis、WireMock
→ 启动应用并等待 Liquibase 建表
→ 导入 baseline.sql
→ 清空 Redis
```

验收标准：

```text
连续执行三次 reset，初始数据完全一致。
```

### Step 10：准备 Mock 响应

第一批 WireMock 场景：

```text
harness/wiremock/mappings/chat-success.json
harness/wiremock/mappings/chat-stream.json
harness/wiremock/mappings/chat-error-500.json
```

分别模拟：

1. 普通 JSON 成功响应。
2. SSE 流式响应，最后包含 `[DONE]`。
3. 推理服务返回 HTTP 500。

### Step 11：新增开发镜像

当前生产 `Dockerfile` 暂时不修改，新增：

```text
Dockerfile.harness
```

示例：

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/computing-resource-workspace-1.0.jar app.jar

USER 10001

ENTRYPOINT ["java", "-Dworkspace.external-config.enabled=false", "-jar", "/app/app.jar", "--spring.profiles.active=harness"]
```

将应用服务加入 `harness/compose.yaml`，通过环境变量访问其他容器：

```yaml
environment:
  DB_URL: jdbc:mysql://mysql:3306/workspace
  REDIS_HOST: redis
  REDIS_PORT: 6379
  MOCK_BASE_URL: http://wiremock:8080
```

### 合并请求 1 完成标准

在一台干净电脑上连续执行三次：

```powershell
.\harness.ps1 reset
.\harness.ps1 up
.\harness.ps1 smoke
.\harness.ps1 down
```

三次全部成功，并满足：

- 不连接生产或共享环境。
- 每次得到相同初始数据。
- 普通对话成功。
- 流式对话正常收到 `[DONE]`。
- 测试结束后没有残留容器。
- 日志保存在 `harness/artifacts/`。

## 10. 合并请求 2：建立完整测试闭环

### Step 12：测试只分三类

| 类型 | 文件命名 | 执行范围 |
|---|---|---|
| 单元测试 | `*Test.java` | 单个类和局部业务逻辑 |
| 集成测试 | `*IT.java` | Spring、MySQL、Redis、Mock |
| 冒烟测试 | `*SmokeIT.java` | 已启动应用的核心 HTTP 链路 |

开发者日常只需要记住：

```powershell
.\harness.ps1 unit
.\harness.ps1 check
```

### Step 13：引入测试依赖

建议引入：

- Testcontainers：JUnit 自动启动并删除临时 MySQL、Redis。
- WireMock：模拟外部推理服务。
- REST Assured：使用 Java 发送 HTTP 请求并断言。
- Maven Failsafe：执行 `*IT.java` 集成测试。

具体版本应使用公司 Maven 仓库中已验证的固定版本，不使用动态版本。

数据库集成测试必须使用 MySQL，不使用 H2 替代。

### Step 14：配置 Maven 测试执行

- Maven Surefire 执行 `*Test.java`。
- Maven Failsafe 执行 `*IT.java`。
- Failsafe 绑定 `integration-test` 和 `verify`。

命令：

```powershell
# 快速测试
.\mvnw.cmd -s settings.xml test

# 完整测试
.\mvnw.cmd -s settings.xml verify -Pit
```

### Step 15：第一批完整测试

#### 1. `WorkspaceApplicationIT`

验证：

- 临时 MySQL、Redis 能启动。
- Spring 完整启动。
- Liquibase 建表成功。
- `/health` 返回 200。
- `/actuator/health` 返回 `UP`。

#### 2. `ProjectPersistenceIT`

验证：

- 创建项目。
- 添加项目成员。
- 创建 API Key。
- 查询数据。
- 唯一约束生效。
- 事务失败时数据回滚。

#### 3. `OpenAiChatSmokeIT`

执行：

1. 写入项目、API Key 和模型实例。
2. 请求 `/api/maas/v1/chat/completions`。
3. 携带 `Authorization: Bearer harness-api-key`。
4. WireMock 返回固定回答。
5. 验证 MaaS 返回 HTTP 200。
6. 验证回答内容。
7. 验证 WireMock 收到的上游请求。
8. 验证 tracing 或 token 数据写入 MySQL。

#### 4. `OpenAiStreamingSmokeIT`

验证：

- 响应类型是 `text/event-stream`。
- 可以收到多段数据。
- 中文不乱码。
- 跨数据块 JSON 不丢失。
- 最后收到 `[DONE]`。
- 连接正常结束。

第一批完成以上四个场景即可形成最小闭环。

第二批再增加：

- 缺少 API Key 返回 401。
- 错误 API Key 返回 401。
- 禁用 API Key 返回 401。
- Provider 返回 429。
- Provider 返回 500。
- Provider 超时。
- 没有可用模型实例。
- 自动切换备用实例。
- Redis 限流。
- 熔断和恢复。

### Step 16：实现总检查命令

`harness.ps1 check` 固定执行：

```text
检查工具
→ 清理旧报告
→ 编译
→ 单元测试
→ 集成测试
→ 构建 jar
→ 构建 Harness 镜像
→ 启动完整环境
→ 导入固定数据
→ 执行冒烟测试
→ 保存报告和日志
→ 删除临时资源
```

脚本必须使用类似结构：

```powershell
try {
    # 编译、测试、启动和冒烟测试
}
finally {
    # 先保存日志，再执行 docker compose down
}
```

要求：

- 任一步失败时返回非零状态码。
- 即使失败也保存日志和报告。
- 即使失败也删除容器。
- 初期完整执行时间控制在 10 分钟以内。

必须进行三次故障验证：

1. 故意改错测试断言，`check` 必须失败。
2. 故意停止 MySQL，报告必须指出数据库不可用。
3. 故意让 Mock 返回 500，测试必须验证预期错误行为。

### Step 17：逐步开启质量门槛

当前 JaCoCo 只生成报告，没有绑定 `jacoco:check`；SpotBugs 当前也不会阻断构建。

实施顺序：

1. 第一周只生成报告。
2. 集成测试稳定后增加 `jacoco:check`。
3. 覆盖率门槛先保持 20%。
4. 稳定后逐步提升到不低于当前真实水平。
5. SpotBugs 先处理高风险历史问题。
6. 后续再将 SpotBugs 新增问题设置为阻断。

第一天起必须阻断：

- 编译失败。
- 单元测试失败。
- 集成测试失败。
- 冒烟测试失败。

## 11. 合并请求 3：接入 CI

### Step 18：准备 CI 执行机

建议配置：

```text
操作系统：Linux
CPU：4 核
内存：8 GB
磁盘：至少 20 GB 可用
软件：Git、JDK 21、Docker、Docker Compose、PowerShell 7
网络：公司 Maven 仓库、公司 Docker 仓库
```

CI 执行机不能访问：

- 生产数据库。
- 生产 Redis。
- 真实推理服务密钥。
- 生产 SSH 主机。

### Step 19：流水线第一版只做检查

无论使用哪种平台，核心逻辑只有：

```yaml
verify:
  script:
    - pwsh ./harness.ps1 check
```

具体 YAML 语法根据实际 CI 平台调整。

需要保存至少 14 天：

```text
target/surefire-reports/
target/failsafe-reports/
target/site/jacoco/
harness/artifacts/
```

合并规则：

- 每次推送自动执行。
- 每个合并请求自动执行。
- `check` 失败时禁止合并。
- 初期超时设置为 15 分钟。
- 普通分支不能上传正式镜像。
- 普通分支不能部署共享环境。

### Step 20：验证门禁真的有效

使用临时分支完成一次故意失败演练：

1. 故意修改一个测试断言。
2. 推送代码。
3. 确认流水线失败。
4. 确认代码不能合并。
5. 确认可以下载失败报告。
6. 修复测试。
7. 再次推送。
8. 确认流水线成功。

没有完成这次演练，不能认为 CI 已经建好。

## 12. 合并请求 4：测试环境与镜像

### Step 21：构建唯一版本镜像

镜像使用 Git 提交号作为版本：

```text
computing-resource-workspace:a1b2c3d4
```

不使用 `latest`。

发布顺序：

```text
harness check 通过
→ 生成一次 jar
→ 生成一次镜像
→ 启动镜像
→ 对镜像执行冒烟测试
→ 上传镜像仓库
```

同一次发布只构建一次。测试环境和生产环境必须使用同一个镜像。

当前生产 `Dockerfile` 缺少的证书、RASP 包和 key 文件，需要由平台人员选择：

- 放入受控的内部基础镜像；或
- 发布时通过受保护文件注入。

不能把生产证书、密码或 key 提交 Git。

### Step 22：自动部署测试环境

只允许主分支执行：

```text
自动检查
→ 构建镜像
→ 镜像冒烟测试
→ 上传镜像
→ 部署测试环境
→ 测试环境冒烟测试
```

失败处理：

```text
保存失败日志
→ 切回上一个成功镜像
→ 再次执行健康检查
```

必须完成一次故意失败的回退演练，目标是在 5～10 分钟内恢复。

### Step 23：生产环境保持人工确认

测试环境稳定至少两周后，生产发布流程：

```text
测试环境验证通过
→ 指定人员人工批准
→ 确认镜像版本
→ 部署生产
→ 执行生产冒烟测试
→ 观察日志和错误量
→ 成功结束或回退
```

AI、普通开发分支和合并请求都不能拥有生产权限。

### Step 24：数据库变更规则

Liquibase 必须遵守：

1. 已执行过的 changeset 永远不修改。
2. 每次数据库变更只新增 changeset。
3. 第一版先增加表或字段，不立即删除旧字段。
4. 新旧两版代码都能使用变更后的数据库。
5. 确认不再需要回退后，后续版本再删除旧字段。
6. 删除字段、删除表、批量修改数据必须人工审核并备份。

## 13. 资源清理与记录保留

### 每次自动验证后删除

- MaaS 临时容器。
- MySQL 容器和测试数据库。
- Redis 容器及其中的数据。
- WireMock 容器。
- Docker 临时网络。
- 临时测试文件。
- 测试使用的假 API Key 数据。

### 每次自动验证后保留

```text
harness/artifacts/
├── application.log
├── compose.log
├── environment-info.txt
├── smoke-request.json
├── smoke-response.json
├── database-check.txt
└── test-summary.json

target/
├── surefire-reports/
├── failsafe-reports/
└── site/jacoco/
```

保留原则：

- 报告保存在宿主机或 CI 报告存储中，不能只存在容器内。
- 日志必须隐藏密码、Authorization、API Key 和敏感请求内容。
- 成功时保存摘要，失败时保存更完整的诊断信息。
- CI 报告建议至少保留 14 天。

## 14. AI 开发环境

AI 工作区至少提供：

```text
JDK 21
Git
Docker
Docker Compose
PowerShell 7
Maven 私有仓库只读凭据
独立 Git 分支或 worktree
4 核 CPU
8 GB 内存
20 GB 临时磁盘
```

AI 可以：

- 修改当前仓库代码。
- 启动本地 MySQL、Redis 和 WireMock。
- 运行全部测试。
- 查看本地日志和测试数据库。
- 构建本地镜像。
- 在明确授权后部署隔离测试环境。

AI 不可以：

- 访问生产数据库或 Redis。
- 获取真实推理服务 API Key。
- 获取生产 SSH key。
- 自动合并主分支。
- 自动发布生产。
- 修改已经执行的 Liquibase changeset。
- 把密码或 token 写入 Git。

### AI 固定执行流程

```text
1. 阅读需求、AGENTS.md 和相关设计文档
2. 执行 harness doctor
3. 执行现有单元测试，确认修改前基线
4. 分析影响范围
5. 增加能够复现需求或问题的测试
6. 修改代码
7. 执行相关单元测试
8. 执行相关集成测试
9. 执行完整 harness check
10. 检查代码差异
11. 输出验证报告
```

### AI 完成需求时必须报告

```text
修改了哪些文件
为什么这样修改
新增或修改了哪些测试
单元测试结果
集成测试结果
冒烟测试结果
是否修改数据库
是否修改外部 API
测试报告和日志位置
仍然存在的风险
```

## 15. 需求模板

```markdown
## 需求名称

支持某模型的 thinking 参数。

## 当前行为

请求中的 thinking 参数会被删除。

## 期望行为

- kimi-k2.6 保留 thinking。
- 不支持 thinking 的模型仍删除该参数。
- 流式和非流式都生效。

## 明确不修改

- 不修改 Anthropic 响应结构。
- 不修改其他模型的默认参数。
- 不修改数据库结构。

## 示例输入

提供一份完整请求 JSON。

## 示例输出

提供期望转发给 Provider 的 JSON。

## 验收标准

- 新增单元测试。
- 新增非流式集成测试。
- 新增流式集成测试。
- `harness.ps1 check` 通过。
```

涉及业务规则时，例如“哪些用户可以使用哪些模型”，必须由人确认规则。AI 可以分析和提出方案，但不能自行制定业务政策。

## 16. 建议执行日程

### 第一周

| 日期 | 工作 | 完成标志 |
|---|---|---|
| 第 1 天 | Maven Wrapper、`doctor`、`unit` | 559 个测试稳定通过 |
| 第 2 天 | MySQL、Redis、WireMock Compose | 三个容器健康 |
| 第 3 天 | Harness 配置、跳过外部配置、数据库解密隔离 | IDEA 可以启动 Spring |
| 第 4 天 | `/health`、Actuator、固定数据、普通 Mock | 普通对话成功 |
| 第 5 天 | SSE Mock、`smoke`、`reset`、`down` | 完整流程连续成功三次 |

### 后续四周

| 时间 | 工作 | 完成标志 |
|---|---|---|
| 第 2 周 | Testcontainers、Spring 启动、MySQL/Redis 测试 | `mvn verify -Pit` 通过 |
| 第 3 周 | 普通对话、SSE、鉴权、Provider 异常测试 | MaaS 核心链路闭环 |
| 第 4 周 | 接入 CI、失败演练、合并门禁 | 测试失败不能合并 |
| 第 5 周 | 构建镜像、部署测试环境、回退演练 | 能部署且能回退 |

如果只有一名开发者兼职实施，可按 6～8 周安排。

## 17. 每个需求的完成标准

一个需求只有同时满足以下条件才算完成：

- 需求和边界已经明确。
- 修改范围与需求直接相关。
- 新增或修改了对应测试。
- 单元测试通过。
- 集成测试通过。
- 相关冒烟测试通过。
- 完整 `harness.ps1 check` 通过。
- 没有连接生产或共享测试数据。
- 没有提交密码、token、证书或 key。
- 数据库变更只新增 Liquibase changeset。
- 日志和报告已经保存。
- 最终说明包含修改内容、验证证据和剩余风险。

## 18. 初期不要做的事情

- 不要先引入 Kubernetes。
- 不要在本地搭建 Apollo。
- 不要调用真实付费模型做自动测试。
- 不要使用共享开发数据库执行自动测试。
- 不要用 H2 替代全部 MySQL 测试。
- 不要把生产证书和 key 提交仓库。
- 不要第一天要求 80% 覆盖率。
- 不要第一天让全部 SpotBugs 历史问题阻断提交。
- 不要第一版就自动发布生产。
- 不要让本地和 CI 使用两套不同命令。
- 不要让一次 Harness 执行复用上一次遗留的数据。

## 19. 实施前仍需确认的信息

以下信息不影响合并请求 1 和合并请求 2，但会影响后续 CI/CD：

1. 最终使用哪套 CI 平台。
2. 是否已有支持 Docker 的 CI 执行机。
3. 公司 Maven 私有仓库的 CI 凭据提供方式。
4. 公司 Docker 镜像仓库地址。
5. 测试环境采用 Docker Compose、Kubernetes 还是其他部署方式。
6. 当前生产 Dockerfile 中证书和 RASP 文件由哪个团队提供。
7. 谁拥有测试环境部署权限。
8. 谁拥有生产发布审批权限。

## 20. 最终验收目标

在一台干净电脑或 CI 执行机上执行：

```powershell
pwsh ./harness.ps1 check
```

系统能够自动完成：

```text
创建隔离环境
→ 启动真实 MySQL 和 Redis
→ 启动可控的外部服务 Mock
→ 启动 MaaS
→ 写入固定数据
→ 执行单元、集成和冒烟测试
→ 验证 MaaS 核心请求链路
→ 保存日志、请求、响应和测试报告
→ 删除临时容器和测试数据
```

只有该命令成功，代码才允许合并。
