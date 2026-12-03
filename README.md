# 训录 · Xunlu Workout Logger

练完一组，在触屏滚轮上确认重量和次数。训录根据本次训练记录给出下次的负荷目标，并在状态下滑时提醒减载。

移动端界面使用 Vue 3 和 uni-app。训练会话与负荷建议分别由两个 TypeScript 包处理，App 端通过 SQLite 保存训练进度，重开后可以继续记录。

[![CI](https://github.com/huoshanhui1230/xunlu-workout-logger/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/huoshanhui1230/xunlu-workout-logger/actions/workflows/ci.yml)

## 目录

| 路径 | 内容 |
| --- | --- |
| `packages/engine` | 建议引擎：组间提示、训练后下次目标、状态与减载提醒。纯 TypeScript，不依赖界面和平台 |
| `packages/session` | 训练过程逻辑：计时、滚轮预填、撤销窗口、状态机、恢复。同样是纯 TypeScript |
| `packages/tokens` | 设计变量：颜色（浅色 / 深色）、间距、圆角、字号 |
| `apps/mobile` | uni-app 工程（iOS 先行）。独立的 npm 项目，见 `apps/mobile/README.md` |
| `docs/engine-spec.md` | 引擎规则说明 |
| `docs/design-tokens.md` | 设计变量说明 |
| `docs/ios-真机调试.md` | Windows 上用 HBuilderX 把 App 装进 iPhone 的每一步 |

## 开发

需要 Node 22。

```
npm install
npm test
npm run typecheck
```

iOS 端自己装自己的依赖（uni-app 模板锁着旧版 Vite 和 TypeScript，不进根目录的 workspaces）：

```
cd apps/mobile
npm install
npm run dev:h5     # 浏览器预览
```

## 安全说明

训录给出的是训练参考，不构成医疗建议。训练中出现疼痛或不适，请立即停止。
