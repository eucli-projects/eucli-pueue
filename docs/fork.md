> 归属：[仓库总入口](../README.md)

# 本 Fork 改动说明

本仓库基于上游 [Nukesor/pueue](https://github.com/Nukesor/pueue) 维护，所有相对上游的差异严格收口在以下边界内：

## 相对上游的新增与调整

1. **多分支隔离启动配置（`launch/`）**：新增 `launch/pueue.example.yml` 模板与说明，允许在不改动任何上游 Rust 源码的前提下，通过 `-c launch/pueue.local.yml` 同机多开互不干扰的 `pueued` / `pueue` 实例。
2. **分支适配器（`.dev-tools/adapter.toml`）**：新增 `eucli-cf` 契约 4 适配器，开分支时自动渲染专属端口的 `launch/pueue.local.yml`。
3. **测试与治理底座对齐（`eucli-repo-base` + `eucli-test-base`）**：
   - 在 `.dev-tools/` 中叠加纯标准库 Go 零依赖验证与治理底座（仅保留与 Rust 守护进程/CLI 形态匹配的验证原子与占位入口），并新增统一动作清单 `eucli-run.json`、模板版本印记 `eucli-templates.json`、脱敏密钥扫描配置 `.gitleaks.toml` 及双平台统一验证工作流 `.github/workflows/ci.yml`；
   - 在根 `Cargo.toml` 补充 `[workspace.lints.clippy]` 严格基线（`cognitive_complexity` / `complexity` / `dbg_macro` / `todo` / `unimplemented`），并在 `pueue/Cargo.toml`、`pueue_lib/Cargo.toml` 通过 `[lints] workspace = true` 继承；
   - 清理 `pueue_lib` 两处文档注释示例中的硬编码宿主机路径，改为从环境变量 `PUEUE_SOCKET_PATH` 读取（满足 `HARD-01`）。
4. **换行符锁（`.gitattributes`）**：统一源码为 LF，仅 Windows 脚本保持 CRLF。
5. **文档规范化清理**：按统一文档树整理一跳入口与导航，接入 `.github/workflows/doc-check.yml` 严格体检门禁，移除上游社区模板（`.github/CONTRIBUTING.md`、`pull_request_template.md`）、上游 AI 指令文件（`AGENTS.md`、`CLAUDE.md`、`.github/instructions/`）及手工 `CHANGELOG.md`。

## 保持上游原样的部分

- **`pueue/` 与 `pueue_lib/` 核心 Rust 源码**：当前相对上游保持零业务改动，完整沿用上游守护进程、CLI 与通信库实现及原有发布与测试工作流。
- **上游技术文档**：保留 [architecture.md](architecture.md) 与 [cross-compilation.md](cross-compilation.md) 原文，仅按本仓目录规范统一命名并补顶部归属导航。
