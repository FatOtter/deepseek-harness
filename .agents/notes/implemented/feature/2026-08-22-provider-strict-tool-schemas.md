# Agent Note: Provider strict tool schemas

Status: implemented

English | [中文](2026-08-22-provider-strict-tool-schemas.zh.md)

## Problem

One model-facing tool requires provider-enforced JSON Schema sampling, but `ToolSchema` could describe only its parameters. A deployment-wide adapter switch would silently apply the requirement to unrelated tools, while a payload patch outside the adapter would bypass the shared request type and its tests.

## Decision

`ToolSchema.strict` is an optional per-tool requirement. `defineTool` retains an explicit `true` or `false`, and `ToolRuntime.schemas()` includes only that model-facing field alongside the existing name, description, and detached parameters.

The direct DeepSeek adapter emits the same value as `function.strict` and omits the field when the tool omits it. A strict DeepSeek deployment selects the provider's beta endpoint through `baseURL`; the adapter does not rewrite endpoints or JSON Schema keywords. The pi-ai adapter maps `true` to required JSON Schema constrained sampling, while `false` and omission retain its provider's non-strict default.

A tool that requires strict sampling owns a schema supported by its selected provider. Provider-independent validation and business authorization still run in the tool or service; strict sampling does not replace either control.

## Alternatives considered

**Enable strict mode for every tool in adapter configuration.** Rejected because one route can carry tools with different provider requirements, and a global switch hides the producer that requires constrained sampling.

**Patch the serialized payload in a downstream process adapter.** Rejected because the core request and Harness provider types would continue to deny the field, leaving an untyped integration that can drift from both adapters.

**Adopt an unrelated upstream release cohort.** Rejected because upstream still omits this producer-driven capability, while importing unrelated runtime changes would enlarge the validation and rollback scope.

## Consequences

Existing tools and requests remain byte-compatible because omission remains omission. A tool may opt into strict provider behavior without affecting its execution validation or other tools. DeepSeek deployments must configure a strict-capable endpoint and supported schema before setting the flag; live provider validation remains a consumer responsibility. Unit coverage pins definition-to-registry projection, generated catalog output, direct DeepSeek wire emission, and pi-ai constrained-sampling behavior.
