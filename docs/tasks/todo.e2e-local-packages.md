# TODO：Playwright e2e 测试全部使用本地打包的依赖

## 变更记录

| 时间 | 变更原因 | commit id |
| --- | --- | --- |

记录日期：2026-11-27。状态：待实现。

## 背景

目前 `packages/coco-cli/e2e/_helper/playwright-global-setup.js` 已经将以下 5 个包都执行了 `pnpm pack` 生成本地 `.tgz`：

- `coco-cli` (`@cocojs/cli`)
- `coco-mvc` (`@cocojs/mvc`)
- `coco-compiler` (`@cocojs/compiler`)
- `coco-bundle-webpack` (`@cocojs/bundle-webpack`)
- `coco-bundle-rollup` (`@cocojs/bundle-rollup`)

但在 `packages/coco-cli/e2e/_helper/util.ts` 和 `exec-test.ts` 中，仅将 `@cocojs/cli` 和 `@cocojs/mvc` 的本地 `.tgz` 安装到了 e2e 夹具项目（`router`、`reactive`、`lib`）中。
由于 `@cocojs/cli` 在 `pnpm pack` 时会将 `"workspace:*"` 替换为具体版本号，e2e 子项目在 `pnpm install` 时会从 npm 远程仓库拉取已发布版本的 `@cocojs/bundle-webpack`、`@cocojs/bundle-rollup` 以及它们依赖的 `@cocojs/compiler`。

这会导致当本地修改了 `coco-compiler`、`coco-bundle-webpack` 或 `coco-bundle-rollup` 但尚未发布到 npm 时，`pnpm run playwright` 实际运行的是 npm 上的旧版打包器与编译器，无法在发版前真实反映本地工具链代码的行为。

## 待办与处理边界

- [ ] 在 e2e 夹具项目（`router`、`reactive`、`lib`）安装依赖时，确保 `@cocojs/bundle-webpack`、`@cocojs/bundle-rollup`、`@cocojs/compiler` 也解析到本地 `pnpm pack` 生成的 `.tgz` 包（例如通过 `pnpm-workspace.yaml` 的 `overrides` 或测试辅助脚本动态关联）。
- [ ] 确保各包版本号升级后，e2e 依赖关联逻辑无需人工逐个修改写死的版本号文件名。
- [ ] 验证在未发布新版本到 npm 的情况下，修改本地 `coco-compiler` / `coco-bundle-webpack` / `coco-bundle-rollup` 后运行 `pnpm run playwright` 能够直接使用本地最新产物。
