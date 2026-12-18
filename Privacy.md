# 隐私与数据

## 数据处理摘要

Glaze 是本地桌面程序，没有开发者运营的账号服务器或转发服务，不包含遥测、广告、分析或第三方崩溃上报。功能请求由客户端直接发往相应服务。

## 本地保存的数据

账号信息、令牌、设置及可选 CurseForge API Key 保存在 exe 同级的 `config.json`。该文件以明文保存，并仅受当前操作系统用户账户保护。不要将它复制到共享或不可信位置，也不要上传到 Issue。

启动器日志和游戏输出保存在本机。`logs\latest-command.txt` 会对启动命令中的部分认证参数脱敏；旧版本生成的日志仍可能包含敏感内容，升级后如有疑虑请删除旧日志。

## 网络连接

根据所用功能，启动器会连接 Microsoft、Xbox Live、Minecraft Services、Minecraft / 加载器下载源、Modrinth、CurseForge 和 MC 百科等服务。只有使用 Yggdrasil 登录时，才会连接用户配置的认证服务器。切换镜像后，下载请求也会发往所选镜像。

CurseForge API Key 仅在使用 CurseForge 功能时发送至 CurseForge 官方 API。第三方服务会按各自政策处理请求，并可能看到用户 IP 地址。

## 删除数据与撤销授权

- 删除 `config.json` 会移除保存的账号和设置。
- 删除配置的游戏目录会移除安装文件及其中的游戏数据。
- 缓存和日志目录可按需单独删除；删除前请先退出启动器。
- Microsoft 授权可在 Microsoft 账号的隐私设置中撤销。

详情请阅读仓库中的[完整隐私说明](https://github.com/The-LiYu/Glaze/blob/main/PRIVACY.md)。
