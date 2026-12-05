# Vue3 + Nginx + Docker + GitHub CI/CD 规划方向

## 一、整体思路
把"构建"和"运行"分开：CI 里负责打包成镜像，服务器只负责拉镜像跑起来。**构建在云端，运行在容器，部署靠镜像 tag，回滚靠 sha**，这是最省心也最好维护的路子。

## 二、Docker 方向
- 用**多阶段构建**：第一阶段用 Node 镜像装依赖、跑 `npm run build` 出 `dist`；第二阶段只用 Nginx 镜像把 `dist` 拷进去运行。最终镜像小、不含源码和 Node 环境。
- 加 `.dockerignore` 排除 `node_modules`、`dist`、`.git`，加快构建、减小上下文。
- 容器只暴露 80，其他交给宿主机或反向代理处理。

## 三、Nginx 方向
- 核心一条：`try_files ... /index.html`，否则 Vue Router history 模式刷新就 404。
- `index.html` 不缓存，静态资源（js/css/img）长缓存 + 文件名带 hash，发版自动失效。
- 开 gzip；如果前后端同域，加 `/api` 反代到后端服务。
- 加 healthcheck，方便编排和滚动重启。

## 四、CI/CD 方向
- **触发**：push 到 main 或打 tag 时跑。
- **CI 阶段**：checkout → 装依赖 → lint/测试（可选）→ 构建镜像 → 打两个 tag（`latest` + `github.sha`）→ 推送到 GHCR（用内置 `GITHUB_TOKEN` 就行，不用额外买仓库）。
- **CD 阶段**：SSH 到服务器，`docker pull` 新镜像 + `docker compose up -d` 重启。镜像 tag 用 sha，天然支持回滚。
- **备选**：小项目也可以让 CI 直接 SSH 到服务器 build，但占服务器资源、要装 Node，不推荐长期用。

## 五、配置与密钥方向
- GitHub **Secrets** 管：服务器 host/user/私钥、GHCR 拉取凭证（跨账号时）。
- 环境变量用 `.env.production`，**不进仓库**，CI 里注入或服务器上放。
- 服务器上只放 `docker-compose.yml` + `.env`，源码不落地。

## 六、服务器侧方向
- 装 Docker + compose 即可，不需要 Node。
- HTTPS 别塞进容器，用宿主机上的 Caddy / Traefik / certbot 做反向代理和证书，Nginx 容器只处理静态资源。
- 配好 `docker login ghcr.io` 或 deploy token，否则拉不了私有镜像。

## 七、优先级建议
1. 先把 Dockerfile + nginx.conf 跑通（本地 `docker build` + `docker run` 能访问）
2. 再加 GitHub Actions 的 build & push
3. 最后加 SSH 部署 + 服务器 compose
4. 收尾：healthcheck、回滚脚本、HTTPS