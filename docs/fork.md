> 归属：[仓库总入口](../README.md)

# 本 Fork 改动说明

本仓库基于上游 [Nukesor/pueue](https://github.com/Nukesor/pueue) 维护，所有相对上游的差异严格收口在以下边界内：

## 相对上游的新增与调整

1. **多分支隔离启动配置（`launch/`）**：新增 `launch/pueue.example.yml` 模板与说明，允许在不改动任何上游 Rust 源码的前提下，通过 `-c launch/pueue.local.yml` 同机多开互不干扰的 `pueued` / `pueue` 实例。
2. **分支适配器（`.dev-tools/adapter.toml`）**：新增 `eucli-cf` 契约 4 适配器，开分支时自动渲染专属端口的 `launch/pueue.local.yml`。
3. **换行符锁（`.gitattributes`）**：统一源码为 LF，仅 Windows 脚本保持 CRLF。
4. **文档规范化清理**：按统一文档树整理入口与导航，移除上游社区模板（`.github/CONTRIBUTING.md`、`pull_request_template.md`）、上游 AI 指令文件（`AGENTS.md`、`CLAUDE.md`、`.github/instructions/`）及手工 `CHANGELOG.md`。

## 保持上游原样的部分

- **`pueue/` 与 `pueue_lib/` 核心 Rust 源码**：当前相对上游保持零改动，完整沿用上游守护进程、CLI 与通信库实现。
- **上游技术文档**：保留 [architecture.md](architecture.md) 与 [cross-compilation.md](cross-compilation.md) 原文，仅按本仓目录规范统一命名并补顶部归属导航。
