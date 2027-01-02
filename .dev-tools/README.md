> 归属：[仓库总入口](../README.md)

# `.dev-tools`：开发工具、治理隔离区与分支适配器

本目录与上游 Rust 产品源码物理隔离，包含两部分内容：

1. **分支适配器（`adapter.toml`）**：契约 4 配置，供 `eucli-cf` 在开分支时读取，按模板 `launch/pueue.example.yml` 渲染生成本分支专用的 `launch/pueue.local.yml`（不进 Git）。配置项语义与启动方式见 [launch/README.md](../launch/README.md)。
2. **纯标准库 Go 测试与治理底座（`eucli-test-base`）**：独立 Go 模块（零第三方依赖），与正式发版链路物理隔离。产品代码禁止导入本目录；同级 `cmd/*` 工具禁止互相导入，公共能力全部沉淀在 [common/](common/README.md)。

## 底座目录导航

| 模块 / 命令 | 干嘛的 | 什么时候用 |
| --- | --- | --- |
| [common/](common/README.md) | 零依赖公共底座（自隔离、进程树、造数引擎、CI 路由、动作调度与预览原语） | 新增或扩展验证原子与业务造数主题时 |
| [cmd/run-actions/](cmd/run-actions/README.md) | 跨平台读取 `eucli-run.json` 顺序或有界并行编排薄封装动作 | 本地或云端 CI 触发组合验证入口时 |
| [cmd/ci-route/](cmd/ci-route/README.md) | 将重型验证默认路由到云端 CI（结束后自动归档日志）并保留离线本地兜底 | 触发 `verify-all` / `verify-instances` 时 |
| [cmd/ci-logs/](cmd/ci-logs/README.md) | 云端测试与发版运行日志本机 100 次滚动归档工具（`ci-logs-sync`） | 增量补拉最近 100 次云端日志与汇总索引用于定期复盘时 |
| [cmd/eucli-testdata/](cmd/eucli-testdata/README.md) | **推荐日常开发与排障使用**：测试数据即代码命令行工具（`list` / `generate` / `clean`） | 日常开发、联调、压测与复现缺陷外部目录注入隔离数据时 |
| [cmd/verify-doc-check/](cmd/verify-doc-check/README.md) | `edm` 严格一跳文档体检原子与双项负向反证 | 验证文档树零死链与一跳直达时 |
| [cmd/verify-secret-scan/](cmd/verify-secret-scan/README.md) | `gitleaks` 三模式脱敏密钥扫描原子与陷阱反证 | 验证工作区、暂存区与全历史零凭据泄露时 |
| [cmd/verify-static-lint/](cmd/verify-static-lint/README.md) | `gofmt` + `go vet` + `golangci-lint` 静态代码检查原子 | 验证 `.dev-tools` Go 代码编译、类型与广义 Lint 基线时 |
| [cmd/verify-ssot/](cmd/verify-ssot/README.md) | 跨清单版本一致性通用基线与单一事实源按仓定制引导原子 | 校验多清单版本单一事实源并核查跨边界一致性时 |
| [cmd/verify-lint-baseline/](cmd/verify-lint-baseline/README.md) | 递归多栈（Rust/TS/Python）严格 Lint 配置基线（`LINT-09/10/11`）与定制引导原子 | 核对 Rust Workspace Clippy 严格基线与多子包扩展覆盖时 |
| [cmd/verify-timeout-baseline/](cmd/verify-timeout-baseline/README.md) | 全仓 Go 与 JS/TS 一刀切硬编码超时基线（`AP-01`）与定制引导原子 | 拦截裸写硬编码超时字面量并核查跨语言超时与活性管理时 |
| [cmd/verify-test-system/](cmd/verify-test-system/README.md) | 测试与治理体系合规元自检原子（含 `CI-01`/`CI-02` 与 `SIZE-01`） | 校验仓库测试体系自身是否遵守全部硬规范时 |
| [cmd/verify-isolation/](cmd/verify-isolation/README.md) | 自隔离会话、并发、锁/端口冲突与进程树清零验收原子 | 校验隔离底座与零污染承诺时 |
| [cmd/verify-testdata/](cmd/verify-testdata/README.md) | 造数目录与确定性/增量/守卫/回收验收及模板基线定制引导原子（含 `--static` 快检与 `--json`） | 校验测试数据生成器契约并在快检/全检中提醒接入真实业务造数主题时 |
| [cmd/verify-repro-build/](cmd/verify-repro-build/README.md) | 双目录独立缓存逐字节 SHA-256 可复现构建验收原子 | 校验构建参数可复现性与工作区零污染时 |
| [cmd/verify-benchmark/](cmd/verify-benchmark/README.md) | 预热多轮中位数/P95 与基线回归性能验收原子 | 验证绝对耗时上限或防止性能静默退化时 |

## 按仓定制占位入口（已按本仓形态裁剪）

仅保留与 Rust 守护进程 + CLI 场景直接相关的 6 颗入口（已移除不适用的前端、视觉令牌、扩展安装与命令策略引擎占位），经 `verify-placeholders` 接入 `verify-instances-local`：

| 占位入口 | 对应场景 |
| --- | --- |
| [cmd/verify-functional/](cmd/verify-functional/README.md) | 功能正确性验证 |
| [cmd/verify-service-auth/](cmd/verify-service-auth/README.md) | `pueued` 守护进程启动与鉴权访问隔离 |
| [cmd/verify-data-migration/](cmd/verify-data-migration/README.md) | 状态快照、配置与日志跨版本兼容与故障恢复安全 |
| [cmd/verify-subprocess-safety/](cmd/verify-subprocess-safety/README.md) | 子进程限流与进程树安全终止 |
| [cmd/verify-build-cache/](cmd/verify-build-cache/README.md) | 云端 Rust/Go 构建缓存配置与同仓互通 |
| [cmd/verify-path-centralization/](cmd/verify-path-centralization/README.md) | 配置、运行态与日志路径函数化归口（去硬拼接） |

## 自测

```text
go -C .dev-tools test -count=1 ./...
```

<!-- edm-dep: .dev-tools/adapter.toml @ cd2ec2487981 -->
