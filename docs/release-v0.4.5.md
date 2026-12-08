# Micdn v0.4.5 Release Notes

**发布日期：** 2026-12-08
**对比基线：** [v0.4.4](https://github.com/beangle/micdn/compare/v0.4.4...v0.4.5)

---

## 概要

v0.4.5 是一个部署稳定性修复版本：npm 部署不再把本地缓存的 dist-tag 当作最终答案，www 文档部署失败
也不再导致服务启动失败。无配置格式变更，无 API 变更，无破坏性变更。

## npm 部署刷新 dist-tag

配置里用 dist-tag 指定 npm 包时（如 `@xurp/manual@dev`），部署目录名保持不变，但内容应跟随上游当前
tag。此前 `resolve`、`deploy www|static` 和启动时的部署会优先读取本地 packument；如果本地已经有该
tag，就不会回源确认，tag 移动后可能一直部署旧版本。

现在部署路径会在解析 dist-tag 前按 tag 所属上游刷新 packument：

- 开发版 tag 还会重新下载同名 tgz，以覆盖“同一版本号被重新发布”的情况；
- 下载内容与本地一致时保留原文件，mtime 不变，已有 `manifest.json` 快路径仍可命中；
- 内容变化时替换本地 tgz，后续解压部署得到新内容；
- 上游不可达或刷新失败时回退本地缓存，不因一次网络故障阻断已有部署；
- 配置里写具体版本（如 `0.0.4-dev.2`）时按不可变处理，不回源刷新。

该调整只作用于部署路径。`/npm` 的普通读取和缓存策略不变。

## www 部署失败降级

启动时每个 `<doc>` 都会尝试部署。此前任意一个 doc 部署失败都会让整个 `WwwRepo.build` 抛错，导致
micdn 无法启动；如果失败发生在已有部署之后，旧内容虽然还在磁盘上，服务也无法继续提供。

现在启动路径按 doc 隔离部署失败：

- 部署失败的 doc 记录告警后仍会挂载；磁盘上已有内容继续对外服务；
- doc 没有任何已部署内容时，请求该路径返回 404，而不是让进程退出；
- 文档目录不存在或无法建立文件索引时跳过该 doc 的索引并告警；
- auto-deploy 重建索引失败时保留旧索引；
- 显式执行 `micdn deploy www <doc>` 仍返回失败状态，不掩盖运维命令的错误。

## 影响与兼容性

- 无配置格式、CLI 参数或 HTTP 接口变更。
- 不需要轮换 publish/download key，也不需要修改 EMS 配置。
- 原有 `micdn.xml` 可直接使用；升级并重启后生效。
- 升级后启动时的部署会重新确认 dist-tag；上游暂时不可达时继续使用本地内容。
- 不再需要为了刷新开发版文档而手工删除 npm 缓存或部署目录。

## 升级

1. 安装 0.4.5 二进制或系统包；
2. 校验配置：

   ```sh
   micdn -f /etc/micdn/micdn.xml --check
   ```

3. 重启 micdn：

   ```sh
   sudo systemctl restart micdn
   ```

4. 确认版本：

   ```sh
   micdn --version
   ```

如果启动日志出现 `www doc ... is mounted without a fresh deploy`，说明该 doc 本次部署失败；
已有内容会继续服务，可在上游恢复后重试部署。

## 测试

```text
dub test --compiler=ldc2：239 passed, 0 failed
dub build --build=release-nobounds --compiler=ldc2：成功
target/micdn --version：Micdn 0.4.5
```

测试覆盖 dist-tag 移动后的重新解析、同版本开发包被覆盖重发、上游不可达时回退本地缓存，以及
www 部署失败时保留旧内容、无旧内容时返回 404、启动不中断。

> 安装包与容器镜像版本从 git tag 推导；发布 0.4.5 前需创建并推送 `v0.4.5` tag。
