# 继承链上的 `@autowired` 字段查询方案与实施记录

## 变更记录

| 时间 | 变更原因 | commit id |
| --- | --- | --- |

## 目标与边界

当 `getComponent(Parent)` 最终选择 `Child extends Parent` 时，对 `Child` 实例注入**已注册为 IoC 组件的父类**声明的 `@autowired` 字段。实际子类自己的字段照常注入；字段按基类到子类处理，字段上的 `@qualifier` 与它所属的 `@autowired` 一起生效。本方案对应 [唯一子类依赖测试的第六节](./get-component.child.di.test.md)。

本方案已获确认并实施。这里“父类必须是 IoC 组件”指从实际类向上是一条**连续的已注册 IoC 组件继承链**：只要直接父类不是已注册的 IoC 组件，就停止查询，不再查看更上层祖先，即使祖先本身已经注册。测试仍以 singleton 为主。父类构造函数依赖、方法和 getter 装饰器、prototype 循环依赖规则不随字段查询一并改变。`getViewComponent` 是视图组件专用入口；目前视图组件不允许继承，本方案保持该入口现状。

## 改动前路径与缺口

1. `IocComponentFactory.getComponents` 先通过 `resolve` 确定实际实例化类，再读取该类的构造函数注入元数据。这个顺序应保留。
2. 创建实例后，工厂调用 `listFieldByMetadataCls(instantiateDefinition.cls, Autowired)`；仓库只读取传入类在 `bizMetadataMap` 中的直接记录，不遍历父类。因此无法保证取得 `Parent` 上的字段。
3. 工厂随后又以同一个实际类读取字段的 `Autowired` 和 `Qualifier` 元数据。即使只把父类字段名加进列表，这两次查询也会查错所属类；查询结果需要包含“字段声明类”。
4. 字段装饰器目前在实例初始化器中以 `this.constructor` 登记元数据，并由 `once` 保证只登记一次。`Application.start()` 的 `initDecoratorParamModule()` 会实例化装饰器登记表中的类，再创建 `metadataRepository` 和 `iocComponentDefinition`。新增查询前需要用测试确认：父类已注册时，它的字段元数据确实归在父类名下；若存在首次实例化顺序导致的归属错误，先修正这一点，不能靠继承查询掩盖。

## 数据契约

在 `packages/coco-ioc-container/src/ioc-container/ioc-component-factory.ts` 中定义一个**文件内的 TypeScript 类型**，供 `getComponents` 内部临时整理字段时使用。它不是 `Child` 实例上的属性，也不新增到 `MetadataRepository` 或 `IocComponentDefinition` 的持久状态，更不作为公共 API 导出：

```ts
type InheritedAutowiredField = {
    declaringClass: Class<any>; // 已注册的字段声明类
    field: Field;
    autowired: Autowired;
    qualifier?: Qualifier; // 从同一个声明类、同一个字段读取
};
```

- 工厂知道哪些类注册为 IoC 组件，元数据仓库仍只负责读取指定类自己的字段。因此在 `getComponents` 内完成继承遍历与注册判断，复用仓库现有的 `listFieldByMetadataCls`、`listFieldKindMetadata`，不增加仓库的跨类查询职责。
- 从已注册的实际类开始，用 `Object.getPrototypeOf(currentCls)` 取得直接父类构造函数（与现有 `isSubClassOf` 的判断方式一致）。例如 `Child extends Parent` 时，`Object.getPrototypeOf(Child) === Parent`。只有 `iocComponentDefinition.existDefinition(parentCls)` 为真才继续收集；遇到第一个未注册的父类立即停止，不跨越它查询更上层祖先。最终按**收集到的最高一层已注册父类**到实际类处理。
- `Object` 不参与字段收集。无显式 `extends` 的类在构造函数继承链上以 `Function.prototype` 为终点；若显式 `extends Object`，取到的父类构造函数是 `Object`。两者都不是本方案中的已注册 IoC 父类，查询在此停止。`Object.prototype` 是实例原型链的终点，不是这里要注入的“最上层父类”。
- 只收集 `@autowired` 字段；孤立的 `@qualifier` 不产生注入点。
- 同名字段若在多层**都带有 `@autowired`**，只保留最近子类的那一项，避免同一实例属性被注入两次；其 `@qualifier` 也取最近子类的声明。子类同名但未装饰的普通字段无法仅凭现有装饰器元数据识别，本方案暂不赋予它遮蔽规则，需另行确定。
- 不改变现有 `listClassKindMetadata`：构造函数依赖仍只从实际类读取。

## 收集时机

区分两次“收集”：

1. **装饰器元数据**沿用当前流程：类声明时登记类装饰器参数，字段装饰器安装实例初始化器；`Application.start()` 运行 `initDecoratorParamModule()`，通过实例化触发字段初始化器以收集字段参数，随后将其写入 `metadataRepository`，再建立 IoC 组件注册表。这里不创建 `InheritedAutowiredField`。
2. **继承字段描述**在每次需要实际创建组件时临时生成：`getComponents` 完成 `resolve`，确定 `instantiateDefinition.cls`，并创建实例后、进入字段注入前，在函数内部沿实际类向上找到首个未注册父类之前的连续 IoC 组件链。随后一次性整理这段链上全部待注入字段，组成 `InheritedAutowiredField[]`；字段注入循环只消费这份完整列表，不再逐字段查询所属类的元数据。命中 singleton 缓存时不会再次整理或注入。列表用完即释放，不维护跨请求缓存。`getViewComponent` 不参与此流程。

## 实现步骤

1. **确认元数据归属。** 用测试核对已注册 `Parent` 的 `@autowired`、`@qualifier` 是否存于 `Parent` 的自有字段元数据，而不是 `Child` 名下。若当前初始化机制不能保证归属，先定位并修复这一前置问题；暂不预设需要引入 `context.metadata` 或新的装饰器存储机制。
2. **在 `getComponents` 内一次性整理字段。** 在现有字段注入阶段，以实际类为起点逐级检查直接父类，遇到未注册的父类就终止遍历；对这段连续 IoC 组件链中的每一类读取其自有 `@autowired` 字段及同处的 `@qualifier`，合并成完整的 `InheritedAutowiredField[]`。同名字段按最近子类覆盖；不为每个字段重复遍历继承链，也不新增工厂私有方法或跨请求缓存。
3. **注入普通 IoC 组件。** `getComponents` 遍历已整理好的字段列表，每个字段按原有组件解析、缓存、依赖图及错误处理路径注入到最终实例。自注入判断应基于带 `qualifier` 的实际解析结果，避免误将限定到别的子类的字段当作自身依赖。
4. **视图组件保持现状。** 不修改 `getViewComponent` 的字段查询和注入路径，也不增加继承字段测试，因为目前视图组件不允许继承。

## 验证用例

在 `packages/coco-ioc-container/test/get-component.child.di.test.ts` 的第六节使用真实构造函数参数与 `@autowired()` 声明，验证：

| 场景 | 应核对的结果 |
| --- | --- |
| `Parent.b: B`，`B.parent: Parent`，两边字段注入 | 实际得到 `Child` 并注入 `B`；当前编译转换下，先声明的 `B` 对 `Parent` 属于前向引用，`B.parent === undefined`，不形成循环 |
| 父类字段带 `@qualifier`，依赖类型有多个已注册子类 | 使用父类字段自己的限定值，选中指定组件 |
| `Parent` 与 `Child` 各声明一个字段 | 父类字段先处理，两个字段均注入 |
| `Base -> Middle -> Child`，`Base`、`Child` 已注册，`Middle` 未注册 | 在 `Middle` 处停止，只注入 `Child` 自身字段；`Middle` 和 `Base` 的字段均不注入 |
| `Base -> Middle -> Child`，`Middle`、`Child` 已注册，`Base` 未注册 | 在 `Base` 处停止，只注入 `Middle` 和 `Child` 的字段 |
| `Base -> Middle -> Child`，三者都已注册 | 查询能收集三层字段；若从 `Base` 请求 `Child`，须用 `qualifier` 明确选择，因为 `Middle`、`Child` 都是已注册后代 |
| 父子两层都装饰同名字段 | 只使用子类字段及其 `@qualifier` |
| `Parent` 有构造函数依赖，`Child` 无此依赖 | 不把父类构造函数元数据当作 `Child` 的依赖 |

第六节原有“多层继承”场景与连续 IoC 父类链规则冲突，已改为遇未注册的 `Middle` 时仅注入 `Child` 自身字段；若三层都注册，从 `Base` 请求 `Child` 必须通过 `qualifier` 消除多后代歧义。父类字段与 `B` 互相引用的场景也已按实际类声明顺序修正：先声明 `B` 时，它指向后声明 `Parent` 的 `@autowired` 或构造函数依赖为 `undefined`，不能断言循环闭合或循环异常。

验证命令：`pnpm run build:test`，目标 `get-component.child.di.test.ts` Jest，以及相关 IoC 测试；检查格式与 `git diff --check`。

## 实施与验证记录

- 修改 `packages/coco-ioc-container/src/ioc-container/ioc-component-factory.ts`：仅在 `getComponents` 的字段注入阶段收集连续已注册父类链，按父类到子类一次性整理 `InheritedAutowiredField[]`，同名字段以子类声明及其 `@qualifier` 为准；`getViewComponent` 保持原状。
- 修改 `packages/coco-ioc-container/test/get-component.child.di.test.ts`：增加父类字段、声明类元数据归属、继承顺序、限定符、同名覆盖、未注册父类断链、三层注册、构造函数依赖和前向引用回边测试。
- 同步修改 `docs/tasks/get-component.child.di.test.md` 第六节的继承规则与实际预期。
- `pnpm run build:test` 完成；目标 Jest 42 通过、8 个既有跳过；`pnpm exec tsc --noEmit --emitDeclarationOnly false -p packages/coco-ioc-container/tsconfig.json` 通过。
- 扩大运行 `coco-ioc-container/test/**/*.test.ts` 后，15 个测试套件通过、2 个失败（共 173 通过、4 失败、24 跳过）：`autowired.test.ts` 的自身前向引用没有触发原测试期待的 `CO10012` 日志；`ioc-component-factory.test.ts` 调用了当前工厂不存在的 `resolve` 方法。两处均位于本次改动前已存在的工作区改动/测试中，未为本任务改写。
- 尚未覆盖 prototype scope 的继承字段行为；视图组件路径未修改。类声明前向引用仍按现有转换得到 `undefined`，本次不扩展编译器能力。
