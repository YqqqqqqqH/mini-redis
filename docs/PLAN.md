# 项目计划

## 目标

用 Go 从零实现一个兼容 Redis 协议的内存数据库：`redis-cli`、`redis-benchmark`、`go-redis` 等现成工具都能直接使用。实现过程中把每个设计决策写成文档，做到能脱离代码讲清楚"为什么这样设计"。

## 技术选型

- **业务代码只用 Go 标准库**，每一行都能讲清楚，没有黑盒。集成测试里引入 `go-redis` 客户端，证明真实客户端也能用。见 [ADR-001](decisions/001-stdlib-only-and-layout.md)。
- **协议**：RESP2（redis-cli 默认使用），同时支持 inline 命令（可以用 telnet 直接敲）。
- **默认端口**：6380，避免和本机真 Redis（6379）冲突，方便两者对比压测。

## 目录结构（随阶段逐步出现）

```
first_project/
├── cmd/goredis/main.go          # 入口：读取配置，启动服务，处理信号
├── internal/
│   ├── config/                  # 配置项（端口、AOF 开关、fsync 策略）
│   ├── resp/                    # RESP 解析器 + 回复编码
│   ├── server/                  # TCP 监听、每连接一个 goroutine、优雅关闭
│   ├── db/                      # 键空间、命令表/分发、过期、各类型命令
│   ├── datastruct/
│   │   ├── dict/                # 并发 map（第 6 阶段演进为分段锁）
│   │   └── skiplist/            # 有序集合底层跳表
│   └── aof/                     # AOF 写入、fsync 策略、启动时重放
├── test/integration/            # 起一个真实服务端，用 go-redis 测
└── docs/  PLAN.md  stages/  decisions/  interview.md
```

## 请求处理链路

```
TCP 连接 → 每连接一个 goroutine → bufio.Reader → RESP 解析出 [][]byte
        → 命令表查找 → 加锁执行 → 写 AOF → RESP 编码回复
```

## 核心设计决策（每条对应一份 ADR）

1. 每连接一个 goroutine，而不是 Redis 那样的单线程事件循环；Go 的 netpoller 底层就是 epoll。
2. RESP 为什么用长度前缀；TCP 粘包/半包怎么处理；pipelining 为什么不用专门实现就能支持。
3. 并发控制分两步演进：先用一把全局 `RWMutex`，压测之后换成分段锁，用数据说明为什么换。
4. 多 key 命令（MSET、RENAME）按分片序号顺序加锁，防止死锁。
5. 过期策略：惰性删除 + 定期采样（每 100ms 抽 20 个 key，过期比例 >25% 就继续抽）。
6. 持久化只做 AOF、不做 RDB；相对时间的 EXPIRE 写进 AOF 时改成绝对时间 PEXPIREAT。
7. fsync 三种策略（always / everysec / no）各自会丢多少数据，默认选 everysec。
8. 有序集合 = 跳表 + 哈希表；为什么不用红黑树；用 span 让 ZRANK 做到 O(log n)。
9. 类型系统：值用接口统一表示，类型不对时返回 `WRONGTYPE` 错误。
10. 范围取舍：只有一个数据库（不支持 SELECT）、不做集群。

## 每阶段的工作流程

1. **开工前讲解**：这个阶段要解决什么问题、有哪些方案、为什么选这一种。
2. **小步提交**：每个 commit 只讲一个概念，注释写"为什么"。
3. **阶段文档** `docs/stages/NN-*.md`：新的 Go 知识点、代码阅读顺序、关键决策、动手练习、自测题。
4. **阅读 + 动手**：按阅读顺序读代码 → 跑测试 → 用 redis-cli 手动验证 → 完成动手练习。
5. **验收**：不看代码回答自测题，通过后打 git tag（`stage-N`）进入下一阶段。
6. **决策记录** `docs/decisions/NNN-*.md`：背景 / 候选方案 / 决定 / 代价 / 可能的追问。
7. **题库** `docs/interview.md`：每阶段追加。

## 阶段划分（约 8 周）

| 周 | 阶段 | 内容 | 新学的 Go 知识 | 验收标准 |
|---|---|---|---|---|
| 1 | **0 环境 + Go 入门** | 升级 Go、装 WSL redis 工具、项目骨架、Tour of Go | 基础语法、slice/map、struct/method、interface、error、测试 | `go version` ≥ 1.27；首次 push |
| 2 | **1 网络 + 协议** | TCP 服务端 → RESP 解析器（表驱动测试 + 半包测试）→ PING / ECHO / QUIT / COMMAND | `net`、goroutine、`bufio`、`io.Reader`、`defer` | `redis-cli -p 6380 ping` 返回 PONG；pipelining 测试通过 |
| 3 | **2 键值 + 过期** | 命令表/分发；SET（EX/PX/NX/XX）GET DEL EXISTS INCR/DECR/INCRBY MSET MGET APPEND STRLEN TYPE KEYS DBSIZE FLUSHDB；EXPIRE PEXPIRE TTL PTTL PERSIST；惰性 + 定期过期 | `sync.RWMutex`、`time.Ticker`、`select`、函数类型 | 集成测试通过；`go test -race` 干净 |
| 4 | **3 持久化 + 优雅关闭** | AOF 追加写（后台 goroutine + channel）、三种 fsync 策略、启动时重放、EXPIRE → PEXPIREAT；SIGINT 时刷盘再退出；配置项 | `os.File`、channel、`context`、`os/signal`、`sync.WaitGroup` | 强杀进程重启后数据还在；everysec 最多丢 1 秒 |
| 5 | **4 更多数据类型** | List：LPUSH RPUSH LPOP RPOP LRANGE LLEN；Hash：HSET HGET HDEL HGETALL HLEN HEXISTS；Set：SADD SREM SMEMBERS SISMEMBER SCARD SINTER；WRONGTYPE | 类型断言 / type switch、`container/list` | 每个命令都有集成测试 |
| 6 | **5 有序集合（跳表）** | 带 span 的跳表；ZADD ZSCORE ZREM ZCARD ZRANK ZRANGE（WITHSCORES）ZRANGEBYSCORE | 指针、`math/rand`、benchmark | 跳表单测 + `go test -bench` 数据 |
| 7 | **6 性能 + 演进** | redis-benchmark 对比真 Redis；pprof 找瓶颈；全局锁 → 分段锁，多 key 有序加锁；时间够再做 AOF 重写 | `pprof`、`hash/fnv`、`sort` | "优化前/后 QPS"对比表 |
| 8 | **7 总结** | README 架构图 + 压测数据；脱离代码手写 RESP 解析器、跳表、LRU | — | 10 分钟讲完整个架构 |

### 削减线（进度落后时按顺序砍）

1. AOF 重写 → 2. SINTER 等集合运算 → 3. Hash 只保留 HSET/HGET/HDEL/HGETALL → 4. List 只保留 push/pop/LRANGE。

**不砍**：第 1–3 阶段、跳表、压测前后对比。

### 加分项（提前完成时再做）

MULTI/EXEC/WATCH 事务 → Pub/Sub → maxmemory + 近似 LRU 淘汰 → 主从复制。

## 验证方式

- **单元测试**：`go test ./...`，解析器、跳表、命令都用表驱动测试。
- **并发安全**：`$env:CGO_ENABLED=1; go test -race ./...`（Windows 上需要 gcc）。
- **真实客户端**：`test/integration/` 在随机端口起服务端，用 go-redis 调用每个命令。
- **手动**：WSL 里 `redis-cli -p 6380`，按阶段文档里的示例逐条敲。
- **性能**：`redis-benchmark -p 6380 -t set,get -n 100000 -c 50`（再加 `-P 16` 测 pipelining），和 6379 上的真 Redis 对比。
- **持久化**：写数据 → 强杀进程 → 重启 → 检查数据，分别验证 always 和 everysec。

## 开发环境

- Windows 11 + Go 1.27（编辑、编译、测试）
- WSL2 Ubuntu：`redis-cli`、`redis-benchmark`、对照用的真 Redis
- WSL 开启 mirrored 网络模式后，WSL 里可以直接连 Windows 上的 `127.0.0.1:6380`
