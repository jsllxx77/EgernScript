---
trigger: model_decision
description: "新建或开发 Rust 项目、异步服务（Tokio/Axum/SQLx）、系统组件或 WebAssembly 选型与验证时适用。"
---

# Rust 开发

## 选型和结构

- 优先用于性能或延迟敏感、内存受限、CPU 密集、系统底层、高安全要求和 WebAssembly 场景。先核对目标平台、工具链、编译特性和依赖支持。
- 沿用 `rust-toolchain.toml`、`Cargo.toml`、锁文件及最低兼容版本。新项目默认 stable 工具链和 Rust 2024 edition。多 crate 项目使用 Cargo workspace，简单项目避免无谓拆分。
- 服务按需要划分入口、业务和存储职责。沿用项目 API 约定，新服务默认 REST + JSON，统一错误结构和状态码，强类型服务间通信按需使用 gRPC。

## 按需选用

- 异步服务优先 Tokio。HTTP 服务用 Axum + `tower-http`，客户端用 `reqwest`。序列化用 `serde` 和 `serde_json`，gRPC 用 `tonic`，CLI 用 `clap`。
- 本地存储可选 SQLite，多人服务优先 PostgreSQL。按需使用 SQLx 和迁移脚本，默认不用重型 ORM。日志与追踪使用 `tracing`、`tracing-subscriber`。
- 库代码用 `thiserror` 表达可区分的错误，应用层可用 `anyhow` 补充上下文。用 `Result` 和 `?` 传播错误。生产路径避免 `unwrap()`、`expect()`，除非能说明不变量。

## 实现与验证

- 异步任务中避免阻塞调用，必要时使用 `spawn_blocking` 并限制并行度。为任务设置取消与退出机制，避免跨长时间等待持锁。
- 优先安全抽象。确需 `unsafe` 时缩小作用域，在附近用 `SAFETY` 注释解释调用方保证、生命周期、别名和边界等相关前提，并测试边界条件。
- 外部调用与数据层遵循 [安全规范](security.md)。资源与并发参照 [性能规范](performance.md)。
- 仅格式化任务涉及的文件。完整检查运行 `cargo fmt --check`、`cargo clippy --all-targets`、`cargo test` 和适用的 `cargo build`。新项目 Clippy 追加 `-- -D warnings`，现有项目遵循既有配置。按实际目标、特性组合和 workspace 范围验证。
- 发布前可按项目配置运行 `cargo audit` 或 `cargo deny`。跨平台与 Wasm 交付需区分宿主机构建、目标构建和实际运行结果，详见 [调试和验证](testing.md)。
