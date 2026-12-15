# marketInfo

## 用途

Windows 桌面悬浮窗「市场速览」：金十快讯 + 指数 / 期货 / 贵金属行情。

## 技术栈

- Electron 33 + Node（koffi 调 Win32），electron-builder 打包

## 位置

- 本机：`D:\workspace\myspace\marketInfo`

## 运行

- `npm install`
- `npm start`（打包 `npm run dist`）

## 关键约定

- README 详尽（吸附、迷你 / 任务栏模式、点击穿透、打包避坑），改动前先读。
- `.opencode/` 已加入 `.gitignore`（wall token 不入库）。

## 当前状态（2026-12-15）

- 已修复开机自启不显示界面：自启不再隐藏，启动时按设置校准登录项（旧注册值自动失效）。
- 已重新打包并覆盖安装到 `D:\soft\marketinfo`；登录项已自动校准为 `D:\soft\marketinfo\MarketInfo.exe`（无 `--hidden`），任务栏条显示、行情刷新正常。
- git 仓库，末次提交 2026-11-05；`AGENTS.md`、`CHANGELOG.md` 未跟踪。

## 下一步 / 未决

- 代码改动（`electron/main.js`）与 `CHANGELOG.md`、`AGENTS.md` 尚未提交，待确认后提交。
