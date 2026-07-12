# 星影 Cinema — 影院订票系统（Spring Cloud 微服务）

> 🎬 小组协作课程项目，本仓库 Fork 自 [konpure/cinema-booking](https://github.com/konpure/cinema-booking)  
> **个人负责：板块8 — 服务治理（Nacos + Actuator + Docker Compose）**

## 架构总览

```
                 ┌──────────┐
                 │  Nginx   │  ← least_conn 负载均衡
                 │  :80     │
                 └────┬─────┘
                  ┌───┴────┐
             ┌────▼──┐ ┌──▼────┐
             │backend-1│ │backend-2│  ← 双实例部署
             └───┬───┘ └───┬───┘
                 │         │
    ┌────────────┴─────────┴────────────┐
    │  Nacos 注册中心 · Redis · MySQL   │
    │  RabbitMQ · ZooKeeper · Logstash  │
    │  Prometheus · Elasticsearch       │
    └───────────────────────────────────┘
```

## 技术栈

| 技术 | 用途 |
|------|------|
| Spring Boot / Spring Cloud | 微服务框架 |
| Nacos | 服务注册与发现 |
| Docker Compose | 容器编排（11 个服务） |
| Nginx | 反向代理 + least_conn 负载均衡 |
| Redis | 分布式座位锁 |
| RabbitMQ | 购票异步通知 |
| Actuator + Prometheus | 健康监控 + 指标采集 |
| MySQL | 数据持久化 |
| Vue 3 + Element Plus | 前端 SPA |
| ECharts | 管理端票房可视化 |
| SLF4J/Logback + ELK | 统一日志 |

## 🌟 板块8 — 服务治理（我的工作）

### 1. Nacos 服务注册与发现

- 集成 Nacos v2.3.2 作为注册中心，后端实例自动注册、心跳保活、宕机自动剔除
- Docker Compose 中配置 `depends_on` + health check，确保 Nacos 就绪后才启动后端

```yaml
# docker-compose.yml — Nacos 配置
nacos:
  image: nacos/nacos-server:v2.3.2
  environment:
    MODE: standalone
  healthcheck:
    test: ["CMD-SHELL", "curl -s http://localhost:8848/nacos/actuator/health | grep -q '\"status\":\"UP\"'"]
```

### 2. Actuator 健康监控

- 暴露 `/actuator/health` 和 `/actuator/prometheus` 端点
- Docker 和 Nginx 通过 `/api/health` 做健康探测
- Prometheus 配置拉取 `/actuator/prometheus` 指标

### 3. Docker Compose 容器编排

- 编排 **11 个服务**：MySQL、Redis、RabbitMQ、ZooKeeper、Nacos、backend-1、backend-2、Nginx、Logstash、Elasticsearch、Kibana、Prometheus
- **health check 链式依赖**：mysql → redis → rabbitmq → zookeeper → nacos → backend → nginx
- 每个服务配置了 health check 健康检查命令，确保前序服务就绪后才启动后序服务

### 4. 多阶段 Dockerfile 镜像优化

```dockerfile
# 阶段1：Maven 编译（包含 JDK + Maven，体积大）
FROM maven:3.9-eclipse-temurin-17 AS build
RUN mvn package -DskipTests

# 阶段2：仅 JRE 运行（体积小）
FROM eclipse-temurin:17-jre
COPY --from=build /app/target/app.jar .
```

将生产镜像从 **~600MB 优化至 ~200MB**，体积缩小约 66%。

### 5. Nginx 负载均衡

- `least_conn` 策略，将请求分发到后端双实例
- 结合 health 探针自动摘除异常实例

## 业务功能

- **5 家影城**（北京 3 家 + 上海 + 广州），顶部切换
- **10 部热映影片**，每影城多场次排片
- 在线选座购票（Redis 分布式锁）
- 卖品加购（爆米花、可乐、套餐）
- 订单查询、管理后台票房统计

## 本地启动

```bash
# Docker Desktop 启动（推荐）
cd docker
docker compose up -d --build
访问 http://localhost · 账号 demo/demo123

# 或本地模式（需预先安装 MySQL/Redis/RabbitMQ）
cd docker
.\start-rabbitmq.ps1
cd ..\backend
.\run-backend.ps1
cd ..\frontend
npm install && npm run dev
```

## 项目结构

```
├── backend/          Spring Boot 后端（板块8 服务治理）
├── frontend/         Vue 3 前端
├── docker/           Docker Compose + Nacos + Nginx + 监控栈
│   ├── docker-compose.yml       # 服务编排（11个服务）
│   ├── prometheus/              # Prometheus 配置
│   └── nginx/                   # Nginx 负载均衡配置
├── k8s/              K8s 部署（拓展）
├── hybrid-flask/     Flask 混合服务（拓展）
└── docs/             课程文档
```
