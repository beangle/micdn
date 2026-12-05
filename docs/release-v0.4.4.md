# Micdn v0.4.4 Release Notes

**发布日期：** 2026-12-05
**对比基线：** [v0.4.3](https://github.com/beangle/micdn/compare/v0.4.3...v0.4.4)

---

## 概要

v0.4.4 是一个 XML 解析与序列化修复版本，并补齐静态资源目录的清理语义。`dxml` 默认不会替换
XML 实体，v0.4.3 直接把解析器返回的原始属性值用于配置，导致含 `&`、`<`、`>` 等字符的 bucket
key、token、URL 和路径与配置文件中的真实值不一致。

最直接的影响是 EMS Portal 应用文件下载：`micdn.xml` 中的 bucket key 含 `&amp;`、`&lt;`、`&gt;`
时，EMS 使用真实 key 生成 `?token=&t=`，micdn 却使用转义后的字面值校验，最终返回 401。

## 修复

### 配置属性实体解码

所有通过 `getAttrs` 读取的 XML 属性现在统一调用 `decodeXML`，覆盖：

- `&amp;`、`&lt;`、`&gt;`、`&quot;`、`&apos;`
- 十进制字符引用，如 `&#38;`
- 十六进制字符引用，如 `&#x3C;`

修复范围不只 bucket key，也包括 `<auth>` 的 publish/download key、上游 token、remote URL、
本地路径和其他 `<micdn>` 配置属性。

### Maven metadata 与 POM 文本节点

Maven `maven-metadata.xml` 和 `pom.xml` 的文本读取改用统一 `elementText`：

- 普通文本节点按 XML 规则解码实体；
- CDATA 保持原文，不做实体解码；
- `groupId`、`artifactId`、`version`、快照文件名等字段读取口径一致。

### 配置序列化

`toXml` 现在对所有属性值进行 XML 转义，不再只处理 bucket key。属性中的制表符、换行和回车分别写成
`&#9;`、`&#10;`、`&#13;`，避免 XML 属性空白归一化改变原值。`/admin/config.xml` 输出与配置文件
写回均可正确往返。

### 清理已移除的静态 bundle

`resolve`、全量 `deploy static`（省略 bundle 名）以及服务启动 / reload 时，会扫描
`<static base>` 的顶层项目，删除当前配置中不存在的 bundle：

- 普通 bundle 目录递归删除；`<dir>` bundle 只删除部署目录中的符号链接，不触碰源目录；
- 非目录、非符号链接的顶层文件保留并输出告警；
- `<static>` 为空时同样执行清理，移除全部已部署 bundle。

运行时只服务当前配置声明的 bundle。非 `<dir>` bundle 必须命中部署期索引，即使旧目录被外部重新
放回 `asset.base`，未配置路径也不会再按文件系统兜底返回，而是直接 404。

## 影响与兼容性

- 无配置格式变更，无 CLI 参数变更，无破坏性变更。
- 不需要轮换下载 key，也不需要修改 EMS 的 `conf.properties`。
- 升级后原有 `micdn.xml` 可继续使用；含特殊字符的属性会被正确解释。
- 使用含 `&` 的远端 URL、含特殊字符的本地路径或 token 的部署也会一并恢复正常。
- 从配置移除 bundle 后无需手工清理 `asset.base`；需要彻底重建时仍可执行 `clean --yes`。

## 升级

1. 安装 0.4.4 二进制或系统包；
2. 校验配置：

   ```sh
   micdn -f /etc/micdn/micdn.xml --check
   ```

3. 重启 micdn：

   ```sh
   sudo systemctl restart micdn
   ```

4. 确认版本与下载：

   ```sh
   micdn --version
   ```

然后从 EMS Portal 重新点击应用文件下载，确认 token 校验返回正常文件而不是 401。

## 测试

```text
dub test --compiler=ldc2：235 passed, 0 failed
dub build --build=release-nobounds --compiler=ldc2：成功
```

测试覆盖全部五种预定义 XML 实体、十进制/十六进制字符引用、CDATA、URL 查询参数以及属性空白字符
往返，并覆盖废弃 bundle 清理、`<dir>` 源目录保留、非 bundle 文件保留与未配置路径拒绝访问。

> 安装包与容器镜像版本从 git tag 推导；发布 0.4.4 前需创建并推送 `v0.4.4` tag。
