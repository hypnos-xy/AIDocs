# Java / Python / Node：功能对比

> 写于 2026-12-03（W01）。目的只有一个：**看到一个新名词时，能立刻说出它属于哪一层、对应另外两套里的哪个东西。**

---

## 0. 一句话

三套技术栈不是三个「语言」在比高低，而是**三套「运行时 + 包管理 + 框架」的组合**。比较要先分层，层不同就不能并列。

---

## 1. 先分层（这是全文的骨架）

| 层 | 回答什么问题 | 例子 |
| --- | --- | --- |
| 语言 | 你写的是什么语法 | Java、Python、JavaScript/TypeScript |
| 运行时 | 谁来执行你的代码 | JRE/JDK（JVM）、CPython、Node（V8） |
| 包管理 | 怎么下载、怎么管依赖 | Maven/Gradle、uv/pip、npm/pnpm |
| 包仓库 | 依赖从哪来 | Maven Central、PyPI、npm registry |
| 构建 | 编译、打包、测试怎么跑 | `mvn package`、`uv build`、`pnpm build` |
| 后端框架 | 怎么处理 HTTP、路由、中间件 | Spring Boot、FastAPI/Django、Express/NestJS |
| 前端框架 | 浏览器里的界面怎么组织 | React/Next.js、Vue、Angular |

**跨层不能并列**：React 和 Spring Boot 不是同类项，就像「方向盘」和「发动机」不能比谁更好。

---

## 2. 完整对照表

| 层 | Node 系 | Java | Python |
| --- | --- | --- | --- |
| 语言 | JavaScript / TypeScript | Java / Kotlin | Python |
| 运行时 | Node（V8 引擎） | JVM（JRE 负责跑，JDK 含编译器） | CPython 解释器 |
| 包管理 + 构建 | npm / pnpm / yarn | Maven / Gradle | uv / pip / poetry |
| 包仓库 | npm registry | Maven Central | PyPI |
| 构建产物 | 源码直接跑；打包产物如 `dist/` | `.jar` / `.war`（字节码） | `.py` 源码 / wheel（`.whl`） |
| 后端框架 | Express / NestJS / Fastify | Spring Boot / Quarkus / Micronaut | FastAPI / Django / Flask |
| 前端框架 | React / Next.js / Vue | —（不在同一层） | —（不在同一层） |
| 典型进程模型 | 单线程事件循环 + 异步 I/O | 多线程（Tomcat 线程池） | 单线程 + async（asyncio）/ 多进程 |
| 启动速度 | 快（毫秒~秒） | 较慢（JVM 预热，通常 3–10 秒） | 快 |

---

## 3. 三个必须分清的点

### 3.1 JRE 和 JDK 是两个东西

- **JRE = 运行时**：有它就能跑 `.class`，服务器上部署只需要 JRE。
- **JDK = 开发工具包**：包含 JRE，外加 `javac`、`jar`、`jdb` 等，开发时才需要。
- 对照：`node`（运行时）更像 JRE；`node + npm + 构建工具`合起来才更像 JDK。

### 3.2 mvn / npm / uv 的职责不一样

- **mvn（Maven）是完整构建工具**：编译、跑测试、打 jar、发布，全在一个生命周期里（`validate → compile → test → package → install`）。
- **npm / pnpm 主要是包管理 + 跑脚本**，构建要靠额外工具（Vite、Next、tsc）。
- **uv 更全能**：包管理 + 虚拟环境 + Python 版本管理 + 锁文件，一个工具顶 `pip + venv + pyenv + pip-tools`。
- Java 那边还有 **Gradle**（Kotlin DSL），新项目里很常见。

### 3.3 前端框架和后端框架不在同一层

| 层 | Node 系 | Java | Python |
| --- | --- | --- | --- |
| 前端 | React / Next.js / Vue | 无直接对等（Thymeleaf 是服务端模板，不是同类） | 无直接对等 |
| 后端 | Express / NestJS | Spring Boot | FastAPI / Django |

对应到本项目：

- `3000` 的 Next.js → **前端**（React 之上的框架）
- `8080` 的 Spring Boot → **后端**
- `8000` 的 FastAPI → **后端**

三个服务里两个是后端、一个是前端；前后端通过 HTTP 说话，不共享内存。

---

## 4. 三套的运行机制（面试会问「有什么区别」）

| | Java | Python | Node |
| --- | --- | --- | --- |
| 源码 | `.java` | `.py` | `.js` / `.ts` |
| 中间形态 | 编译成 `.class` 字节码 | 无（直接解释执行） | 无（V8 直接编译成机器码执行） |
| 执行者 | JVM：解释 + JIT 热点编译 | CPython：逐条解释字节码（`.pyc` 是缓存） | V8：JIT（Ignition 解释 + TurboFan 优化） |
| 类型系统 | 静态强类型（编译期查错） | 动态类型（运行时查错，可加 type hints） | 动态类型（TS 提供编译期检查） |
| 内存管理 | GC（分代） | 引用计数 + 循环 GC | GC（分代，V8 有 Orinoco） |
| 「一次编写到处运行」 | 靠 JVM（字节码跨平台） | 靠解释器（有解释器就能跑） | 靠 Node（跨平台运行时） |

一句话：**Java 编译成字节码交给 JVM；Python 交给解释器逐行跑；JS 交给 V8 即时编译。**

---

## 5. 生态里容易混的「同类项」清单

| 你想找 | Node 系 | Java | Python |
| --- | --- | --- | --- |
| Web 框架（轻） | Express / Fastify | Spark Java / Javalin | Flask |
| Web 框架（全） | NestJS | Spring Boot | Django |
| 异步 Web | —（天生异步） | Spring WebFlux / Vert.x | FastAPI（ASGI） |
| ORM | Prisma / TypeORM / Sequelize | JPA / Hibernate / MyBatis | SQLAlchemy / Django ORM |
| 数据库迁移 | Prisma Migrate / Knex | Flyway / Liquibase | Alembic / Django migrations |
| 测试 | Vitest / Jest | JUnit 5 / Testcontainers | pytest |
| 包/依赖锁文件 | `pnpm-lock.yaml` | `pom.xml`（版本在文件里）/ `gradle.lockfile` | `uv.lock` / `poetry.lock` |
| 环境隔离 | `node_modules`（按项目） | 无（JVM 全局，靠版本管理工具切 JDK） | `.venv` |
| 格式化/lint | Prettier / ESLint | Spotless / Checkstyle | ruff / black |
| 构建产物运行 | `node dist/main.js` | `java -jar app.jar` | `python -m app` 或 `uvicorn` |

---

## 6. 三套各自擅长什么（怎么选）

| 场景 | 更常见的选择 | 原因 |
| --- | --- | --- |
| 大型企业后端、金融、需要强类型和长期维护 | Java（Spring Boot） | 类型系统、生态成熟、JVM 稳定、招人容易 |
| 数据/AI/脚本/快速原型 | Python | 库多（numpy/pandas/torch）、写得快 |
| 高并发 I/O、实时通信、全栈同语言 | Node | 事件循环适合大量连接；前后端同一门语言 |
| 前端界面 | React/Vue（Node 生态） | 浏览器只认 JS |
| 命令行小工具 | Python / Node | 启动快、无编译 |
| 需要 JVM 生态（Kafka、Flink、Elastic） | Java/Scala | 官方客户端和生态在这边 |

**本项目的三件套组合**：Java 做业务后端、Python 做 AI 服务、Node 做前端——各用各的长处，靠 HTTP 拼起来。

---

## 7. 容易混淆的说法（正确表述）

1. Node 是**运行时**，语言是 JavaScript/TypeScript。
2. JDK 是**工具包**，Java 是语言，JVM 是虚拟机；三者不是同义词。
3. npm 只管**依赖和脚本**；Maven 还管编译、测试、打包、发布。
4. Python 依赖冲突是头号痛点，所以才有 venv / uv / poetry 这一层。
5. React 是**前端**，Spring Boot 是**后端**，两者不同层。
6. 装了 JDK 还要**版本对**：`pom.xml` 写 Java 21，就得用 21 的 JDK 编译。
7. pnpm 和 npm 都是 Node 的包管理器；pnpm 用硬链接省磁盘、装得更快。
8. Python 慢在**纯计算**；I/O 密集和调 C 库（numpy/torch）并不慢，AI 训练靠的就是它。

---

## 8. 面试可能问的 6 个问题

| 问题 | 答题要点 |
| --- | --- |
| JVM、JRE、JDK 的区别 | JVM 执行字节码；JRE = JVM + 类库（能跑）；JDK = JRE + 编译器/工具（能开发） |
| Java 为什么跨平台 | 编译成字节码，由各平台的 JVM 执行；「一次编译，到处运行」 |
| Python 的 GIL 是什么 | 全局解释器锁，同一时刻只有一个线程执行字节码；所以 CPU 密集用多进程，I/O 密集用 async/多线程 |
| Node 为什么适合高并发 | 单线程事件循环 + 非阻塞 I/O，避免线程切换开销；CPU 密集会堵住事件循环，要用 worker_threads |
| 静态类型 vs 动态类型 | Java 编译期查错、重构安全；Python/JS 灵活但错误推到运行时（TS 弥补） |
| 依赖锁文件的作用 | 锁定精确版本与哈希，保证「我这能跑、你那也能跑」；`pom.xml`/`uv.lock`/`pnpm-lock.yaml` |

---

## 9. 自测

- [ ] 说出 JRE 和 JDK 的区别，以及为什么服务器上只需要 JRE
- [ ] 说出 `mvn` 比 `npm` 多做了哪三件事
- [ ] 把 React、Spring Boot、FastAPI 正确分成「前端/后端」两行
- [ ] 解释为什么 Python 有 GIL 还能做高并发服务
- [ ] 说出本项目里 3000/8080/8000 各自属于哪一层
- [ ] 说出三种锁文件的文件名

---

## 10. 项目结构

三个根目录各管一件事：

| 根目录 | 是什么 | 和本表的关系 |
| --- | --- | --- |
| `E:\AILibrary` | 代码仓库（三服务 + 依赖） | 本表说的「运行时/包管理/框架」全在这里落地 |
| `E:\AIPlan` | 24 周学习计划（每天的任务文档） | 不参与运行，只规定「今天写哪个文件」 |
| `E:\docs` | 总结与沉淀（本文件所在） | 每周把学到的东西写成文档 |

### 代码目录树（`E:\AILibrary`）

```text
E:\AILibrary
├─ AGENTS.md                      给 AI 助手的项目约定
├─ README.md                      项目说明
├─ .gitignore                     忽略规则（.env / node_modules / target / .venv 等）
│
├─ backend/                       Java 21 + Spring Boot，端口 8080
│  ├─ pom.xml                     Maven 构建文件：依赖、插件、Java 版本
│  └─ src/main/
│     ├─ java/com/ailibrary/
│     │  ├─ Application.java      启动类（@SpringBootApplication）
│     │  └─ health/
│     │     └─ HealthController.java   GET /api/health
│     └─ resources/
│        └─ application.yml       端口 8080、服务名 library-api
│
├─ ai-service/                    Python 3.13 + FastAPI，端口 8000
│  ├─ pyproject.toml              依赖 + pytest / ruff 配置
│  ├─ uv.lock                     uv 锁文件（精确版本）
│  ├─ .env                        DEEPSEEK / DASHSCOPE 的 key（不进仓库）
│  ├─ app/
│  │  ├─ __init__.py
│  │  ├─ main.py                  FastAPI 应用，GET /health
│  │  └─ settings.py              pydantic-settings 读环境变量
│  └─ tests/
│     └─ test_health.py           pytest，1 个用例
│
├─ frontend/                      Node 24 + Next.js 15，端口 3000
│  ├─ package.json                根脚本：dev / build（转发给 user-web）
│  ├─ pnpm-workspace.yaml         工作区（apps/*）+ allowBuilds（sharp）
│  ├─ pnpm-lock.yaml              pnpm 锁文件
│  ├─ tsconfig.base.json          共享 TypeScript 配置
│  └─ apps/
│     └─ user-web/                唯一的应用
│        ├─ package.json          next / react 依赖 + dev / build 脚本
│        ├─ next.config.mjs       Next 配置
│        ├─ tsconfig.json         继承 tsconfig.base.json
│        └─ app/
│           ├─ layout.tsx         根布局（<html><body>）
│           ├─ page.tsx           首页：服务端 fetch 8080 与 8000，渲染三行
│           └─ globals.css        全局样式
│
├─ infra/                         PostgreSQL + Redis（Docker）
│  ├─ docker-compose.yml          ailibrary-postgres / ailibrary-redis
│  ├─ .env / .env.example         数据库账号密码（.env 不进仓库）
│  └─ init/
│     └─ 01-extensions.sql        首次启动建 vector / pg_trgm 扩展
│
└─ scripts/                       预留（目前为空）
```

### 一分钟看懂

- **每个服务一个根目录**：`backend/`、`ai-service/`、`frontend/`，互不依赖对方的构建工具。
- **每个目录必有的三样**：依赖声明（`pom.xml` / `pyproject.toml` / `package.json`）、锁文件（`pom.xml` 内嵌版本 / `uv.lock` / `pnpm-lock.yaml`）、源码目录（`src/` / `app/` / `app/`）。
- **配置与密钥分开放**：`.env` 被 `.gitignore` 挡住，仓库里只留 `.env.example`。
- **依赖是本地安装的**：`target/`、`.venv/`、`node_modules/` 都不进仓库，克隆后各自 `mvn` / `uv sync` / `pnpm install`。

---

## 11. 文件与三套技术的对应关系

### 11.1 同一个「角色」，三套各用什么文件

| 角色 | Node 系（frontend） | Java（backend） | Python（ai-service） |
| --- | --- | --- | --- |
| 依赖清单 | `package.json` | `pom.xml` | `pyproject.toml` |
| 锁文件 | `pnpm-lock.yaml` | `pom.xml` 里写死版本（或 `gradle.lockfile`） | `uv.lock` |
| 源码入口 | `apps/user-web/app/page.tsx` | `src/main/java/com/ailibrary/Application.java` | `app/main.py` |
| 路由/接口 | 文件即路由（`app/page.tsx` → `/`） | `@RestController` + `@GetMapping` | `@app.get("/health")` |
| 配置文件 | `next.config.mjs`、`tsconfig.json` | `application.yml` | `.env` + `settings.py` |
| 密钥文件 | 前端一般没有 | 环境变量 / `application.yml`（不提交） | `.env`（不提交） |
| 测试 | 无（未配） | `src/test/java`（未建） | `tests/test_health.py` |
| 构建命令 | `pnpm build` | `mvn package` | 无（源码直接跑） |
| 产物 | `.next/`、`dist/` | `target/library-api-0.0.1-SNAPSHOT.jar` | 无（解释执行） |
| 运行命令 | `pnpm dev` / `next start` | `mvn spring-boot:run` / `java -jar` | `uv run uvicorn app.main:app` |
| 本地私有目录 | `node_modules/` | `target/`、`.idea/` | `.venv/`、`__pycache__/`、`.ruff_cache/` |

### 11.2 每个文件的「层」归属

| 文件 | 层 | 说明 |
| --- | --- | --- |
| `.gitignore` | 工程 | 决定哪些文件不进版本库 |
| `backend/pom.xml` | 包管理 + 构建 | Maven 的项目对象模型 |
| `backend/src/main/resources/application.yml` | 配置 | 端口、服务名，等价于 Node 的 `.env`+配置、Python 的 `settings.py` |
| `backend/.../HealthController.java` | 后端框架 | 一个 HTTP 端点 |
| `ai-service/pyproject.toml` | 包管理 + 构建 | PEP 621 标准，uv 读它 |
| `ai-service/uv.lock` | 锁文件 | 精确到哈希 |
| `ai-service/app/settings.py` | 配置 | 读 `.env`，带默认值 |
| `frontend/pnpm-workspace.yaml` | 包管理 | 声明 monorepo 的包范围 |
| `frontend/tsconfig.base.json` | 构建 | TypeScript 编译配置 |
| `frontend/apps/user-web/app/page.tsx` | 前端框架 | React 组件，服务端渲染 |
| `infra/docker-compose.yml` | 基础设施 | 两个容器的镜像、端口、卷、健康检查 |
| `infra/init/01-extensions.sql` | 数据库 | 初始化 SQL，容器首次启动执行 |

### 11.3 三个服务的调用关系

```text
浏览器
  │  GET http://localhost:3000/
  ▼
Next.js（3000，前端 / Node）
  │  page.tsx 在服务端 fetch 两次
  ├─ GET http://127.0.0.1:8080/api/health ──► Spring Boot（8080，后端 / Java）
  └─ GET http://127.0.0.1:8000/health     ──► FastAPI（8000，后端 / Python）
                                                │
                                                └─ 后续周次接 PostgreSQL / Redis
```

- 三个服务**各自是独立进程**，端口不同，互不 import。
- 前端页面拿不到后端数据时不会报错退出，而是把那行显示成「未启动 / 不可用」——这就是弄坏演练能看到的现象。
- `infra` 的两个容器只有后端会用（数据库、缓存），前端不直连。

---

## 12. 端口与命令速查

| 端口 | 技术 | 启动命令 | 验证 |
| --- | --- | --- | --- |
| 3000 | Next.js（React） | `cd frontend && pnpm dev` | `curl http://localhost:3000` |
| 8080 | Spring Boot（Java 21） | `cd backend && mvn spring-boot:run` | `curl http://localhost:8080/api/health` |
| 8000 | FastAPI（Python） | `cd ai-service && uv run uvicorn app.main:app --port 8000` | `curl http://localhost:8000/health` |
| 5432 | PostgreSQL 16 + pgvector | `cd infra && docker compose up -d` | `docker compose ps` 看 healthy |
| 6379 | Redis 7 | 同上 | `docker compose exec redis redis-cli ping` |

依赖安装：`mvn -q -DskipTests package` / `uv sync` / `pnpm install`。
测试与检查：`mvn test` / `uv run pytest -q` / `uv run ruff check .`（前端暂未配测试）。
