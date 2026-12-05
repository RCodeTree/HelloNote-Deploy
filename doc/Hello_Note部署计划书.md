# Hello_Note部署计划书

## 一、项目架构与技术栈

### 1. 项目结构

本项目由两个相互独立、分别维护的子项目组成：

```
Hello!Note/
├── HelloNote-Frontend/   # 前端（Vue 3 SPA）
└── HelloNote-Backend/    # 后端（FastAPI 服务）
```

前后端为**前后端分离**架构：前端通过 HTTP 调用后端 REST API，后端接口统一挂载在 `/api/v1` 前缀下，头像等静态资源挂载在 `/uploads` 前缀下。

---

### 2. 前端（HelloNote-Frontend）

**形态**：单页应用（SPA），模块化 + 组合式 API。

| 类别 | 选型 | 版本 |
| ---- | ---- | ---- |
| 框架 | Vue 3（Composition API + `<script setup>`） | ^3.5 |
| 语言 | TypeScript | ~6.0 |
| 构建工具 | Vite | ^8.3 |
| 类型检查 | vue-tsc | ^3.3 |
| 包管理器 | pnpm | 12.16.1 |
| 路由 | Vue Router | ^4.5 |
| 状态管理 | Pinia | ^2.3 |
| HTTP 客户端 | Axios | ^1.7 |
| UI 样式 | Tailwind CSS | ^3.4 |
| 无头 UI | Headless UI（@headlessui/vue） | ^1.7 |
| 图标 | Lucide（lucide-vue-next） | ^1.0 |

**目录结构**（`src/`）：

```
src/
├── app/              # 应用入口与装配
│   ├── main.ts       # 入口：挂载应用、注册 Pinia / Router、同步主题
│   ├── App.vue       # 根组件（路由就绪后渲染布局，避免未登录闪现）
│   └── router/       # 路由表、路由守卫、路由类型
├── layouts/          # 布局壳：DefaultLayout（默认）、BlankLayout（空白）
├── modules/          # 业务模块（每个模块自含 api / stores / types / pages / components）
│   ├── auth/         # 登录 / 注册 / 个人中心
│   ├── dashboard/    # 数据面板（统计、活跃度、标签）
│   ├── home/         # 首页（欢迎、搜索、概览、最近编辑、置顶）
│   ├── notes/        # 笔记（列表、编辑器、广场、评论、点赞、导入）
│   ├── friends/      # 笔友（列表、详情、聊天入口）
│   ├── chat/         # 聊天
│   └── notifications/# 通知
├── components/       # 全局组件
│   ├── common/       # 通用（图标、输入、按钮、头像、骨架屏…）
│   ├── layout/       # 布局（侧栏、顶栏、用户菜单）
│   └── feedback/     # 反馈（Toast、空状态…）
├── services/http/    # Axios 统一封装（client / interceptors / types）
├── stores/           # 全局状态（app、theme）
├── composables/      # 组合式函数（useTheme、useToast、useNotifications）
└── directives/       # 指令（tooltip）
```

**关键技术点**：

- **请求层**：`services/http/client.ts` 统一封装 Axios，拦截器负责注入 `Authorization` Token 与统一错误处理。
- **状态管理**：全局状态（`app.store`、`theme.store`）+ 各模块局部 store（`auth`、`dashboard`、`notes`、`friends`、`chat`、`notifications`、`comment`），均基于 Pinia。
- **路由守卫**：`app/router/guards.ts` 实现登录态校验与未登录重定向；`routes.ts` 通过 `meta.layout` / `requiresAuth` 控制布局与鉴权。
- **主题体系**：CSS 变量 + `themes.css` 明暗双主题，`data-theme="dark"` 切换；`theme.store` 支持「浅色 / 深色 / 跟随系统」三态并持久化；Tailwind 通过自定义 token 映射到 CSS 变量。
- **视觉风格**：Retro + Minimal + Glass（复古 / 极简 / 玻璃拟态），大量使用 CSS 变量、`color-mix`、容器查询（`@container`）做响应式适配。
- **响应式**：全页面适配 full / half / small 三档，侧栏支持「完整 / 仅图标 / 自动隐藏」三态，移动端切换为抽屉式侧栏。
- **开发服务器**：`vite --host 127.0.0.1`，端口 `5173`，通过 Vite proxy 将 `/api`、`/uploads` 转发到后端 `127.0.0.1:8000`。

---

### 3. 后端（HelloNote-Backend）

**形态**：REST API 服务，分层架构（api / core / db / models / repositories / schemas / services）。

| 类别 | 选型 | 版本 |
| ---- | ---- | ---- |
| 语言 | Python | >= 3.12 |
| Web 框架 | FastAPI | >= 0.115 |
| ASGI 服务器 | Uvicorn | >= 0.30 |
| ORM | SQLAlchemy 2.x（同步 Session，`future` 模式） | >= 2.0 |
| 数据库驱动 | PyMySQL | >= 1.1 |
| 数据库 | MySQL（库名 `hello_note`） | — |
| 数据校验 | Pydantic v2 + pydantic-settings | >= 2.7 |
| 认证 | JWT（python-jose，HS256） | >= 3.3 |
| 文件上传 | python-multipart（本地存储） | >= 0.0 |
| 包管理器 | uv（uv.lock 锁定依赖） | — |

**目录结构**（`app/`）：

```
app/
├── main.py          # 应用入口：FastAPI 实例、CORS、路由注册、静态资源挂载、启动自愈与演示数据播种
├── api/             # 接口层
│   ├── deps.py      # 依赖（当前用户、鉴权）
│   └── v1/
│       ├── router.py          # /api/v1 路由聚合
│       └── endpoints/         # 端点：auth、notes、tags、comments、friends、chats、
│                              #       notifications、dashboard、activity、upload、health
├── core/            # 配置（config）、安全（security：密码哈希/JWT）、异常（exceptions）
├── db/              # 数据库引擎与会话（database、base、types）
├── models/          # SQLAlchemy ORM 模型
├── repositories/    # 数据访问层（每类实体一个 repository）
├── schemas/         # Pydantic 请求/响应模型
└── services/        # 业务逻辑层（校验、编排、事务）
```

**数据模型（领域表）**：

| 模型 | 说明 |
| ---- | ---- |
| `users` | 用户 |
| `notes` / `tags` / `note_tags` | 笔记、标签、笔记-标签关联 |
| `note_comments` / `note_likes` | 笔记评论、点赞 |
| `friendships` / `friend_settings` | 笔友关系、笔友个人设置（备注/隐私/关系类别/置顶） |
| `conversations` / `messages` | 会话、聊天消息 |
| `notifications` | 通知 |
| `user_activity` | 用户活跃度 |

**关键技术点**：

- **分层职责**：`endpoints` 只做参数解析与响应包装，业务逻辑在 `services`，数据访问在 `repositories`，模型与校验分别由 `models` / `schemas` 承担。
- **数据库**：MySQL 8，`mysql+pymysql` 连接串（`charset=utf8mb4`）；SQLAlchemy 同步引擎 + `sessionmaker`，`get_db` 依赖为每个请求提供会话。
- **迁移**：`sql/v1 ~ v11` 提供版本化 SQL 迁移脚本；`main.py` 启动时执行「幂等自愈」建表 / 加列 / 数据回填（`checkfirst` + `information_schema` 判断），确保未跑迁移的开发库也能正常启动，生产环境以 SQL 脚本为准。
- **认证**：JWT（HS256），`core/security.py` 提供密码哈希与 Token 签发/校验；`api/deps.py` 提供「当前用户」依赖注入。
- **配置**：`pydantic-settings` 从 `.env` 读取（数据库地址、JWT 密钥、CORS、上传目录等），`.env.example` 提供模板。
- **CORS**：`allow_origins` 由配置控制（开发默认 `http://127.0.0.1:5173`、`http://localhost:5173`）。
- **静态资源**：头像上传保存到本地 `uploads/`，通过 `StaticFiles` 挂载为 `/uploads`。
- **开发数据**：`app_env != production` 且 `seed_demo_user` 开启时，启动自动播种演示账号（`demo / demo1234`）与示例笔记。
- **API 文档**：FastAPI 自动生成 Swagger UI（`/docs`）与 ReDoc（`/redoc`）。

---

### 4. 前后端对接约定

| 项 | 约定 |
| ---- | ---- |
| API 前缀 | `/api/v1` |
| 认证方式 | 登录返回 `access_token`（JWT），前端 `Authorization: Bearer <token>` 注入 |
| 静态资源 | `/uploads/**`（头像等） |
| 开发代理 | 前端 `5173` → 后端 `8000`（`/api`、`/uploads`） |
| 跨域 | 后端 CORS 白名单控制 |

## 二、部署前准备

### 1. 项目环境检查
#### 1.1 Vue3 前端
-   [ ] 可以正常执行 `pnpm build`。
-   [ ] 生产环境 API 地址不再指向 `localhost`。
-   [ ] 前端路由支持刷新和直接访问（Nginx 配置 SPA 回退 --- 后期在服务器上安装服务）。
-   [ ] 图片、字体和静态资源路径正确。
-   [ ] 不将数据库密码、JWT 密钥等敏感信息写入前端。
-   [ ] 检查浏览器控制台和网络请求，没有明显生产环境错误。
-   [ ] 确认生产构建产物目录，通常为 `dist/`。
示例环境变量：
``` bash
# .env.development
VITE_API_BASE_URL=http://localhost:8000

# .env.production
VITE_API_BASE_URL=https://服务器IP地址:8080/api
```

**重要：** `VITE_`
前缀变量会被编译进前端代码，用户可以在浏览器中查看。只能放置公开配置，不能放置密码、密钥或其他机密。

---

#### 1.2 FastAPI 后端
-   [ ] 可以独立启动 FastAPI。
-   [ ] 生产环境不使用 `--reload`。
-   [ ] 关闭调试模式，避免向用户暴露调试信息。
-   [ ] 数据库连接信息通过环境变量读取。
-   [ ] JWT、Session、邮件等密钥不硬编码在代码中。
-   [ ] CORS 仅允许实际需要的前端来源。
-   [ ] 上传文件有大小、类型和存储路径限制。
-   [ ] 不依赖开发电脑上的绝对路径。
-   [ ] 日志不输出密码、Token、密钥等敏感内容。
-   [ ] 确认生产启动命令、工作目录和依赖安装方式。

生产环境启动示例：
``` bash
uv run uvicorn 项目中具体 main.py 所在的模块 --host 服务器IP地址 --port 8000
```

### 2. 配置文件与环境变量
#### 2.1 服务器内部基本项目结构 --- 后期的服务器配置
`主路径: ~/`
``` bash
Hello!Note/
├── HelloNote-Frontend
|   ├── .env              # 环境变量（生产）
|   ├── .env.development  # 环境变量（开发）
|   ├── .env.example      # 环境变量模板
|   └── dist/             # 构建产物
├── HelloNote-Backend
|   ├── .env              # 环境变量（DATABASE_URL、JWT_SECRET 等）
|   ├── .env.development  # 环境变量（开发）
|   ├── .env.example      # 环境变量模板
|   ├── app/              # 应用源码
|   |── main.py           # 应用入口
|   |── api/              # 接口层（v1 端点）
|   |── core/             # 配置 / 安全 / 异常
|   |── db/               # 数据库引擎与会话
|   |── models/           # ORM 模型
|   |── repositories/     # 数据访问层
|   |── schemas/          # Pydantic 模型
|   |── services/         # 业务逻辑层
|   ├── pyproject.toml    # 依赖与元信息
|   ├── uv.lock           # uv 锁定的依赖版本
|   ├── uploads/          # 上传文件存储
|   ├── README.md
|   └── test_main.http    # 接口测试脚本
└── HelloNote-Deploy
    |—— CI/CD # 使用 github / gitee
    |—— docker # Dockerfile 、docker-compose.yml
    └── nginx # nginx 配置
```

环境变量配置检查：

| 配置项                | 用途                             |
| ---- | ---- |
| `DATABASE_URL`        | MySQL 连接地址                   |
| `SECRET_KEY`          | JWT 或其他签名密钥               |
| `CORS_ORIGINS`        | 允许访问后端的来源               |
| `DEBUG`               | 生产环境关闭                     |
| `UPLOAD_DIR`          | 用户文件存储目录 |
| `ACCESS_TOKEN_EXPIRE` | 访问令牌有效期 |
| `SMTP_*` | 邮件服务配置（项目中暂时不使用） |

管理规则：

-   将 `.env.example` 提交到 Git，提供变量名称和说明，不放真实密码。
-   将实际 `.env` 加入 `.gitignore`。
-   生产环境密钥只保存在服务器或安全的密钥管理系统中。
-   不要把生产环境 `.env` 上传到公开仓库。
-   生产密钥应使用足够强的随机值，并妥善保管。

---

#### 2.2 数据库准备
-   [ ] 数据库表结构检查。
-   [ ] 有可重复执行或有明确执行说明的初始化 SQL。
-   [ ] 区分开发测试数据与正式用户数据。
-   [ ] 明确数据库版本及字符集。
-   [ ] 推荐使用 `utf8mb4` 字符集。
-   [ ] 如果项目结构持续变化，建立数据库迁移机制（例如 Alembic）。
-   [ ] 创建专用应用数据库账号，遵循最小权限原则。
-   [ ] 准备数据库备份和恢复步骤。

安全要求：

-   不要将 MySQL `3306` 端口直接开放到公网。
-   MySQL 优先只监听本机或 Docker 私有网络。
-   后端通过内网连接数据库。
-   需要远程管理时，优先使用 SSH 隧道或受控 VPN。
-   不要让应用使用 MySQL `root` 账号。

---

#### 2.3 文件上传与存储
`说明:` 
`当前初期项目，文件上传与存储使用本地文件存储，只有用户头像存服务器磁盘，其余所有内容(笔记、评论、聊天、通知、好友关系)都以文字的形式存储在 MySQL 数据库中`
初期使用服务器本地存储：
1. 
2. 

`主路径: ~/`
``` bash
Hello!Note/data
├── uploads/ 
|   └── avatars/
├── backups/ # 备份文件
├── restore/ # 数据备份与恢复
└── logs/ # 日志文件
```

文件存储注意事项：

-   上传目录应位于应用代码目录之外。
-   应用升级、容器重建时不能删除上传文件。
-   对上传文件进行大小、扩展名、MIME 类型及实际文件类型校验。
-   文件名不要直接信任用户输入，建议使用随机文件名。
-   防止上传可执行脚本并被 Web 服务器执行。
-   根据业务需要设置访问权限；私人附件不能被任意公开访问。
-   备份时同时考虑数据库记录和实际文件，避免只恢复其中一部分。

后期文件量增加时，迁移到对象存储，例如：

-   阿里云 OSS；
-   腾讯云 COS；
-   Cloudflare R2。

迁移前应设计统一的文件存储接口，减少业务代码对本地磁盘路径的依赖。