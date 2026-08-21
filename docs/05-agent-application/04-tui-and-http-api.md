# 第四章 TUI 与 HTTP API

## 4.1 TUI 是默认的人机入口

TUI 不是简单的 `input()` 循环。它固定支持连续会话、多行输入、历史记录、流式输出、Tool 状态、文件附加、产物展示、取消和审批。命令系统只处理应用控制，不把控制命令发送给模型。

终端输入分成三类：自然语言进入 Agent；`/file`、`/new`、`/history`、`/exit` 等命令由 TUI 自己处理；审批和取消转换成应用命令发送给当前执行实例。

`tui/` 内部固定分成三个组件：`app.py` 管理交互循环和当前会话；`commands.py` 解析本地控制命令；`renderer.py` 渲染运行时事件。三者都只调用 `services/`，不直接访问模型、数据库和 Tool Registry。

## 4.2 HTTP API 直接表达 Agent 语义

HTTP API 不伪装成普通 Chat Completions。Agent 请求包含会话、执行实例、文件、产物、审批、取消和状态，因此这些对象直接成为 API 资源。

```plain text
POST /v1/responses
GET  /v1/responses/{response_id}
POST /v1/responses/{response_id}/cancel

POST /v1/files
GET  /v1/files/{file_id}

GET  /v1/conversations/{conversation_id}

POST /v1/executions/{execution_id}/approval
```

这里的 `/v1/responses`、`/v1/executions` 和相关事件名称都是本教程参考实现定义的应用契约，不等同于任何厂商的标准API。`POST /v1/responses` 同时支持普通返回和 SSE 流式返回。请求只携带当前文本、`conversation_id` 和 `file_id`；客户端不重新提交完整模型消息。会话历史、Tool Call、Tool Result、检查点和长期记忆都由服务端持有。

最小请求结构如下：

```json
{
  "conversation_id": "conv_xxx",
  "input": [
    {"type": "text", "text": "阅读这个文件并生成评审报告"},
    {"type": "file", "file_id": "file_xxx"}
  ],
  "stream": true
}
```

流式返回直接使用第三章定义的运行时事件。HTTP 层只负责事件序列化和状态码映射，不重新解释 Runtime 状态。

## 4.3 TUI 与 API 必须共用同一套应用服务

TUI 和 API 都调用 `services/agent.py` 启动响应和执行实例，都调用 `services/files.py` 管理文件，都调用 `services/conversations.py` 查询会话。两套入口不能分别初始化自己的 Agent、Runtime、模型客户端和 Tool Registry。

这个约束保证了同一条业务请求从 TUI 和 HTTP 进入时具有完全一致的 Agent 行为。交互形式只改变输入输出的表现，不改变执行语义。
