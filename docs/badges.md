# 徽章接口详解

徽章接口位于 `/Badge/`，提供定义读取、用户徽章查询、管理员授予/撤销，以及当前用户的装备管理。所有接口都需要已登录用户；管理操作为管理员专用，并服从服务端的权限校验。

徽章数据分为三层：

- **定义**：`Identifier` 是机器标识，`Name` 是按语言本地化的显示名。通知和页面展示应使用 `Name`，不要把 `Identifier` 当作用户可见名称。
- **持有记录**：`UserBadge` 保存目标用户、徽章 Identifier、授予时间和授予者。每个 `(UserID, BadgeIdentifier)` 只有一条记录。
- **装备槽**：用户对象的 `Equipped` 记录当前佩戴的徽章、头像框和头像背景标识。

## 1. 读取徽章定义

`POST /Badge/Definitions`

```json
{}
```

需要已登录用户。`Data` 是全部定义的数组，可能使用 `$values` 包装；包括 `Available=false` 的 retired 定义。每条定义可包含：

| 字段 | 说明 |
|---|---|
| `Identifier` | 机器标识，用于请求中的徽章定位 |
| `Name` | `LocalizedText`，建议展示时按目标语言取值，缺省回退 |
| `Type` | `Badge`、`AvatarFrame` 或 `AvatarBackground` |
| `Available` | 是否可被新授予、装备 |
| `Enumerable` | 是否允许持有者列表查询 |
| `HolderMinVerification` | 持有者列表的最低身份要求，如为空、`System`、`Administrator`、`Editor`、`Junior`、`Volunteer`、`Oldtimer` |
| `Image`、`ShortDescription`、`LongDescription` | 展示及说明字段 |

本地化字段优先使用目标语言；缺失时按服务端 `LocalizedText` 规则回退到其他语言。即使定义可用，也不要把它与用户的装备状态混为一谈。

## 2. 查询用户徽章

`POST /Badge/Info`

```json
{}
```

不传 `UserID` 查询当前用户；管理员也可传目标用户 ID：

```json
{"UserID":"<用户ID>"}
```

本人或管理员返回徽章详情，包括定义字段和持有记录字段；其他用户查询只返回持有徽章标识符。成功时 `Status=200`，返回无效 ID 或字段类型错误通常为 `400 Input.Field.Invalid`。

## 3. 管理员授予徽章

`POST /Badge/Grant`

```json
{
  "UserID": "<目标用户ID>",
  "BadgeIdentifier": "<徽章Identifier>"
}
```

仅管理员调用。目标用户、徽章定义必须存在，且定义的 `Available=true`；否则分别返回 `User.NotFound`、`Badge.NotFound` 或 `Badge.Not.Available`。

成功返回 `Message=Badge.Granted` 和持有记录。重复授予同一用户同一徽章是幂等的：仍返回成功，但保留首次记录的 `ID`、`Timestamp`、`GrantorID` 和 `GrantorName`，不会更新授予者，也不会重复发送管理通知。

### 授予通知

首次授予会在目标用户的管理消息中创建一条 `TemplateID`/`Identifier` 为 `Badge-Granted-Record` 的记录（`CategoryID=5`）。通知字段约定：

| 字段 | 含义 |
|---|---|
| `Users` / `UserNames` | 目标用户 ID 与昵称，供 `{Users}` 渲染用户引用 |
| `Fields.Badge` | 按目标用户语言渲染的徽章显示名，来自定义的 `Name`，不是 `Identifier` |
| `Fields.Editor` | 授予者昵称 |
| `Fields.EditorID` | 普通授予者的用户 ID；系统授予时不设置 |

模板占位符为：

```text
{Users} 被 {$Editor} 授予了 {$Badge} 徽章。
```

标题、正文都会按支持语言本地化。`Fields.Editor="system"` 表示系统授予，显示为纯文本 `system`，没有可跳转用户；普通授予通过 `EditorID` 关联授予用户。读取通知时按 `TemplateID` 和 `Fields` 核对，不要把通知目录里的其他 `CategoryID=5` 记录当成徽章授予通知。

## 4. 管理员撤销徽章

`POST /Badge/Revoke`

```json
{
  "UserID": "<目标用户ID>",
  "BadgeIdentifier": "<徽章Identifier>"
}
```

仅管理员调用。撤销会删除持有记录，并清除对应的装备槽（会根据当前定义类型检查）；未持有该徽章返回 `403 Badge.Not.Owned`。撤销后的再次授予属于新的首次授予，会重新产生持有记录和通知。

## 5. 当前用户装备管理

`POST /Badge/Equip`

```json
{
  "Type": "Badge",
  "Identifier": "<徽章Identifier>"
}
```

只能装备自己持有的、`Available=true` 且类型匹配的定义；未持有返回 `403 Badge.Not.Owned`，定义不可用返回 `403 Badge.Not.Available`。`Data.Equipped` 返回更新后的装备槽。

`POST /Badge/Unequip`

```json
{"Type":"Badge"}
```

清除当前用户对应装备槽；`Type` 仅允许 `Badge`、`AvatarFrame`、`AvatarBackground`。成功返回更新后的 `Equipped`。

## 6. 查询持有者

`POST /Badge/Holders`

```json
{"BadgeIdentifier":"<徽章Identifier>"}
```

只有在定义 `Enumerable=true` 且调用者满足 `HolderMinVerification` 时才可读取；否则分别返回 `403 Badge.Not.Enumerable` 或 `403 User.Not.Allowed`。管理员可在返回中看到用户昵称、授予时间和授予者信息；非管理员只看到必要的标识与时间字段。

## 7. 搭配通知读取

用户收到徽章授予通知后，可使用：

```json
{
  "CategoryID": 5,
  "Skip": 0,
  "Take": 20,
  "NoTemplates": false
}
```

请求 `POST /Messages/GetMessages`，在 `Data.Messages` 按 `Fields.Badge`、`Users` 和 `Fields.Editor` 定位，使用 `Data.Templates` 对应 `TemplateID` 渲染。首次页会清零未读聚合提示；确认单条已读使用 `Messages/GetMessage` 和消息条目 `ID`，不要用聚合计数推断单条状态。

## 8. 安全与错误处理

- 不要回显账号密码、Token、AuthCode 或会话凭据。
- 授予、撤销、装备每次写入后按返回和重新读取核对状态；超时先读状态，不自动重放。
- 403 要结合 `Message` 区分权限、限流和字段错误；不要通过换账号、换区域或修改身份绕过服务端拒绝。
- `User.Not.Allowed`、`Input.Field.Invalid`、`Badge.NotFound`、`Badge.Not.Owned` 等应按服务端原样处理。
