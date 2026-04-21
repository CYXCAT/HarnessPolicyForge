# PolicyForge 指南

PolicyForge 的目标是把通用格式定义的 Agent 策略，转换成目标 Agent Harness 可使用的权限配置草案。第一阶段不追求“完全自动化”，而是先通过对话式原型验证真实需求，并收集语义错配案例，为后续确定性规则引擎做准备。

## 包含内容

- `CLAUDE.md`
  面向 Claude Code 的项目级指令。
- `CURSOR.md`
  面向 Cursor 的项目级指令。
- `README.md`
  英文版说明。
- `EXAMPLES.md`
  转换示例、测试提示语和检查点。
- `.claude-plugin/`
  预留给后续 Claude 插件化封装。
- `.cursor/rules/`
  Cursor 规则文件目录。
- `skills/`
  PolicyForge 的核心提示词。

## 当前能力

- 输入：APoP 风格 JSON 和简化通用 JSON
- 输出：受控的 Claude Code `permissions` 草案
- 工作方式：语义映射 + 保守降级 + 强制人工审查

## 重要限制

这个提交包是提示词原型，不是生产级编译器。任何生成结果都必须人工复核，不能直接视为真实权限边界。

## 推荐使用方式

1. 在 Claude Code 或 Cursor 中打开该目录。
2. 载入对应的指令文件。
3. 让 Agent 把策略 JSON 转成 Claude Code permissions。
4. 检查输出结构、语义保真度和降级是否合理。
