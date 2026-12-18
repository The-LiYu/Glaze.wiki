# 开发者指南

## 环境与构建

项目位于 `slint-app\`，Rust package 名为 `glaze-slint`。Windows 本地构建需要 Rust MSVC 工具链和 Windows SDK：

```powershell
cd slint-app
cargo build --release
```

产物位于 `slint-app\target\release\glaze-slint.exe`。启动器按 exe 所在目录推导数据目录；本地运行发布构建时，可将 exe 复制到仓库根目录后启动。

## 测试与检查

```powershell
cd slint-app
cargo test
cargo clippy --all-targets --release -- -D warnings
```

或从仓库根目录运行：

```powershell
powershell -NoProfile -File scripts\check.ps1
```

仓库没有统一执行全量 rustfmt；请避免对整个仓库运行格式化，以免产生无关的大量差异。

## 代码结构

| 路径 | 职责 |
| --- | --- |
| `slint-app\src\main.rs` | 启动流程、状态初始化和全局接线 |
| `slint-app\src\ui\` | 各页面的 Rust 回调绑定 |
| `slint-app\ui\app.slint` | Slint 窗口入口与页面组合 |
| `slint-app\ui\pages\` | 页面 UI |
| `slint-app\src\mc\` | Minecraft 版本、安装、启动、加载器和整合包逻辑 |
| `slint-app\src\net.rs` | 下载、镜像映射、进度与取消 |
| `slint-app\src\paths.rs` | 应用、游戏与缓存路径约定 |

启动顺序、UI 线程状态、后台任务事件和新增页面接线约定见仓库根目录的 [`CLAUDE.md`](https://github.com/The-LiYu/Glaze/blob/main/CLAUDE.md)。

## 运行时数据与调试

配置、缓存、日志和游戏数据通常位于 exe 同级目录。开发时可以用 `GLAZE_ROOT` 指定数据根目录，并用 `GLAZE_PAGE`、`GLAZE_UI` 等调试变量跳转页面或模拟操作；具体支持项以 `slint-app\src\main.rs` 为准。

## 发布

版本号以 `slint-app\Cargo.toml` 为准。发布包可通过仓库根目录的 `scripts\package-release.ps1` 生成；脚本不会覆盖已有的同版本产物。
