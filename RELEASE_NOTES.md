## 本次更新

- 本地代理的单个请求和上游连接超时由 5 分钟延长到 30 分钟，长任务不再因 5 分钟上限被强制取消。
- 修复 Anthropic `/messages` 请求中 `tool_result` 与 `tool_use` 失配导致的上游 HTTP 400：代理转发前校验工具结果，丢弃没有对应工具调用或重复出现的 `tool_result`；配对正确的请求不受影响。AI 客户端只需填写 API 地址、Key 和模型，无需额外配置。
- 客户端未发送会话标识时，代理自动生成稳定的 `x-opencode-session`（由账号、system 和首条用户消息派生）；客户端自带的 `x-opencode-session` / `session_id` / `x-session-id` 仍原样转发，用于官方路由与 prompt 缓存优化。
- 上游拒绝时保留具体错误原因并写入代理日志，方便定位。

![账号列表与用量](https://github.com/xiaoer2021/commandcode-manager/releases/download/v1.6.24/overview.png)
