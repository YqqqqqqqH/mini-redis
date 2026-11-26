# mini-redis

用 Go 从零实现的、兼容 Redis 协议（RESP2）的内存数据库。可以直接用 `redis-cli` 或任何 Redis 客户端连接。

> 这是一个学习项目：目标是在实现过程中弄懂网络编程、协议解析、并发控制、持久化和数据结构，并把每个设计决策记录下来。

## 当前进度

- [x] 第 0 阶段：环境与项目骨架
- [ ] 第 1 阶段：TCP 服务端 + RESP 协议（PING / ECHO）
- [ ] 第 2 阶段：String 命令 + 过期
- [ ] 第 3 阶段：AOF 持久化 + 优雅关闭
- [ ] 第 4 阶段：List / Hash / Set
- [ ] 第 5 阶段：有序集合（跳表）
- [ ] 第 6 阶段：压测、pprof、分段锁
- [ ] 第 7 阶段：文档与总结

## 运行

需要 Go 1.27 或更新版本。

```powershell
go run ./cmd/mini-redis
```

## 文档

- [项目计划](docs/PLAN.md)：架构、阶段划分、验证方式
- [阶段学习指南](docs/stages/)：每个阶段的知识点、代码阅读顺序、自测题
- [设计决策记录（ADR）](docs/decisions/)：每个关键决策的背景、方案对比和取舍
- [面试题库](docs/interview.md)
