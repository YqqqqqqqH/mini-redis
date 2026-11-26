# 第 0 阶段：环境与 Go 入门

**目标**：开发环境就绪，能看懂基础的 Go 代码，为第 1 阶段（网络 + 协议）做准备。
**预计时间**：约 15 小时，其中 Tour of Go 占 8–10 小时。

## 1. 环境准备

| 工具 | 用途 | 检查命令 |
|---|---|---|
| Go 1.27 | 编译、测试 | `go version` |
| git | 版本管理 | `git --version` |
| WSL Ubuntu 里的 redis-cli / redis-benchmark | 手动测试、压测 | `wsl redis-cli --version` |

在 WSL Ubuntu 里安装 Redis 工具（需要输入 sudo 密码）：

```bash
sudo apt update && sudo apt install -y redis-server redis-tools
```

装完后 WSL 里会自动跑起一个真 Redis（端口 6379），后面压测时用它做对照。

## 2. Go 入门：Tour of Go

地址：<https://go.dev/tour/>（中文版：<https://tour.go-zh.org/>）。重点按下面的顺序学：

| 章节 | 重要程度 | 本项目哪里会用到 |
|---|---|---|
| Basics：包、变量、函数、流程控制（for / if / switch / defer） | 必学 | 全部 |
| Basics：指针、struct、数组、**slice**、**map**、函数值、闭包 | 必学 | slice 用来存命令参数，map 是数据库本体 |
| Methods and interfaces：方法、**接口**、**error**、Reader | 必学 | `io.Reader` 是 RESP 解析的核心；数据库里不同类型的值用接口统一表示 |
| Generics | 可以先跳过 | 本项目基本不用 |
| Concurrency：**goroutine**、**channel**、buffered channel、range/close、**select**、**sync.Mutex** | 必学，最重要 | 每个连接一个 goroutine；AOF 后台写入用 channel；数据库加锁 |

学习建议：
- 每个练习都要在页面上亲手改一改再运行，不要只看。
- 完成 Concurrency 章节的 "Equivalent Binary Trees" 和 "Web Crawler" 两个练习，它们是理解 goroutine + channel 最好的材料。
- 后面遇到忘了的语法，查 <https://gobyexample.com/>，每个例子都很短。

## 3. 常用命令

```powershell
go run ./cmd/goredis      # 编译并运行
go build ./cmd/goredis    # 只编译，生成 goredis.exe
go vet ./...              # 静态检查常见错误
gofmt -l .                # 列出格式不规范的文件（没输出 = 都规范）
go test ./...             # 运行全部测试（第 1 阶段开始才有测试）
```

## 4. 代码阅读顺序

本阶段代码很少：

1. `go.mod`：模块路径 `github.com/skeelebalcitis-ai/first_project` 和 Go 版本。
2. `cmd/goredis/main.go`：程序入口，目前只打印一行字。
3. `.gitignore`、`.gitattributes`：哪些文件不进仓库、换行符怎么统一。
4. [ADR-001](../decisions/001-stdlib-only-and-layout.md)：为什么只用标准库、为什么这样分目录。

## 5. 动手练习

1. 改 `main.go` 里打印的文字，用 `go run ./cmd/goredis` 运行。
2. 在 `main` 函数里加一行 `x := 1`，但不使用 `x`，运行一次，读懂报错信息。再加一个没用到的 `import "os"`，看看报什么错。
3. 改回去，用 `go build ./cmd/goredis` 生成 `goredis.exe` 并运行它。

## 6. 自测题

不看资料，先自己说出答案，再展开核对。

<details>
<summary>1. go.mod 里的 module 路径有什么用？</summary>

它是本项目所有包的导入前缀。比如以后 `main.go` 要用解析器，就写 `import "github.com/skeelebalcitis-ai/first_project/internal/resp"`。它通常和仓库地址一致，这样别人用 `go get` 时能找到代码。
</details>

<details>
<summary>2. Go 为什么不允许"声明了但没使用"的变量和 import？</summary>

未使用的变量通常意味着 bug（写错了变量名，或者逻辑没写完）；未使用的 import 会拖慢编译、增加二进制体积。Go 把它们直接定为编译错误，而不是警告，强制代码保持干净。
</details>

<details>
<summary>3. slice 和数组有什么区别？append 时可能发生什么？</summary>

数组长度是类型的一部分（`[3]int` 和 `[4]int` 是不同类型），长度固定。slice 是对底层数组的"视图"，由指针、长度 len、容量 cap 三部分组成。append 时如果 cap 不够，会分配一个更大的新数组并把数据复制过去，所以 append 之后必须用返回值：`s = append(s, x)`。
</details>

<details>
<summary>4. goroutine 和操作系统线程有什么区别？</summary>

goroutine 由 Go 运行时调度，初始栈只有几 KB 且可以动态增长；操作系统线程由内核调度，栈通常是固定的 MB 级。所以一个程序可以轻松开几十万个 goroutine。Go 运行时把大量 goroutine 复用到少量系统线程上（GMP 调度模型，第 1 阶段会再讲）。
</details>

<details>
<summary>5. 多个 goroutine 同时读写同一个 map 会怎样？怎么解决？</summary>

Go 的 map 不是并发安全的，同时读写会导致运行时直接报错 `fatal error: concurrent map read and map write`，程序崩溃。解决方法是用 `sync.Mutex` / `sync.RWMutex` 保护，或者让一个 goroutine 独占这个 map、其他 goroutine 通过 channel 发请求给它。本项目第 2 阶段会面对这个选择。
</details>

## 验收

- [ ] `go version` 显示 1.27 及以上
- [ ] WSL 里 `redis-cli ping` 返回 `PONG`（连的是 WSL 里的真 Redis）
- [ ] 完成 Tour of Go 的 Basics、Methods and interfaces、Concurrency 三部分
- [ ] 5 道自测题都能不看答案说出来
