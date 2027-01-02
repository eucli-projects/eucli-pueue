# eucli-pueue

基于开源项目 [Nukesor/pueue](https://github.com/Nukesor/pueue) 维护的命令行后台任务队列守护进程（`pueued`）与客户端（`pueue`），使用 Rust Workspace（`pueue` + `pueue_lib`）构建，并叠加 `eucli-repo-base` 与 `eucli-test-base` 统一治理底座。

**职责与边界**
- 负责：脱离终端会话的后台命令队列调度、并发分组、任务依赖、定时执行与进程交互；在保留上游核心能力的基础上提供多分支隔离运行配置与跨栈验证治理底座。
- 边界说明：本仓库作为我方维护的 Fork，具体相对上游的改动范围见 [docs/fork.md](docs/fork.md)；完整命令用法以 `pueue --help` / `pueued --help` 为准。

## 场景速查

- **快速本地自检**：执行 `go -C .dev-tools run ./cmd/run-actions --root .. verify-fast`（覆盖 Rust 格式/Clippy/单测与全套治理门禁）。
- **离线全量验收**：执行 `go -C .dev-tools run ./cmd/run-actions --root .. verify-all-local`（或通过 `verify-all` 经 `ci-route` 自动接管/触发云端 CI 并在结束后自动归档当次运行日志）。
- **同步云端日志档案**：执行 `go -C .dev-tools run ./cmd/ci-logs --root ..`（或动作 `ci-logs-sync`），增量拉取最近 100 次云端测试与发版完整日志及耗时索引（多分支空间落外层 `runtime/ci-logs/`，单仓落 `.ci-logs/`，自带局部忽略绝不入库）。
- **编译与全量 Rust 测试**：见 [eucli-run.json](eucli-run.json) 与 [docs/development.md](docs/development.md)。

## 完整总目录

### 一、项目文档与子包

| 文档 | 干嘛的 | 什么时候必读 |
| --- | --- | --- |
| [本 Fork 改动说明](docs/fork.md) | 明确列出本仓库相对上游 `Nukesor/pueue` 的新增与清理范围 | 评估改动边界或准备挑拣合并上游更新前 |
| [构建与测试](docs/development.md) | Rust Workspace 编译、测试、统一验证入口与隔离配置启动命令 | 本地编译、调试或验证代码改动时 |
| [架构指南（上游）](docs/architecture.md) | `pueued` 守护进程主循环、消息处理、进程管理与共享状态设计 | 深入修改调度核心或理解上游架构前 |
| [交叉编译（上游）](docs/cross-compilation.md) | 使用 `cross` 进行跨平台构建与测试的参考步骤 | 需要交叉编译非本机架构产物时 |
| [启动配置 (`launch/`)](launch/README.md) | 同机多分支隔离运行配置（`pueue.example.yml` / `pueue.local.yml`） | 本机多分支或同时运行多份 `pueued` 实例时 |
| [`pueue/` 子包](pueue/README.md) | `pueue` / `pueued` 二进制包内部模块边界说明 | 改动 CLI 或守护进程源码前 |
| [`pueue_lib/` 子包](pueue_lib/README.md) | 守护进程与客户端共享的协议、状态与通信库说明 | 改动网络协议、任务状态模型或外部 Rust 接入时 |

### 二、底座支撑与编排工具（[开发工具总索引](.dev-tools/README.md)）

| 模块 / 工具 | 干嘛的 | 什么时候翻阅 |
| --- | --- | --- |
| [共享支撑底座 (`common/`)](.dev-tools/common/README.md) | 零依赖公共支撑：自隔离会话、进程树回收、哨兵目录、零污染守卫、造数引擎与 CI 路由 | 扩展新验证原子、接入业务造数主题或编写隔离实机工具时 |
| [跨平台动作执行器 (`run-actions`)](.dev-tools/cmd/run-actions/README.md) | 读取 `eucli-run.json` 顺序或有界并行编排薄封装动作，防循环依赖并跨平台透传退出码 | 维护组合验证入口或排查动作调度时 |
| [云端 CI 路由器 (`ci-route`)](.dev-tools/cmd/ci-route/README.md) | 将 `verify-all` / `verify-instances` 默认路由到 GitHub Actions 云端 CI（跑完自动归档日志）并保留 `*-local` 兜底 | 调整云端验证路由、排查未推送拦截或离线兜底时 |
| [云端日志滚动档案 (`ci-logs`)](.dev-tools/cmd/ci-logs/README.md) | 增量拉取最近 100 次云端测试与发版完整日志、作业耗时与汇总索引，自适应单仓/多分支空间落点并自带局部忽略 | 定期复盘云端耗时瓶颈、偶发抖动与历史失败根因时 |
| [测试数据生成器 (`eucli-testdata`)](.dev-tools/cmd/eucli-testdata/README.md) | **推荐日常开发与排障首选**：测试数据即代码（必备基底 + 主题原子 + 预设 + 冻结故障样本），外部目录注入与安全回收 | 日常开发、联调、压测、复现缺陷生成隔离数据或扩展业务主题时 |

### 三、独立验证原子（均可独立直调且自带负向反证）

| 验证原子 | 干嘛的 | 覆盖边界 |
| --- | --- | --- |
| [静态文档体检 (`verify-doc-check`)](.dev-tools/cmd/verify-doc-check/README.md) | 封装无状态 `edm` 执行严格文档与一跳直达门禁 | 死链、野文档、一跳深度超限、依赖锚点与临时目录双项负向反证 |
| [静态密钥扫描 (`verify-secret-scan`)](.dev-tools/cmd/verify-secret-scan/README.md) | 封装 `gitleaks` 执行工作区/暂存区/全量历史脱敏扫描 | `.gitleaks.toml` 官方规则继承校验与运行时合成陷阱负向反证 |
| [静态代码检查 (`verify-static-lint`)](.dev-tools/cmd/verify-static-lint/README.md) | 统一执行 `gofmt`、`go vet` 与 `golangci-lint`（含配置核验与串行锁保护） | `.dev-tools` Go 模块的编译/类型/广义 Lint 规则门禁 |
| [单一事实源基线 (`verify-ssot`)](.dev-tools/cmd/verify-ssot/README.md) | 通用基线 + 模板提示：核对现存根清单版本一致性并输出五类单一事实源核查方向 | 多清单版本漂移/畸形清单拦截与 `template_baseline` 定制引导 |
| [多栈 Lint 配置基线 (`verify-lint-baseline`)](.dev-tools/cmd/verify-lint-baseline/README.md) | 通用基线 + 模板提示：递归核对 Rust Workspace Clippy 严格基线（`LINT-09`） | `Cargo.toml` 与成员包 `lints.workspace = true` 严格配置拦截 |
| [硬编码超时反模式基线 (`verify-timeout-baseline`)](.dev-tools/cmd/verify-timeout-baseline/README.md) | 通用基线 + 模板提示：全仓扫描非测试 Go 与 JS/TS 裸写硬编码超时（`AP-01`） | Go/JS/TS 硬编码超时拦截与 Rust 超时活性管理定制引导 |
| [测试体系元自检 (`verify-test-system`)](.dev-tools/cmd/verify-test-system/README.md) | 校验仓库测试与治理体系自身是否遵守全部技术栈无关硬性规范 | 导入与同级隔离、原子独立性、配置文件、CI 规则（`CI-01`/`CI-02`）、单文件上限（`SIZE-01`）与洁净度 |
| [隔离与进程树自检 (`verify-isolation`)](.dev-tools/cmd/verify-isolation/README.md) | 以真实独立探针二进制验证多实例隔离与零污染契约 | 并发端口/数据隔离、锁与端口冲突拒绝、孙进程清零与零污染 |
| [测试数据基线与端到端验收 (`verify-testdata`)](.dev-tools/cmd/verify-testdata/README.md) | 通用基线 + 模板提示：校验 `eucli-testdata` 目录与全生命周期确定性契约，并提醒日常推荐用法及按仓接入业务主题 | `--static` 快速目录核验与模板提示接入 `verify-static`，全套确定性/防重追加/路径守卫/安全回收与零污染黑盒验收接入 `verify-instances-local` |
| [可复现构建验收 (`verify-repro-build`)](.dev-tools/cmd/verify-repro-build/README.md) | 双独立临时目录与独立缓存下核验产物逐字节一致 | Go 静态可复现编译、通用命令文件与归档逐项差异定位及零污染 |
| [性能基准验收 (`verify-benchmark`)](.dev-tools/cmd/verify-benchmark/README.md) | 预热加多轮采样的中位数/P95 性能门禁原子 | 内置自基准与外部命令基准、绝对阈值与基线回归双重门禁 |

### 四、按仓定制占位入口（本仓适用项）

| 占位入口 | 对应场景 | 处理方式 |
| --- | --- | --- |
| [功能正确性 (`verify-functional`)](.dev-tools/cmd/verify-functional/README.md) | 队列与任务调度业务逻辑契约、异常分支与回归测试 | 运行查看指引；就地补齐本仓实测后摘牌 |
| [服务启动与鉴权 (`verify-service-auth`)](.dev-tools/cmd/verify-service-auth/README.md) | `pueued` 常驻守护进程沙箱冷启动、TLS 与共享密钥鉴权隔离 | 运行查看指引；就地补齐本仓实测后摘牌 |
| [数据迁移与恢复 (`verify-data-migration`)](.dev-tools/cmd/verify-data-migration/README.md) | 状态快照、配置与日志跨版本兼容与故障恢复安全 | 运行查看指引；就地补齐本仓实测后摘牌 |
| [子进程安全与进程树 (`verify-subprocess-safety`)](.dev-tools/cmd/verify-subprocess-safety/README.md) | 任务子进程输出限流与超时/终止后整棵进程树清理 | 运行查看指引；就地补齐本仓实测后摘牌 |
| [云端构建缓存互通 (`verify-build-cache`)](.dev-tools/cmd/verify-build-cache/README.md) | 日常 CI 与发版流的 Cargo/Go 编译缓存互通核对 | 运行查看指引；就地固化缓存检查后摘牌 |
| [路径与文件名函数化归口 (`verify-path-centralization`)](.dev-tools/cmd/verify-path-centralization/README.md) | 配置、运行态、证书与日志路径统一函数派生（去硬拼接） | 运行查看指引；就地补齐路径收敛门禁后摘牌 |
