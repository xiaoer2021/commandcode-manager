## 本次更新

- 热修复 1.6.24 发布后仍有部分 Anthropic `/messages` 请求被上游 HTTP 400 拒绝的问题：代理转发前额外清理 user 消息中的空文本块、缺少内容的 `tool_result`，以及无效图片块（`data` 不是合法 base64 或缺少 `media_type`），避免同一会话里的坏内容导致后续请求连续失败。
- 保留 1.6.24 的修复：30 分钟长任务超时、`tool_result` / `tool_use` 配对校验、客户端未带会话标识时自动生成稳定的 `x-opencode-session`。
- AI 客户端仍然只需填写 API 地址、Key 和模型，无需额外配置。

![账号列表与用量](https://github.com/xiaoer2021/commandcode-manager/releases/download/v1.6.25/overview.png)
