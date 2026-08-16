# Agent QA MCP

用于让 Claude Code 通过本地 MCP 服务编写、运行和排查自然语言应用测试。Agent QA 支持 Web 和移动端目标，并将测试定义、运行结果和执行记忆保存在项目工作区中。

## 安装

在需要测试的项目根目录中安装并初始化：

```bash
npm install -D agent-qa@0.1.21
npx agent-qa init
```

### Claude Code 项目级连接

仍在同一项目根目录中执行：

```bash
claude mcp add --scope project agent-qa -- npx -y agent-qa@0.1.21 mcp
```

此命令连接本地 stdio MCP 服务。真正运行浏览器或移动端测试前，还需要按项目需求安装相应驱动并配置模型、浏览器或设备提供商；这些外部服务可能单独收费。

完整配置流程请参阅 [Agent QA 文档](https://vostride.com/docs/agent-qa/quickstart)。
