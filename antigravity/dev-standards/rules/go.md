---
trigger: model_decision
description: "新建或开发 Go 项目、服务、CLI、Go 数据层选型（SQLite/PostgreSQL/pgx/sqlc/goose）与验证时适用。"
---

# Go 开发

## 适用范围与结构

- Go 是常规 API、微服务、网络服务、运维工具、CLI、桌面应用与本地工具的默认选择。Go 和 Rust 同样合适时选 Go。
- 使用 Go modules。检查 `go.mod`、`go.work`（如有）、工具链及 CI 版本。新项目使用兼容的稳定版，MyGO 另见 [桌面开发](mygo.md)。默认避免 cgo，确有需要时检查目标平台及交叉编译成本。
- 小工具按功能组织，服务复杂到需要分层时再分 Handler、Service、Repository。业务逻辑与传输和存储解耦，避免为每个类型机械创建接口。
- 沿用现有接口约定。新服务默认 REST + JSON，统一错误结构和状态码。强类型契约或服务间 RPC 按需选择 ConnectRPC（`connect-go`）或 gRPC。

## 按需选用

- 优先 `net/http`、`encoding/json` 和 `database/sql`。目标 Go 版本支持时直接使用标准库的方法路由及路径参数。复杂中间件组合或路由分组再评估 `chi`。
- 单机工具优先 SQLite + `modernc.org/sqlite`。多人服务优先 PostgreSQL + `pgx`，按需搭配 `sqlc`。用项目现有迁移工具或 `goose` 管理表结构，默认不用重型 ORM。
- 使用 `log/slog` 记录结构化日志。简单 CLI 使用 `flag`，子命令较多时再评估 Cobra。参数错误应有清晰提示和合适的退出码。

## 实现与验证

- 调用链传递 `context.Context`，尊重上游取消与超时。为后台任务明确退出条件，关闭服务时停止接收新任务并限时等待在途工作。
- 检查错误，使用 `fmt.Errorf("操作说明: %w", err)` 补充上下文。边界处将内部错误映射为稳定的对外错误。及时关闭响应体、结果集和文件，处理影响数据完整性的关闭或提交错误。
- 外部调用、数据库和日志遵循 [安全规范](security.md)。并发与资源密集代码参照 [性能规范](performance.md)。
- 使用 `testing` 编写测试。对变更文件运行 `gofmt` 或项目配置的 `goimports`。局部修改检查受影响包。完整检查包括 `go vet ./...`、`go test ./...` 和适用的 `go build ./...`，多模块按受影响模块执行。
- 已配置 `golangci-lint` 时沿用项目检查。并发改动在环境支持时增加竞态测试，发布前可用 `govulncheck`。按 [验证范围](testing.md) 说明未执行项。
