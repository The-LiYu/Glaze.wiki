# 快速开始

## 下载与安装

1. 从 [GitHub Releases](https://github.com/The-LiYu/Glaze/releases/latest) 下载适合 Windows 架构的 ZIP（x64、x86 或 ARM64）。
2. 解压到当前 Windows 用户有写入权限的目录。不要放在 `Program Files` 等受保护目录中。
3. 运行 `Glaze.exe`。配置、缓存和启动器日志默认保存在 exe 同级目录；游戏文件默认保存在 `.minecraft\`。

Glaze 不会自动更新。升级时先退出程序，再用新版本替换 `Glaze.exe`；不要删除 `config.json`、游戏目录或存档。

## 登录与安装游戏

1. 在账号面板添加 Microsoft 账号。授权会在浏览器打开的 Microsoft 页面完成，Glaze 不会索取账号密码。
2. 在线游玩需要该账号拥有 Minecraft: Java Edition。启动器会通过 Minecraft Services 校验档案；未拥有游戏的账号无法继续在线启动。
3. 选择 Minecraft 版本并安装。缺少匹配的 Java 运行时时，启动器会尝试自动下载。
4. 安装完成后选择实例并启动。

也可以使用本地离线档案或自定义 Yggdrasil 认证服务器。这些方式不会创建 Microsoft 或 Minecraft Services 会话，也不代表游戏所有权校验被绕过。

## CurseForge 资源

Modrinth 可以直接使用。使用 CurseForge 时，需要在设置页填写自己的 CurseForge API Key。Key 保存在本机 `config.json`，客户端直接将它发送给 CurseForge 官方 API，不会嵌入程序。

## 数据目录

默认情况下，便携版会将以下数据放在 `Glaze.exe` 同级目录：

| 路径 | 内容 |
| --- | --- |
| `config.json` | 设置与本地账号令牌 |
| `cache\` | 下载、版本清单与图标缓存 |
| `logs\` | 启动器日志 |
| `skins\` | 本地皮肤图片 |
| `.minecraft\` | 游戏目录、实例、库、资源与 Java 运行时 |

游戏目录和缓存目录可在设置中调整。更改位置前，请确认目标磁盘有足够空间和写入权限。
