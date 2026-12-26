## 本次更新

- OpenCode 用量现在同时统计「本机 OpenCode 记录 + 本地代理请求日志」：经本地代理调用 OpenCode（Go/Zen 等）模型的请求，也会计入账号的 Token 汇总、按模型明细和按日/周/月历史；代理部分只累计 Token，不含成本（opencode-go 官方额度窗口照旧实时读取）。账号用量来源会标注为「本机 OpenCode 记录 + 本地代理」。
- 保留 1.6.25 的修复：清理 user 消息中的空文本块、缺少内容的 `tool_result` 和无效图片块，避免 Anthropic `/messages` 请求被上游 HTTP 400 拒绝。
- 保留 1.6.24 的修复：30 分钟长任务超时、`tool_result` / `tool_use` 配对校验、未带会话标识时自动生成稳定的 `x-opencode-session`。
- AI 客户端仍然只需填写 API 地址、Key 和模型，无需额外配置。

![账号列表与用量](https://github.com/xiaoer2021/commandcode-manager/releases/download/v1.6.26/overview.png)
