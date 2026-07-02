# DeepResearch Multi-Agent Assistant

基于多智能体架构的深度研究助手，结合 RAG（检索增强生成）和向量数据库技术，提供智能问答和研究辅助功能。

## 🛠️ 技术栈

### 后端
- **Python 3.10+** - 编程语言
- **FastAPI** - Web 框架
- **LangChain** - LLM 应用框架
- **LangChain Milvus** - Milvus 向量数据库集成
- **PostgreSQL** - 关系型数据库
- **Redis** - 缓存数据库
- **Milvus** - 向量数据库
- **Neo4j** - 图数据库（可选）

### 前端
- **Vue 3** - 前端框架
- **Vite** - 构建工具
- **TypeScript** - 类型安全

### 基础设施
- **Docker** - 容器化部署
- **Docker Compose** - 多容器编排

## 📦 环境依赖

- Python 3.10+ / 3.11
- Node.js 18+
- Docker & Docker Compose

## 🚀 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/your-username/deep_research.git
cd deep_research
```

### 2. 配置环境变量

复制环境变量模板并配置：

```bash
cp .env.example .env
```

编辑 `.env` 文件，填写关键配置：

```env
# 阿里云 API Key
DASHSCOPE_API_KEY=your-api-key

# 模型配置
MODEL=qwen-plus

# 多租户/会话
TENANT_ID=default_tenant
USER_ID=default_user
THREAD_ID=default

# 记忆与检索
ENABLE_MEMORY=true
ENABLE_MILVUS=true
MILVUS_HOST=127.0.0.1
MILVUS_PORT=19530
MILVUS_COLLECTION=mult_agent_memory

# 数据库配置
POSTGRES_DSN=postgresql://root:XdclassLO@.@127.0.0.1:5432/mydb
REDIS_URL=redis://:XdclassLO@.@127.0.0.1:6379

# 后端配置
CHECKPOINTER_BACKEND=postgres
SHORT_TERM_BACKEND=postgres
LONG_TERM_BACKEND=postgres
```

### 3. 启动基础设施

#### Redis

```bash
docker run -d --name redis \
  -p 6379:6379 \
  -e REDIS_USERNAME=root \
  -e REDIS_PASSWORD=XdclassLO@. \
  bitnami/redis:latest
```

#### PostgreSQL

```bash
docker run -d --name postgres \
  -p 5432:5432 \
  -e POSTGRES_USER=root \
  -e POSTGRES_PASSWORD=XdclassLO@. \
  -e POSTGRES_DB=mydb \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:16
```

#### Milvus

创建部署目录和配置文件：

```bash
mkdir -p ~/milvus-deploy
cd ~/milvus-deploy
```

创建 `docker-compose.yml` 文件（参考下方 Milvus 配置），然后启动：

```bash
mkdir -p etcd/data minio/data milvus/data milvus/logs
docker compose up -d
```

#### Neo4j（可选）

```bash
docker run -d \
  --name neo4j \
  --restart always \
  -p 7474:7474 \
  -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/Yong7623822 \
  -e NEO4J_PLUGINS='["apoc"]' \
  -v $HOME/neo4j/data:/data \
  -v $HOME/neo4j/logs:/logs \
  neo4j:5.18.0
```

### 4. 安装依赖

#### 后端依赖

```bash
pip install -r requirements.txt
```

#### 前端依赖

```bash
cd front/agent_front
npm install
```

### 5. 数据导入

将文档导入向量数据库：

```bash
python app/mult_agents/rag/ingest.py
```

### 6. 启动服务

#### 启动后端

```bash
cd app
python -m uvicorn app_main:app --host 0.0.0.0 --port 8000
```

#### 启动前端

```bash
cd front/agent_front
npm run dev
```

### 7. 访问地址

| 服务 | 地址 |
|------|------|
| 前端页面 | http://localhost:5173 |
| 后端 API | http://localhost:8000 |
| Milvus 管理界面 | http://localhost:8000 |
| Neo4j 管理界面 | http://localhost:7474 |

## 📁 项目结构

```
deep_research/
├── app/                    # 后端应用
│   ├── backend/            # FastAPI 后端
│   │   ├── config/         # 配置文件
│   │   ├── router/         # API 路由
│   │   ├── schemas/        # 数据模型
│   │   └── service/        # 业务服务
│   ├── mult_agents/        # 多智能体核心
│   │   ├── memory/         # 记忆模块
│   │   └── rag/            # RAG 模块
│   └── app_main.py         # 后端入口
├── front/                  # 前端应用
│   └── agent_front/        # Vue 3 前端
├── .env                    # 环境变量
├── .env.example            # 环境变量模板
├── requirements.txt        # Python 依赖
└── README.md               # 项目说明
```

## 🔄 Milvus Docker Compose 配置

```yaml
version: '3.8'

services:
  etcd:
    container_name: milvus-etcd
    image: quay.io/coreos/etcd:v3.5.18
    restart: unless-stopped
    environment:
      - ETCD_AUTO_COMPACTION_MODE=revision
      - ETCD_AUTO_COMPACTION_RETENTION=1000
      - ETCD_QUOTA_BACKEND_BYTES=4294967296
      - ETCD_SNAPSHOT_COUNT=50000
    volumes:
      - ./etcd/data:/etcd
    command: etcd -advertise-client-urls=http://etcd:2379 -listen-client-urls http://0.0.0.0:2379 --data-dir /etcd
    networks:
      - milvus-network
    healthcheck:
      test: ["CMD", "etcdctl", "endpoint", "health"]
      interval: 30s
      timeout: 20s
      retries: 3

  minio:
    container_name: milvus-minio
    image: minio/minio:RELEASE.2023-03-20T20-16-18Z
    restart: unless-stopped
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - ./minio/data:/minio_data
    command: minio server /minio_data --console-address ":9001"
    networks:
      - milvus-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3

  milvus-standalone:
    container_name: milvus-standalone
    image: milvusdb/milvus:v2.5.7
    restart: unless-stopped
    command: ["milvus", "run", "standalone"]
    security_opt:
      - seccomp:unconfined
    environment:
      ETCD_ENDPOINTS: etcd:2379
      MINIO_ADDRESS: minio:9000
      MINIO_ACCESS_KEY_ID: minioadmin
      MINIO_SECRET_ACCESS_KEY: minioadmin
    volumes:
      - ./milvus/data:/var/lib/milvus/data
      - ./milvus/logs:/var/lib/milvus/logs
    ports:
      - "19530:19530"
      - "9091:9091"
    depends_on:
      etcd:
        condition: service_healthy
      minio:
        condition: service_healthy
    networks:
      - milvus-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9091/healthz"]
      interval: 30s
      start_period: 90s
      timeout: 20s
      retries: 3

  attu:
    container_name: attu
    image: zilliz/attu:v2.5.7
    restart: unless-stopped
    environment:
      MILVUS_URL: milvus-standalone:19530
    ports:
      - "8000:3000"
    depends_on:
      milvus-standalone:
        condition: service_healthy
    networks:
      - milvus-network

networks:
  milvus-network:
    driver: bridge
    name: milvus-network
```

## 📝 重启服务

### Docker 服务重启

```bash
docker start redis postgres
```

### Milvus 服务重启

```bash
cd ~/milvus-deploy
docker compose restart
```

## 📄 License

MIT License
