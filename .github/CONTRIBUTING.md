# 为 MarksVault 做贡献

感谢你愿意为 MarksVault 做贡献。本文说明开发环境、分支、提交、PR 与测试的约定。

## 开发环境

- Node.js `^20.19.0 || >=22.12.0`（见 `package.json` engines）
- 安装依赖：`npm ci`（首次克隆也可用 `npm install`）
- 本地开发：`npm run dev`（Chrome；Firefox 用 `npm run dev:firefox`，Edge 用 `npm run dev:edge`）
- 构建：`npm run build`（三端 `npm run build:all`，打包 `npm run zip:all`）
- 类型检查：`npm run typecheck`
- 检查：`npm run lint`
- 测试：`npm test`

## 分支规范（GitHub Flow）

- `main` 永远保持可发布状态。
- 所有改动从最新的 `main` 切短分支，命名：`feat/<主题>`、`fix/<主题>`、`docs/<主题>`、`chore/<主题>`，小写、连字符分隔。
- 一个分支只做一件事，不把重构混进功能分支。
- 通过 Pull Request 合回 `main`，不直接推送 `main`。

## 提交规范（Conventional Commits 1.0.0）

遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)：

```
<type>[可选 scope]: <description>
```

常用 type：`feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`。

示例：

- `feat(task): 补齐事件触发条件配置`
- `fix(backup): 提高恢复树节点上限`
- `docs(readme): 补全权限清单`
- `chore(release): 升级版本到 1.6.1`

破坏性变更在 type/scope 后加 `!`，或在页脚写 `BREAKING CHANGE: <说明>`。

## Pull Request

- 大改动（新功能、架构调整、新依赖、新权限）先开 Issue 讨论方案；小修复可直接开 PR。
- 一个 PR 只做一件事，关联相关 Issue（如 `Closes #123`）。
- 填完整 PR 模板：改了什么、怎么测的。
- CI 必须绿了再请求 review。
- 界面改动附截图；涉及权限变更时在 PR 中说明用途。

## Issue

- Bug 用 Bug 报告模板，写清复现步骤、浏览器、扩展版本与同步目标。
- 功能建议用功能建议模板，写清使用场景。
- 使用问题先查 README 与 `docs/`。

## 行为准则

本项目遵循 [Contributor Covenant](CODE_OF_CONDUCT.md)。
