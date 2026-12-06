> 归属：[仓库总入口](../README.md)

# launch：本地隔离配置

让多个分支或本机上的多份 `pueued` / `pueue` 实例同时运行、互不冲突，同时保持上游 Rust 源码零改动。

## 文件

- `pueue.example.yml`：配置模板，进 git。`{{port.pueue}}` 为端口占位，开分支时由 eucli-cf 替换为本分支的专属端口。
- `pueue.local.yml`：本分支实际生效的隔离配置，不进 git。开分支时自动生成；手工使用时从模板复制一份，把 `{{port.pueue}}` 改成实际端口号。
- `.runtime/`：使用这份隔离配置运行时产生的数据、运行状态、PID、TLS 证书与共享密钥目录，不进 git。

## 开发用法

在仓库根目录启动守护进程与客户端时，用 `-c`（或环境变量 `PUEUE_CONFIG_PATH`）指向生成的配置文件即可：

```bash
pueued -c launch/pueue.local.yml
pueue -c launch/pueue.local.yml status
```

正式发版只打包二进制文件，不会包含 `launch/pueue.local.yml` 或 `launch/.runtime/`。

<!-- edm-dep: launch/pueue.example.yml @ cd2ec2487981 -->
