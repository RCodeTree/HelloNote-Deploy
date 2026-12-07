FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim AS backend_builder

WORKDIR /HelloNote-Backend

COPY pyproject.toml uv.lock ./
# 用锁文件里锁定的版本，只装运行所需的第三方包，不装测试/lint 工具，也不把项目代码打进环境——这正是构建生产 Docker 镜像时想要的最小、最确定的 Python 环境，将安装依赖和安装项目分开
RUN uv sync --frozen --no-install-project --no-dev

# ----------------------------

FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

WORKDIR /HelloNote-Backend

COPY --from=backend_builder /HelloNote-Backend/.venv ./.venv
COPY . .

# 运行时优化（非应用配置，不覆盖 .env 中的业务配置）
ENV PATH=/HelloNote-Backend/.venv/bin:$PATH \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 应用配置（DATABASE_URL / JWT_SECRET / APP_ENV / SEED_DEMO_USER / UPLOAD_DIR 等）
# 一律从 .env 读取：.env 不进 Git，但需进入构建上下文，由 COPY . . 放到工作目录。
# UPLOAD_DIR 建议设为 /data/uploads，以匹配下方数据卷、避免容器重建丢文件。
# RUN mkdir -p /HelloNote-Backend/data/uploads

# Dockerfile 里的 EXPOSE 只声明端口，不代表端口是公开的
EXPOSE 8000 

# 健康检查端点为 /api/v1/health
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD .venv/bin/python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/v1/health', timeout=3)" || exit 1

CMD ["uvicorn", "app.main:app", \
     "--host", "0.0.0.0", "--port", "8000", \
     "--workers", "2", \
     "--proxy-headers", "--forwarded-allow-ips", "*"]

