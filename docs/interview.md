# 面试题库

每个阶段追加。格式：问题 → 30 秒回答 → 可能的追问。先自己说一遍，再展开看。

## 第 0 阶段：项目与 Go 基础

<details>
<summary>Q：为什么选 Go 来实现这个项目？</summary>

**30 秒回答**：Redis 这类服务的核心是网络 I/O 和并发。Go 有 goroutine 和基于 epoll 的 netpoller，写网络服务很自然；标准库里网络、并发、文件操作都有，不依赖第三方库就能完成整个项目；而且 Go 是很多互联网公司后端的主力语言。

**追问**：Go 和 C 写的 Redis 相比，性能差在哪里？（GC 停顿、goroutine 调度开销、每个连接一个 goroutine 带来的内存开销。第 6 阶段会用压测数据回答。）
</details>

<details>
<summary>Q：为什么业务代码不用第三方库？</summary>

**30 秒回答**：为了能讲清每一个实现细节。协议解析、网络模型、并发控制正是这个项目最值得做的部分，用库就等于跳过了它们。测试里用了 go-redis 客户端，作用是验证兼容性。详见 ADR-001。
</details>

<details>
<summary>Q：goroutine 为什么比线程轻量？</summary>

**30 秒回答**：goroutine 在用户态由 Go 运行时调度，初始栈只有几 KB、可以按需增长；创建和切换都不需要进入内核。系统线程的栈通常是 MB 级，切换要经过内核。Go 用 GMP 模型把大量 goroutine 复用到少量线程上。

**追问**：GMP 分别是什么？（G：goroutine；M：系统线程；P：处理器，持有可运行 goroutine 的本地队列，数量默认等于 CPU 核数。）
</details>
