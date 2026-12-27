> 归属：[仓库总入口](../README.md)

# 构建与测试

本仓库为 Rust Workspace（成员 `pueue` 与 `pueue_lib`，edition、MSRV 与 `[workspace.lints.clippy]` 严格基线以 `Cargo.toml` 为准），并叠加 `.dev-tools/` 纯 Go 零依赖验证与治理底座。标准构建与验证动作统一登记于 [eucli-run.json](../eucli-run.json)；多分支隔离运行配置见 [launch/README.md](../launch/README.md)。

## 统一验证入口（推荐）

```powershell
# 快速本地自检（全套静态治理 + Rust fmt/clippy + .dev-tools 单测 + Rust 单元测试）
go -C .dev-tools run ./cmd/run-actions --root .. verify-fast

# 离线本机全量验收（包含隔离探针、造数、可复现构建、基准与本仓占位检查）
go -C .dev-tools run ./cmd/run-actions --root .. verify-all-local

# 重型验证（默认经 ci-route 路由至云端 GitHub Actions CI）
go -C .dev-tools run ./cmd/run-actions --root .. verify-all
```

若本仓已注册到跨仓调度器 `eucli-run`，也可直接按仓库名触发上述 `eucli-run.json` 中的动作。

## 常用 Cargo 构建与测试命令

```powershell
# 编译守护进程与客户端二进制（pueued / pueue）
cargo build --locked -p pueue --bins

# 仅跑共享库单元测试
cargo test --locked -p pueue-lib --lib

# 跑全工作区测试
cargo test --locked --workspace
```

## 使用隔离配置本地运行

```powershell
./target/debug/pueued -c launch/pueue.local.yml
./target/debug/pueue -c launch/pueue.local.yml status
```

<!-- edm-dep: Cargo.toml @ 76f12e7bcb75 -->
