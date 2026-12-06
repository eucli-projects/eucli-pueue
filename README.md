# eucli-pueue

基于开源项目 [Nukesor/pueue](https://github.com/Nukesor/pueue) 维护的命令行后台任务队列守护进程（`pueued`）与客户端（`pueue`），使用 Rust Workspace（`pueue` + `pueue_lib`）构建。

**职责与边界**
- 负责：脱离终端会话的后台命令队列调度、并发分组、任务依赖、定时执行与进程交互；在保留上游核心能力的基础上提供多分支隔离运行配置。
- 边界说明：本仓库作为我方维护的 Fork，具体相对上游的改动范围见 [docs/fork.md](docs/fork.md)；完整命令用法以 `pueue --help` / `pueued --help` 为准。

## 导航

| 文档 | 干嘛的 | 什么时候必读 |
| --- | --- | --- |
| [文档总索引](docs/README.md) | 本 Fork 改动说明、本地构建测试、上游架构与交叉编译文档入口 | 首次接手、开发编译、了解架构或比对上游差异时 |
| [启动配置 (`launch/`)](launch/README.md) | 同机多分支隔离运行配置（`pueue.example.yml` / `pueue.local.yml`） | 本机多分支或同时运行多份 `pueued` 实例时 |
| [开发工具 (`.dev-tools/`)](.dev-tools/README.md) | 仓内分支适配器配置说明 | 调整开分支自动生成规则时 |
| [`pueue/` 子包](pueue/README.md) | `pueue` / `pueued` 二进制包内部模块边界说明 | 改动 CLI 或守护进程源码前 |
| [`pueue_lib/` 子包](pueue_lib/README.md) | 守护进程与客户端共享的协议、状态与通信库说明 | 改动网络协议、任务状态模型或外部 Rust 接入时 |
