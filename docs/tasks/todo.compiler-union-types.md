# TODO：编译器对联合类型依赖的处理

## 变更记录

| 时间 | 变更原因 | commit id |
| --- | --- | --- |

状态：待下一个版本设计与实现。

## 背景

AOT 自动推导构造注入依赖时，`extractIdentifierFromType` 目前只能处理单一类型引用及部分可直接映射为 `undefined` 的类型。遇到 `Child | undefined` 等联合类型时无法提取依赖，`extractIdentifiersFromConstructor` 会放弃整个构造函数的自动依赖推导，运行时参数因此得到 `undefined`，也不会触发原本存在的循环依赖检查。

联合类型是常见写法，下一版本需要明确其注入语义，避免静默丢失依赖。

## 待办

- [ ] 明确 `T | undefined`、`T | null` 与可选构造参数的注入语义，以及它们是否都应按 `T` 推导依赖。
- [ ] 明确 `A | B` 等多类联合类型的处理方式；存在多个候选组件时不能任意选择，必要时要求显式指定依赖或 qualifier，并给出编译诊断。
- [ ] 显式指定构造注入参数时继续以显式配置为准，避免联合类型自动推导改变现有行为。
- [ ] 检查字段 `@autowired()` 和无参 `@component()` 方法返回类型的联合类型推导，保持各入口语义一致。
- [ ] 补充编译产物与容器运行时测试，覆盖依赖保留、循环依赖、显式配置及不支持的联合类型诊断。

## 实现入口与验证

- `packages/coco-compiler/src/util.ts`：调整 `extractIdentifierFromType` 和 `extractIdentifiersFromConstructor` 的类型拆解与失败策略。
- `packages/coco-compiler/src/aot-transformer.ts`：确认自动构造注入、字段注入和方法返回类型使用统一的联合类型规则。
- `packages/coco-compiler/test`：增加联合类型转换测试。
- `packages/coco-ioc-container/test`：增加联合类型依赖的运行时行为测试。

实现后运行 `pnpm run build:test`、`pnpm run test:tools` 和 `pnpm run test:coconut`。
