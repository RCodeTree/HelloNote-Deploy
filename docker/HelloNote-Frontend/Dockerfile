# ============ 阶段 1：构建前端静态资源 ============
FROM node:24-alpine AS frontend_builder

# 用 npm 安装 pnpm，明确锁定版本，与 package.json 的 packageManager 保持一致
RUN npm config set registry https://registry.npmmirror.com/ \
    && npm install -g pnpm@12.16.1

WORKDIR /HelloNote-Frontend

# 先复制依赖清单，依赖不变时可复用缓存层
COPY package*.json pnpm-lock.yaml ./
RUN pnpm ci

# VITE_ 变量在构建期由 Vite 从 .env.production 读取并编译进前端代码。
# .env 不进 Git，但需进入构建上下文（见 .dockerignore）；
# CI 构建前由 Secrets 生成该文件即可。
COPY . .
RUN pnpm build


# ============ 阶段 2：nginx 运行镜像 ============
FROM nginx:alpine

COPY --from=frontend_builder /HelloNote-Frontend/dist/ /usr/share/nginx/html/

# dockerfile 中 expose 只声明端口，不做端口映射
# 在 docker-compose 的 ports 中，会将 expose 的端口映射到宿主机
EXPOSE 80

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -qO- http://127.0.0.1/health >/dev/null || exit 1

# nginx 默认以守护进程方式在后台运行，容器会因主进程退出而立即停止；
# daemon off 让 nginx 以前台运行保持容器存活，并作为 PID 1 正确接收停止信号
CMD ["nginx", "-g", "daemon off;"]
