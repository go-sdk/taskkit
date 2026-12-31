# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 修改原则

- 这是个人 Go 任务基础类库，优先保持调度语义明确、生命周期统一和公共 API 简洁。
- 根包只提供内存调度、任务上下文和并发执行；Redis 等可选依赖放入独立子包。
- 注释和维护文档使用简体中文，只描述最终设计意图、行为和关键约束。
- 错误创建、包装和判断使用 `core/errx`；错误文本和日志消息使用小写字母开头。

## 设计约束

- `NewManager` 成功后立即启动调度器，并通过 `core/lifex` 自动关闭；调用方不需要手动启动。
- Manager 使用业务 ID 维护进程内唯一任务，底层 gocron job name 固定为业务 ID，确保分布式锁键稳定。
- `Pause` 可以通过 `Resume` 恢复，`Shutdown` 是幂等且不可逆的最终关闭。
- 任务使用 `*taskkit.Context`，同时保持标准 `context.Context` 的取消和值传递语义。
- 每次执行必须统一生成 run ID、记录结构化日志并恢复 panic。
- `WithSingleton` 使用跳过并重新调度模式，不积压重复执行。
- Redis 锁只降低重复执行概率；权威副作用仍由业务幂等、版本条件或 fencing token 保护。
- `Parallel` 使用固定 worker 数；批次超时由父 Context 控制，单项超时由 `WithItemTimeout` 控制。
- 根包不持久化 Go 函数或任务定义；持久化调度需要独立的 handler 注册和同步协议。

## 验证边界

- 仅对改动文件运行 `gofmt`。确认可离线执行后，用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint` 和 `make test` 都先执行 `go mod tidy`。仅在获准整理依赖时使用，运行测试还须明确授权。
- 启动任务或访问 Redis 须明确授权。
