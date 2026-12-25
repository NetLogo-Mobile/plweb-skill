# 认证与会话

账号登录只在用户本人操作的 [本地登录窗口](local-login.md) 中完成。不要要求用户在对话中提供邮箱密码、会话令牌或验证码；也不要把这些值传入命令参数、环境变量、日志、临时文件或模型输入。脚本选择已保存的账号 ID，随附辅助程序私下读取系统凭据库、更新会话并发送认证头。无图形界面时，使用已有授权会话或匿名公开读取；不要改走脚本直输密码。

## 匿名读取

使用 `community_cli.py --anonymous`。辅助程序使用 `/Users/Authenticate` 建立游客会话，`Login` 与 `Password` 都为 `null`；游客没有发表或互动权限。

## 协议版本

认证请求体 `Version=2411` 与业务请求头 `x-API-Version: 2502` 是不同的协议字段。

## 失败响应

- HTTP 403 且返回 Cloudflare HTML 并不说明账号密码错误。不要尝试规避访问限制；用受支持的客户端，或联系维护者排查。
- API 的 `Login.Password.Invalid`、`Login.Account.Locked` 和 `Input.Field.Missing` 是业务错误。续期失败时请用户重新打开登录窗口，不要索取或反复尝试凭据。
- HTTP 与业务状态已分开处理；业务数据结构见 [响应说明](responses.md#3-登录usersauthenticate)。不要输出原始认证响应。
