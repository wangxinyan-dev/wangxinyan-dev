Hi, I'm Wang Xinyan 👋

Java 后端开发 · AI 应用方向(LLM / RAG)

🎓 太原理工大学 · 软件工程 · 2027 届

关注 Java / Spring Boot 后端工程,以及 LLM 应用开发(RAG、Agent)。习惯把技术选型背后的 trade-off 讲清楚,而不只是「会用」。

🛠 技术栈

| 分类       | 技术                                                         |
| ---------- | ------------------------------------------------------------ |
| 后端       | Java 17 · Spring Boot 3 · Spring AI · Spring Security · MyBatis-Plus · Caffeine |
| 中间件     | Redis · Redisson · RabbitMQ / Kafka · ShardingSphere         |
| AI / LLM   | RAG · PgVector · Embedding · Function Calling · SSE · Prompt Engineering |
| 前端       | Vue 3 · Element Plus · Vite · Axios · ECharts                |
| 数据与工程 | MySQL · PostgreSQL · Docker Compose · Git                    |

🚀 项目

[campus-event](https://github.com/wangxinyan-dev/campus-event) — 高并发校园活动报名系统

Spring Boot 3.5 + ShardingSphere + Redis + Kafka + Redisson + Resilience4j,黑马点评重构改造

- 分片倾斜改造:雪花 ID 分片键低熵导致 4 片利用率仅 50%,改 `MOD→HASH_MOD` 后实测 `[0,49938,50062,0] →` [246,240,282,232],利用率 100%
- Outbox 事务消息:Redis Lua 原子预扣名额 + 报名单/Outbox 同事务落库 + 指数退避重试,Kafka 宕机报名不丢(容器级故障演练验证)
- 熔断降级与可观测:Redis 击落走 DB 直读兜底(Resilience4j `@CircuitBreaker`),Micrometer + Prometheus 全链路埋点
- 多级缓存与失效广播:Caffeine→Redis→DB 三级缓存,布隆防穿透、Redisson 互斥锁防击穿、跨实例 Kafka 失效广播

[mental-ai-assistant](https://github.com/wangxinyan-dev/mental-ai-assistant) — AI 心理健康咨询系统

Spring Boot + Spring AI + PgVector,前后端分离,独立全栈开发

- RAG 检索 6 版演进:TF-IDF → Embedding → PgVector + HNSW → 异步向量化 + 批量 Embedding →粗召回 + 可选 Rerank 两段式
- 双数据源一致性:MySQL(业务)+ PostgreSQL/pgvector(向量)影子表原子切换,索引重建零空窗
- 用数据决策 RAG 演进:96 篇自建语料 + recall@k 评测体系,Rerank 0.83→0.92 接入、混合检索 0.83→0.75 不接
- 性能量化:发布文章 10s → 200ms,Embedding 调用次数降 90%,用户活跃度 SQL 90 → 3 次
- 工程与安全:30+ 个核心单元测试全绿,Docker Compose 四容器一键部署;补 IDOR 越权修复、真实 LLM 情绪分析异步生成、上传文件四重防御(扩展名+Content-Type+大小+UUID)

📫 联系

- 📧 Email:2488805996@qq.com

---

持续学习中,欢迎交流与指正。
