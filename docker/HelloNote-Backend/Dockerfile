FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim AS backend_builder

WORKDIR /HelloNote-backend

COPY pyproject.toml uv.lock ./
# 用锁文件里锁定的版本，只装运行所需的第三方包，不装测试/lint 工具，也不把项目代码打进环境——这正是构建生产 Docker 镜像时想要的最小、最确定的 Python 环境，将安装依赖和安装项目分开
RUN uv sync --frozen --no-install-project --no-dev


FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

WORKDIR /HelloNote-backend

COPY --from=backend_builder /HelloNote-backend/.venv ./.venv
COPY . .

# 生产运行配置：关闭调试与演示数据播种，日志实时输出
ENV APP_ENV=production \
    SEED_DEMO_USER=false \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 上传目录独立于代码目录，声明为数据卷：容器重建不丢失头像文件
RUN mkdir -p /data/uploads
ENV UPLOAD_DIR=/data/uploads
VOLUME ["/data/uploads"]

EXPOSE 8000

# 健康检查端点为 /api/v1/health
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD .venv/bin/python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/v1/health', timeout=3)" || exit 1

# main.py 位于 app/ 目录，入口模块为 app.main:app；生产不使用 --reload
CMD [".venv/bin/uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
