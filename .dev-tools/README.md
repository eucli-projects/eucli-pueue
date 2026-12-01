# eucli-pueue 开发工具说明

`adapter.toml` 是 eucli-cf 的适配器清单（契约 4）：开分支时不改写任何文件。

构建与测试直接使用 Cargo：

- `cargo build --locked -p pueue --bins`
- `cargo test --locked -p pueue-lib --lib`
