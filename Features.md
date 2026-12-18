# 功能指南

## 版本与实例

- 从 Mojang 官方版本清单选择正式版、预览版、愚人节版或全部版本。
- 同一 Minecraft 版本可以安装成多个不同名称的实例。
- 实例设置中可以重命名或修复安装。
- 版本隔离默认开启，模组、存档、资源包和光影等内容保存在各自实例目录中。

## 加载器

支持 Fabric、Quilt、Forge 和 NeoForge。Fabric / Quilt 依赖由启动器直接获取；Forge / NeoForge 使用对应的官方安装器。安装加载器前，启动器会准备所需的原版基础文件。

## Java 与启动选项

启动器会检测现有 Java 运行时；需要时可下载匹配版本。内存可自动分配或手动设置，也可以配置 JVM 参数、窗口分辨率和实例隔离选项。旧版 Minecraft（例如 1.7.10）也在支持范围内。

## 资源与整合包

- 资源页可搜索和下载模组、资源包、光影、数据包与整合包。
- Modrinth 直接使用 v2 API；CurseForge 直接使用官方 API，并要求用户提供自己的 Key。
- `.mrpack` 和 CurseForge 导出格式的整合包可以导入为新实例。
- 可从设置中选择下载源；下载文件会按官方清单进行校验（适用时）。

## 账号与皮肤

Microsoft 账号通过设备码流程授权。启动器还提供本地离线档案和可选 Yggdrasil 登录。皮肤页支持预览账号皮肤，也可以载入本地 PNG。

## 详细信息

功能和版本状态可能随发布版本变化；以[仓库 README](https://github.com/The-LiYu/Glaze#readme)和 [GitHub Releases](https://github.com/The-LiYu/Glaze/releases) 为准。
