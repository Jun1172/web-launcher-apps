# WebLauncher Apps

WebLauncher 的业务应用源码仓库：只维护应用源码、资源和应用发布器。Launcher 运行时、桌面 UI、商店与 OTA 位于主仓库 [web-launcher](https://gitee.com/jun626/web-launcher)。

**核心约定：一个应用 = 一个目录 + 一个 `app.json`**，发布器递归扫描所有 `app.json`，不依赖固定分组数量。

## 目录结构

```text
web-launcher-apps/
├── apps/
│   ├── game/       # 小游戏
│   ├── general/    # 通用工具
│   └── ros/        # ROS2 工具
├── apps/README.md  # 应用接入详细指南
├── tools/          # wheels 重建、工具箱等开发工具
├── publish.py      # 应用发布器
└── config.json     # Repo 发布配置
```

## 分组一览

| 分组 | 内容 | 运行要求 |
|---|---|---|
| `game` | breakout、snake、tetris、sokoban 等小游戏 | Python 标准库或浏览器 |
| `general` | JSON、网络、TCP/UDP、MQTT、文件和进程工具 | 按应用声明的 `deps` 决定 |
| `ros` | ROS2 action / graph / monitor / param / service / topic 工具 | 目标机需配置 ROS2 |

共享模块：`apps/general/shared.py`、`apps/ros/shared_ros2.py`。发布器会分析 import，把应用实际引用的本地公共模块打进包里，安装后不依赖仓库兄弟目录。

## 创建应用

```text
apps/<group>/<id>/
├── app.json      # 必须：应用协议
├── app.py        # HTTP 应用读取 LAUNCHER_APP_PORT 环境变量
└── icon.svg      # 可选，也支持 PNG / WEBP / JPG
```

最小 `app.json`：

```json
{
  "id": "my-tool",
  "name": "我的工具",
  "version": "1.0.0",
  "icon": "🧰",
  "cmd": ["apps/general/my-tool/app.py"],
  "port": 8140,
  "group": "general",
  "deps": []
}
```

全字段说明见主仓库说明书中心《03-应用接入》或 [apps/README.md](apps/README.md)。

## 本地测试

把分组软链进 Launcher 的 `apps/` 目录后启动主仓库 Launcher：

```powershell
mklink /D <launcher目录>\apps\game <本仓库目录>\apps\game
cd C:\Users\jun\Desktop\web-launcher\web-launcher
python launcher.py
```

> 不要用整个 `apps/` 覆盖 Launcher 的 `apps/`，否则会覆盖系统应用。

## 发布命令速查

| 场景 | 命令 |
|---|---|
| 列出应用 | `python publish.py --list` |
| 发布单个应用 | `python publish.py apps/general/json-tool` |
| 试打包（不上传） | `python publish.py apps/game/breakout --dry-run` |
| 发布指定分组 | `python publish.py --group game` |
| 发布全部 | `python publish.py --all` |

发布器自动完成：打包代码与资源 → 收集 import 的公共模块 → 按 `deps` 处理 wheels → 按 `standalone` 打包 runtime → 上传并更新 Repo `index.json`。图标随包自动上传，无需单独操作。

Launcher / runtime / wheels 由主仓库发布：

```powershell
cd C:\Users\jun\Desktop\web-launcher\web-launcher
python publish.py --launcher --changelog "更新说明"
```

## 应用开发约定

- HTTP 应用必须读取 `LAUNCHER_APP_PORT`，不能硬编码端口；服务监听 `APP_HOST` 以支持手机/局域网访问。
- `deps` 只声明第三方 Python 包（如 `numpy`、`scipy`、`psutil`）。
- ROS2 应用需在配置好 ROS2 的终端中运行和测试；C/C++ 应用发布二进制，并在 App README 写清构建方式。

## License

MIT
