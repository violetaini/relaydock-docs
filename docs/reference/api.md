# API 认证与接口参考

面向需要程序化访问的维护者。本页覆盖 RelayDock v0.6.44 的常用接口。面板更新页的「兼容协议 3」是控制端与前端发布包的兼容标记，接口路径仍使用 `/api/` 下的现有地址。

## 令牌类型

| 类型 | 权限与用途 |
| --- | --- |
| 登录会话 | 对应当前账号及会话有效期 |
| 个人 API 令牌 | 解析为实际用户，权限随账号及服务范围校验 |
| 全局 API 令牌 | 管理能力较高，仅用于可信集成 |
| Agent/服务器令牌 | 用于 Agent 接入，不当作用户会话使用 |
| 订阅令牌 | 获取特定订阅，不是管理 API 通行证 |

不要把“请求路径含 admin”当作权限判断的唯一依据；部分兼容路径供普通用户使用，但处理器仍限制资源范围。反过来，拥有个人令牌也不代表有全部管理权限。

## 请求头

使用 HTTPS，将令牌放入头：

```http
Authorization: Bearer YOUR_TOKEN
```

会话认证不使用 `?token=` 查询参数，以减少 URL、访问日志和 Referer 泄露。代理不应记录完整 Authorization 头。

## 只读示例

下面 Bash 示例交互读取令牌，避免直接写入 shell 历史；结束后清理变量。令牌仍在当前进程环境中，应在可信主机上执行。

```bash
read -rsp 'API token: ' RELAYDOCK_TOKEN
printf '\n'
curl --fail-with-body --connect-timeout 10 \
  -H "Authorization: Bearer $RELAYDOCK_TOKEN" \
  https://panel.example.com/api/user/profile
unset RELAYDOCK_TOKEN
```

常见只读入口：

| 路径 | 用途 / 权限 |
| --- | --- |
| `GET /api/setup/status` | 是否需要初始化，不用于管理业务数据 |
| `GET /api/public/branding` | 公开品牌配置 |
| `GET /api/public/oauth/providers` | 公开可用登录方式 |
| `GET /api/user/profile` | 当前账号资料，需要认证 |
| `GET /api/admin/remote-servers` | 服务器列表，需要管理员 |
| `GET /api/admin/nodes` | 节点列表，需要认证并受账号范围限制 |

使用非管理员令牌测试管理接口应得到拒绝，不要为了让脚本成功而扩大账号权限。

## 用户、流量与授权

| 方法与路径 | 参数和响应 |
| --- | --- |
| `GET /api/user/portal-overview` | 当前用户的门户数据，要求登录 |
| `GET /api/traffic/intraday?since=<unix_seconds>` | `since` 为过去 26 小时内的 Unix 秒。普通用户读取自己的用量，管理员读取全局数据。返回 `recording_since`、`as_of` 和 `points`，点位包含 `at` 和 `used_bytes` |
| `GET /api/admin/users/management` | 管理员用户列表及筛选数据 |
| `POST /api/admin/users/management/batch` | 管理员批量授权。传 `usernames`、`kind`（`node`、`server`、`subscription` 或 `package`）、`operation`（`append` 或 `revoke`）和 `ids`。传 `preview: true` 可先预览 |
| `GET /api/user/tunnel-grants`、`GET /api/user/forwards` | 登录用户查询自己可用的转发授权和转发 |
| `GET /api/user/package-subscribe`、`GET /api/clash/subscribe`、`GET /api/proxy-provider/{token}` | 下载订阅配置。按入口校验账号、订阅或 Provider 令牌，与短链共用订阅请求频率限制 |

## 流量配额与限速

| 方法与路径 | 用法 |
| --- | --- |
| `GET /api/admin/packages` | 读取套餐配置、模块额度和单项限制 |
| `POST /api/admin/packages/create`、`POST /api/admin/packages/update` | 使用 `traffic_limit_gb` 配置套餐总额。节点、服务器授权、转发、订阅模块字段分别为 `node_module_traffic_limit_gb`、`server_module_traffic_limit_gb`、`forwarding_module_traffic_limit_gb`、`subscribe_module_traffic_limit_gb`。更新需传 `id` 及完整套餐表单 |
| `PUT /api/admin/users/node-limits` | 管理员写入 `username`、`node_speed_overrides`、`node_traffic_overrides`、`node_device_overrides`，各对象以节点 ID 为键。提交时携带要保留的限速和设备映射 |
| `PUT /api/admin/users/traffic-limit` | 旧接口保留清除历史用户总额覆写的能力，传 `traffic_limit_override_gb: null`。套餐总额在套餐接口配置 |

流量字段的 1 GB 按 1,073,741,824 字节计算。套餐总额达到上限时，套餐下所有模块受限。模块用尽时，模块内资源受限。套餐的 `node_traffic_limits`、`subscribe_traffic_limits` 分别按节点和订阅 ID 设置单项额度。`node_speed_limits`、`subscribe_speed_limits` 及用户节点限速以 Mbps 表示，0 表示该限制项不设上限。涉及 Agent 的限制需要支持对应运行能力，并受流量上报和策略同步周期影响。

## CN IP 与出站策略

| 方法与路径 | 应用范围与确认 |
| --- | --- |
| `PUT /api/admin/nodes/{id}` | 对有服务器和入站绑定的普通受管节点，管理员可在完整节点更新中传 `outbound_policy`，例如 `{"block_cn_ip":true}`。传空对象清除该节点的策略。检查 `outbound_policy_warning` |
| `POST /api/admin/managed-nodes/create?server_id=<id>` | 创建受管节点时可携带 `outbound_policy`。响应可能同时返回 `node_id` 和 `outbound_policy_warning`，此时节点已创建，可以编辑原节点重试 |
| `POST /api/admin/packages/update` | 使用 `outbound_policies` 设置多组规则。每组含 `policy`、`scope_mode`（`all` 或 `selected`），以及选定时的 `node_ids` 和 `server_ids`。空数组清除策略。检查 `outbound_policy_warning` |
| `GET /api/admin/remote/routing?server_id=<id>` | 读取服务器路由规则。服务器基础配置的「阻止 IP」可选 `geoip:cn`，保存并应用后可通过该接口核对 |
| `POST /api/admin/remote/routing?server_id=<id>` | `add_rule_hot` 添加规则，`replace_rule_hot`、`remove_rule_hot` 使用从最新快照读取的 `index` 和 `expected_rule`，请求冲突时重新读取路由 |

套餐节点规则作用于套餐用户在选定入站上的独立凭据。套餐服务器规则作用于通过对应服务器授权自建的入站。`geoip:cn` 匹配目的 IP。若也需在碰到兜底规则前解析域名并按解析出的 IP 匹配，在服务器 Xray 路由配置使用 `IPOnDemand`。服务器「阻止 IP」快捷选项添加 `geoip:cn` 时会将该选项写入配置草稿。`outbound_policy_warning` 表示设置已保存，但部分远端操作尚未确认。

## 公告与 Telegram

| 方法与路径 | 用法 |
| --- | --- |
| `GET /api/user/announcements` | 当前登录用户适用的未读网页公告，响应 `announcement` 可为空 |
| `POST /api/user/announcements` | 传 `id` 确认网页公告已读 |
| `GET /api/admin/tgbot/console` | 管理员读取 Telegram Bot 状态与概览 |
| `GET /api/admin/tgbot/announcements` | 管理员读取公告列表、概览、投递及撤回状态 |
| `GET /api/admin/tgbot/announcements/preview?node_id=<id>` | 预览 Telegram 和网页接收人数。不选节点时可省略 `node_id` |
| `POST /api/admin/tgbot/announcements` | 传 `title`、`body`，并使用 `via_web`、`via_bot`、`via_miniapp` 选择渠道，可选 `node_id` 和 `expires_minutes` |
| `POST /api/admin/tgbot/announcements/recall` | 传 `id` 请求撤回 Telegram 私信。HTTP 202 表示已排队，处理结果从公告列表读取 |
| `POST /api/admin/tgbot/announcements/withdraw-web` | 传 `id` 单独下架网页公告 |
| `PUT /api/admin/tgbot/announcements/web` | 修改网页渠道公告 |
| `DELETE /api/admin/tgbot/announcements/web?id=<id>`、`DELETE /api/admin/tgbot/announcements/miniapp?id=<id>` | 分别移除网页、Mini App 公告渠道 |

## 错误响应与处理

| 状态 | 典型含义 | 客户端处理 |
| --- | --- | --- |
| 400 | 参数、格式或业务校验失败 | 展示具体原因，修正输入 |
| 401 | 缺少/无效/过期认证 | 重新认证，不循环重试 |
| 403 | 账号停用、权限或范围不允许等 | 展示拒绝原因，不自动升级权限 |
| 404 | 路径或资源不存在，也可能版本不匹配 | 核对版本与资源 |
| 409 | 并发状态或业务冲突等 | 读取最新状态后人工决定 |
| 422 | 语义校验或 Agent 能力检查未通过 | 按响应核对配置与 Agent 能力 |
| 429 | 频率限制 | 等待，按响应约定退避 |
| 5xx | 后端、远端执行或网关异常 | 记录请求阶段与日志，区分是否已执行 |

HTTP 200 也要检查响应体中的逐项结果和警告，不能只看状态码判断批量全部成功。

## MCP 工具

`/mcp` 使用相同的 Bearer API 令牌和 REST 权限。`user_set_node_limits` 使用节点 ID 映射设置流量、限速和连接数。`user_set_limits` 用于账号默认设备数。`package_create`、`package_update` 支持模块配额、节点和订阅限速、授权和 `outbound_policies`。`node_update` 接受 `node_name`、`enabled`、`tags` 和 `outbound_policy` 等字段，省略 `enabled` 时保留状态。

## 写接口的约束

创建、删除、切换目标和更新等请求不要在超时后盲目重复。先读取当前状态，确认幂等支持、并发版本和远端确认结果。不要根据这份示例绕过网页校验直接修改数据库。

自动化集成应固定匹配版本、处理撤销和过期，并测试普通用户、停用用户与资源越权场景。
