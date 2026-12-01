# eucli-pueue 开发工具说明

`adapter.toml` 是 eucli-cf 的适配器清单（契约 4）：开分支时由 `launch/pueue.example.yml` 生成本分支专用的 `launch/pueue.local.yml`，开发时用 `pueued -c launch/pueue.local.yml`（客户端同理）启动。

构建与测试直接使用 Cargo：

- `cargo build --locked -p pueue --bins`
- `cargo test --locked -p pueue-lib --lib`
