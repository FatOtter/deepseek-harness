# Agent Note: 提供方 strict 工具 schema

Status: implemented

[English](2026-08-22-provider-strict-tool-schemas.md) | 中文

## 问题

一个面向模型的工具需要提供方强制执行 JSON Schema 采样，但 `ToolSchema` 只能描述参数。部署级适配器开关会把该要求静默应用到无关工具，而适配器之外的 payload patch 会绕过共享请求类型及其测试。

## 决策

`ToolSchema.strict` 是可选的逐工具要求。`defineTool` 会保留显式 `true` 或 `false`，`ToolRuntime.schemas()` 则只把这个模型可见字段与既有名称、描述和已分离参数一起公开。

直接 DeepSeek 适配器会把同一值作为 `function.strict` 发出，工具省略时也省略该字段。strict DeepSeek 部署通过 `baseURL` 选择提供方 beta 端点；适配器不会重写端点或 JSON Schema 关键字。pi-ai 适配器将 `true` 映射为必需的 JSON Schema 约束采样，`false` 与省略则保留其提供方的非 strict 默认值。

要求 strict 采样的工具负责提供所选提供方支持的 schema。与提供方无关的校验和业务授权仍在工具或服务中执行；strict 采样不能替代任一控制。

## 备选方案

**在适配器配置中为所有工具启用 strict 模式。** 拒绝，因为同一路由可以携带提供方要求不同的工具，而且全局开关会隐藏真正要求约束采样的生产者。

**在下游进程适配器中修补序列化 payload。** 拒绝，因为核心请求和 Harness 提供方类型仍会否认该字段，形成可能同时偏离两个适配器的无类型集成。

**采用无关的 upstream 发布 cohort。** 拒绝，因为 upstream 仍省略这一由生产者驱动的能力，而导入无关运行时变化会扩大验证和回滚范围。

## 后果

既有工具和请求保持字节兼容，因为省略仍然是省略。工具可以选择 strict 提供方行为而不影响自身执行校验或其他工具。DeepSeek 部署必须在设置该标志前配置支持 strict 的端点和 schema；真实提供方验证仍由消费方负责。单元覆盖固定了定义到 registry 的投影、生成 catalog 输出、直接 DeepSeek wire 发出以及 pi-ai 约束采样行为。
