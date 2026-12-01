# TODO：自身注入在编译阶段报错

## 变更记录

| 时间 | 变更原因 | commit id |
| --- | --- | --- |

记录日期：2026-11-04。状态：待实现。

## 背景

目前 Coconut compiler 会将构造参数的自身类型转换为 `@constructorInject([Self])`，将字段的自身类型转换为 `@autowired(Self)`。后续 Babel 装饰器转换可能在类尚未完成赋值时读取自身，导致装饰器实际收到 `undefined`，运行时自注入检查因此无法触发。

已确认：对于编译期能够明确识别的直接自身注入，应直接报错并阻止编译，避免静默注入 `undefined`。

## 待办与处理边界

- [ ] 自动推导构造函数依赖时，发现参数直接引用所属类，给出编译错误。
- [ ] 自动推导 `@autowired()` 字段依赖时，发现字段类型直接引用所属类，给出编译错误。
- [ ] 检查显式指定的自身引用，例如 `@autowired(Self)`、`@constructorInject([Self])`。
- [ ] 显式指定依赖时，以实际注入参数为准；例如 `@autowired(Other) self: Self` 不得仅因字段类型为自身而误报。显式构造注入同理。
- [ ] 诊断包含文件、行列、所属类，以及具体字段或构造参数，使用明确的错误信息而非警告。
- [ ] 保留运行时自注入与循环依赖检查：父类、qualifier、配置等解析后才指向自身的情况，仍由容器判断。

错误信息示例：

```text
Button.button 不能通过 @autowired 注入所属类 Button。
Button 构造参数 self 不能注入所属类 Button。
```

## 实现与验证入口

- `packages/coco-compiler/src/autowired-decorator.ts`：已有相关 TODO，需要传入所属类信息。
- `packages/coco-compiler/src/constructor-inject-decorator.ts`：构造参数推导及显式装饰器检查。
- `packages/coco-compiler/src/transformer.ts`：类上下文与诊断接入。
- `packages/coco-compiler/test/autowired.test.js`、`constructor-inject.test.js`：将当前接受自身引用的用例改为编译失败，并覆盖显式指定其他依赖不误报。
- 检查依赖此行为的容器测试和设计文档，同步调整当前预期为“自身引用转换后得到 undefined”的场景；按测试所经过的编译链区分编译错误与运行时兜底。
- 验证完整编译链能够向调用方报告错误并使构建失败，而非只检查转换后的文本。

实现后运行 `pnpm run build:test` 和 `pnpm run test:tools`；若调整容器行为或测试，再运行 `pnpm run test:coconut`。
