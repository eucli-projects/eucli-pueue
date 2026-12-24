> 归属：[仓库总入口](../README.md)

# 构建与测试

本仓库为 Rust Workspace（成员 `pueue` 与 `pueue_lib`，edition 与 MSRV 以 `Cargo.toml` 为准）。多分支隔离运行配置见 [launch/README.md](../launch/README.md)。

## 常用构建与测试命令

```powershell
# 编译守护进程与客户端二进制（pueued / pueue）
cargo build --locked -p pueue --bins

# 仅跑共享库单元测试
cargo test --locked -p pueue_lib --lib

# 跑全工作区测试
cargo test --locked
```

## 使用隔离配置本地运行

```powershell
./target/debug/pueued -c launch/pueue.local.yml
./target/debug/pueue -c launch/pueue.local.yml status
```

<!-- edm-dep: Cargo.toml @ cf226480d058 -->
