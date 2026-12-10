# Hello!Note Deploy

Hello!Note 的生产部署配置仓库，集中管理三个服务的镜像编排、Nginx 配置与部署文档。应用代码分别在 [`../HelloNote-Backend`](../HelloNote-Backend/README.md)、[`../HelloNote-Frontend`](../HelloNote-Frontend/README.md)，数据库脚本在 [`../sql/v1`](../sql/v1/README.md)。

## 架构与请求链路

```text
浏览器
  │ 80
  ▼
Nginx（前端容器）  ── /          → 静态资源（Vue Router history 回退）
                  ── /api/      → HelloNote-Backend:8000
                  ── /uploads/  → HelloNote-Backend:8000
                  ── /health    → 直接返回 ok（容器健康检查）
                         │
                         ▼
                  FastAPI 8000
                         │
                         ▼
                  MySQL 8.4（3306，容器名 HelloNote-Database）
```

三个容器位于同一 bridge 网络 `HelloNote-Network`，服务名即容器 DNS 名。启动依赖顺序为 `Frontend → Backend → Database`。

## 目录结构

```text
HelloNote-Deploy/
├── docker/
│   ├── docker-compose.yaml           # 三个服务的编排定义
│   ├── HelloNote-Backend/Dockerfile  # 后端镜像（复制源码后用 uv 运行）
│   ├── HelloNote-Frontend/Dockerfile # 前端镜像（pnpm build + nginx:alpine）
│   └── HelloNote-Database/Dockerfile # 仅 FROM mysql:8.4.11，用于转推 GHCR
├── nginx/nginx.conf                  # 实际生效的 Nginx 配置（由 compose 挂载）
├── doc/
│   ├── Hello_Note部署计划书.md        # 架构、部署前检查与服务器目录约定
│   ├── docker CICD 部署方向.md        # CI/CD 规划（构建与运行分离、tag 策略）
│   └── MySQ deb 源配置.md             # Debian 13 下配置 MySQL apt 源
└── .github/workflows/ci cd.yaml      # 当前仅构建并推送 Database 镜像
```

## 服务器前置条件

服务器目录约定主路径为 `/`，部署前准备：

```bash
mkdir -p /HelloNote/data/uploads /HelloNote/data/logs /HelloNote/data/mysql/data
mkdir -p /HelloNote/HelloNote-Data/v1
```

需要放到位的文件：

| 宿主机路径 | 用途 |
| --- | --- |
| `/HelloNote/HelloNote-Deploy/docker/.env` | 定义 `MYSQL_ROOT_PASSWORD`，供 compose 变量插值 |
| `/HelloNote/HelloNote-Backend/.env` | 后端配置，挂载到容器 `/HelloNote-Backend/.env` |
| `/HelloNote/HelloNote-Frontend/.env` | 前端配置挂载点（见下方注意事项） |
| `/HelloNote/HelloNote-Deploy/nginx/nginx.conf` | Nginx 配置，挂载到 `/etc/nginx/nginx.conf` |
| `/HelloNote/HelloNote-Data/v1/init.sql` | MySQL 首次初始化脚本，仅空数据目录时执行 |

还需要 Docker + Docker Compose，以及拉取私有镜像前的 `docker login ghcr.io`。

## 服务与镜像

| 服务 | 镜像 | 宿主机端口 | 说明 |
| --- | --- | --- | --- |
| `HelloNote-Frontend` | `ghcr.io/rcodetree/hellonote-frontend:latest` | 80 | 静态资源 + Nginx 反代 |
| `HelloNote-Backend` | `ghcr.io/rcodetree/hellonote-backend:<commit-sha>` | 8000 | FastAPI，固定到提交 SHA，便于回滚 |
| `HelloNote-Database` | `ghcr.io/rcodetree/hellonote-database:latest` | 3306 | MySQL 8.4.11，数据卷持久化 |

### 卷挂载

- Frontend：`nginx.conf` → `/etc/nginx/nginx.conf`；`data/logs` → `/var/log/nginx`；前端 `.env` → `/HelloNote-Frontend/.env`。
- Backend：`data/uploads` → `/HelloNote-Backend/data/uploads`；后端 `.env` → `/HelloNote-Backend/.env`。
- Database：`data/mysql/data` → `/var/lib/mysql`；`HelloNote-Data/v1/init.sql` → `/docker-entrypoint-initdb.d/init.sql`。

因此后端 `.env` 中 `UPLOAD_DIR` 应设为 `/HelloNote-Backend/data/uploads`，与卷挂载目标一致；设成其他路径会导致上传文件在容器重建后丢失。

## 配置来源（容易踩坑）

compose 中**没有** `env_file:` 键，配置通过三种不同方式进入容器：

1. **Database**：`environment` 中的 `MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}`，值来自执行 `docker compose` 的 shell 环境，或 compose 文件同目录下的 `.env`。未设置会导致 MySQL 启动失败。
2. **Backend**：绑定挂载 `.env` 文件，由 pydantic-settings 在进程工作目录读取，有效。
3. **Frontend**：挂载 `.env` 文件，但 `VITE_*` 变量在 `pnpm build` 时已编译进静态资源，**运行时挂载不会改变前端行为**。修改 API 地址必须重新构建镜像。

Nginx 配置也不在镜像内：修改配置必须改服务器上的 `/HelloNote/HelloNote-Deploy/nginx/nginx.conf`，然后 `docker compose restart HelloNote-Frontend`。

## 部署与运维

在 `/HelloNote/HelloNote-Deploy/docker` 目录下执行：

```bash
# 首次部署 / 拉取新镜像后重启
docker compose pull
docker compose up -d

# 查看状态与日志
docker compose ps
docker compose logs -f HelloNote-Backend
docker compose logs -f HelloNote-Frontend

# 单服务重启
docker compose restart HelloNote-Backend

# 停止（不会删除数据卷）
docker compose down
```

更新后端时修改 compose 中的 commit SHA 再执行 `pull && up -d`；回滚时把 SHA 改回旧值即可。前端与数据库使用 `:latest`，不会随源码提交自动更新，需要 CI 推送新镜像后再 `pull`。

当前 `.github/workflows/ci cd.yaml` 只构建 Database 镜像；前端与后端镜像需由其他流程推送。CI 支持通过 `workflow_dispatch` 指定历史 tag 触发回滚构建。

## Nginx 关键配置

配置文件：`nginx/nginx.conf`。

| location | 行为 |
| --- | --- |
| `/` | `try_files ... /index.html`，支持 Vue Router history 模式 |
| `= /index.html` | 禁用缓存，发版后立即生效 |
| 静态资源扩展名 | `expires 1y` + `immutable` |
| `/api/` | 反向代理到 `http://HelloNote-Backend:8000` |
| `/uploads/` | 反向代理到后端，提供头像文件 |
| `= /health` | 返回 200 `ok`，供镜像 HEALTHCHECK 使用 |

注意：`proxy_pass` 末尾不要加 `/`，否则 `/api/` 前缀会被剥掉，导致后端 404；自定义配置覆盖了镜像默认 nginx.conf，因此文件中手动 `include /etc/nginx/mime.types;`，否则 JS/CSS 会以 `application/octet-stream` 返回。

## 已知注意事项

- `depends_on` 只保证启动顺序，不等待 MySQL 就绪；后端启动失败时依赖 `restart: unless-stopped` 重试。
- compose 将 `3306` 和 `8000` 发布到所有网卡，建议用安全组/防火墙限制，或改为绑定 `127.0.0.1`。
- Frontend、Database 使用 `:latest`，不可复现；Backend 固定 SHA，可复现且可回滚。
- 数据库初始化脚本路径是 `/HelloNote/HelloNote-Data/v1/init.sql`（注意目录名是 `HelloNote-Data`）；宿主机文件缺失时 Docker 会创建同名目录，导致初始化失败。
- 更多部署前检查、服务器目录与安全要求见 `doc/Hello_Note部署计划书.md`；CI/CD 规划见 `doc/docker CICD 部署方向.md`。
