# ChargingPoint-Bupt

BUPT 充电桩大作业后端，基于 Spring Boot 与 MySQL 实现电动汽车充电站的排队调度、分时计费、故障重调度及管理员监控报表服务。

## 核心功能

- **用户侧**：支持注册、登录与 JWT 刷新（HS256，24 小时有效），以及提交/修改/取消充电请求、实时查询排队与费用状态、主动结束充电和查看历史账单。
- **管理侧**：`admin123` 管理员账号可查看充电桩列表、单桩运行统计与等候车辆、启停或标记桩故障，以及按日期查询运营报表。
- **调度与故障处理**：内置模拟加速时钟（`10 ms` 模拟 1 秒）与多线程事件调度，配置 2 个快充桩（30 度/小时）、3 个慢充桩（7 度/小时）、6 车位等候区及单桩长度 2 的队列；桩故障或恢复时自动通过 `ErrorQueue` 触发重调度。
- **分时计费**：按峰（1.0 元/度）、平（0.7 元/度）、谷（0.4 元/度）分时电价加 `0.8` 元/度服务费自动结算账单。

## 技术栈

- **语言与框架**：Java（`.idea/misc.xml` 配置为 JDK 19）、Spring Boot `2.2.7.RELEASE`（Web + JDBC）、Maven
- **数据库与认证**：MySQL + Spring `JdbcTemplate`、JWT（`io.jsonwebtoken`）、Gson、全局 CORS

## 目录结构

```text
ChargingPoint-Bupt/
├── pom.xml                                        # Maven 依赖与项目配置
└── src/main/
    ├── resources/application.properties           # Spring Boot 配置
    └── java/
        ├── Function/
        │   ├── JwtUtil.java                       # JWT 生成与解析
        │   └── function.java                      # 计费、账单、故障重调度与权限逻辑
        └── com/example/application/
            ├── server.java                        # 启动入口及调度/计时后台线程
            ├── Charge.java                        # 用户侧充电与账单接口（/charge*）
            ├── Others.java                        # 认证、桩管理、报表及时间/心跳接口（/user*、/pile*、/report、/ping、/time）
            ├── AppConfig.java                     # MySQL DataSource 与 JdbcTemplate 配置
            ├── CorsConfig.java                    # CORS 跨域配置
            ├── database/DatabaseAccess.java       # MySQL 数据访问层
            └── Class/                             # 请求/响应 DTO 与实体类
```

## 本地运行

1. **环境要求**：JDK（建议 19）、Maven、MySQL（`localhost:3306`）。
2. **数据库配置**：
   - 实际生效的数据源在 [`AppConfig.java`](src/main/java/com/example/application/AppConfig.java) 中（默认 `jdbc:mysql://localhost:3306/user`，`root` / `123456`），可按需与 [`application.properties`](src/main/resources/application.properties) 一并调整。
   - 仓库未包含建表 SQL，需按 [`DatabaseAccess.java`](src/main/java/com/example/application/database/DatabaseAccess.java) 预先建立 `user`、`pileline`、`pile`、`chargestatus`、`bill`、`report`、`waitstatus` 七张表，并初始化 `0 ~ 4` 号充电桩数据（管理员接口需注册或创建用户 `admin123`）。
3. **启动服务**：

```bash
mvn spring-boot:run
```

也可以在 IntelliJ IDEA 中直接运行 `com.example.application.server`。服务默认监听 `8080` 端口，可通过 `GET http://localhost:8080/ping` 检查运行状态。
