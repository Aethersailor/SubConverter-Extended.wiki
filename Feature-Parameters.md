# ✨ 特色参数与扩展语法

本页集中说明 SubConverter-Extended 相对传统 subconverter 增加或显著扩展的用户功能。所有示例均使用占位地址。

## Provider 名称：`provider:`

用于给客户端原生远程资源指定可读名称：

```text
provider:HK,https://example.com/sub
```

多个来源：

```text
provider:HK,https://a.example/sub|provider:US,https://b.example/sub
```

完整放入 `/sub?url=` 时，需要对整个值进行 URL 编码。

适用目标：Clash、ClashR、Quantumult X、Surge、Surfboard、Loon、Stash。不同客户端会把名称写入不同远程资源字段。

名称为空、包含不允许字符或发生重名时，服务会清理名称或追加后缀。未指定时自动生成稳定名称。

## 来源标签：`tag:`

`tag:` 用于标识输入来源，并帮助策略组把节点或远程资源与对应来源关联：

```text
tag:机场A,https://example.com/sub
```

`tag:` 不是 Provider 文件名。需要自定义 Provider 名称时使用 `provider:`。两者可以同时出现。

## 更新间隔：`interval:`

单位为秒：

```text
provider:HK,interval:21600,https://example.com/sub
```

适用范围：

| 目标 | 行为 |
| :--- | :--- |
| Clash、ClashR | 覆盖当前 Provider 的更新间隔 |
| Quantumult X | 写入当前远程资源的更新间隔 |
| Surge | 仅接受正数，写入 `policy-path` |
| Stash | 仅接受正数，写入 Stash Provider |
| Surfboard、Loon、服务端解析目标 | 不支持，返回 HTTP 400 |

Clash/ClashR 的部署级默认值：

```toml
[proxy_provider]
interval = 21600
```

优先级：

```text
单条订阅 interval: > [proxy_provider] interval > 内置兼容默认值 3600 秒
```

## Mihomo Provider 下载方式

### 单条订阅：`proxy_direct:`

```text
proxy_direct:false,https://example.com/sub
```

- `true` 或 `1`：写入 `proxy: DIRECT`；
- `false` 或 `0`：不写入 `proxy: DIRECT`，由 Mihomo 使用自身默认策略。

只适用于会生成 Clash/ClashR Provider 的远程订阅。用于节点链接或其他目标时返回 HTTP 400。

### 当前请求：`provider_proxy_direct`

```text
&provider_proxy_direct=false
```

它覆盖当前请求中没有单独设置 `proxy_direct:` 的 Mihomo Provider。

### 部署级配置

```toml
[proxy_provider]
proxy_direct = false
```

完整优先级：

```text
单条订阅 proxy_direct:
> 请求参数 provider_proxy_direct
> [proxy_provider] proxy_direct
> 内置兼容默认值 proxy: DIRECT
```

`provider_proxy_direct` 不是后端的出站代理设置，也不能控制 Stash Provider。后端下载策略见[出站代理](Outbound-Proxy)。

## Provider 请求头：`provider_headers`

`provider_headers` 从当前 `/sub` HTTP 请求中选择请求头，再把这些头写入 Clash 或 Stash Provider。

例如，请求本身包含：

```http
X-Subscription-Token: example-value
X-Client-Class: home
```

查询参数选择名称：

```text
&provider_headers=X-Subscription-Token,X-Client-Class
```

重要限制：

- 只支持 `target=clash` 或 `target=stash`；
- 查询参数填写的是请求头名称，不是请求头值；
- 必须实际生成至少一个 Provider；
- 选择 1～16 个请求头，名称列表总长度不超过 1024；
- 缺失、重复、格式错误或值包含控制字符时返回 HTTP 400；
- `Host`、`Cookie`、`User-Agent`、代理认证头、转发头、Cloudflare 头等保留名称不能选择。

该功能可能把认证信息写入最终客户端配置。只在明确了解订阅服务要求和配置传播范围时使用，不要把生成结果公开分享。

## Emoji 与 Provider 名称处理

使用前，部署者需要在实际加载的主配置中开启 [`emojis.enabled`](Configuration#emoji-总开关)。从 `v1.11.1` 起，该总开关缺省关闭；关闭时，请求参数和外部配置均不能启用内置 Emoji 添加或清理。

### Provider 与服务端解析的区别

以下行为仅适用于总开关已经开启的情况：

| 请求参数 | Clash/ClashR 的 HTTP Provider | 服务端解析节点，包括 `list=true` 和混合输入中的直接节点 |
| :--- | :--- | :--- |
| `emoji=true` | 生成旧 Emoji 清理、rename、首条匹配 Emoji 添加规则 | 清理旧 Emoji，执行 rename，再添加首条匹配的 Emoji |
| `emoji=false` | 不生成内置 Emoji 清理、添加规则；rename 保留 | 清理旧 Emoji，不添加新 Emoji；rename 保留 |
| 省略 `emoji` 或使用空值 `emoji=` | 不生成内置 Emoji 清理、添加规则；rename 保留 | 按独立请求参数、外部配置和 `pref` 的原有优先级处理 |
| 仅设置 `add_emoji`、`remove_emoji` | 不能单独启用 Provider Emoji | 分别控制添加和清理；受总开关约束 |

服务端解析时，显式的 `emoji` 参数会覆盖独立开关：`emoji=true` 表示去旧并添加，`emoji=false` 表示去旧、不添加。因此，`emoji=false` 不能代替关闭后端总开关。

### Provider 如何处理名称

后端将现有 Emoji 规则转换为 Mihomo 的 `override.proxy-name`，由 Mihomo 在拉取节点后执行，无需修改 Mihomo，也无需把规则手工复制为 `rename_node`。规则内容优先使用外部配置中的非空 Emoji 规则数组，否则使用 `pref`；两者不合并。

处理顺序是「清理旧 Emoji → 执行 rename → 添加首条匹配的 Emoji」。清理范围沿用原有实现，不限于国旗，不清理名称中间的 Emoji。添加规则按配置顺序选择首条匹配项。

默认 Emoji 规则可以继续使用。自定义规则受 PCRE2 与 regexp2 的兼容边界限制，部分高级写法（例如脚本、依赖节点类型或端口的条件、数字反向引用）不能转换。日志出现 `PROVIDER_EMOJI_UNSUPPORTED` 时，会跳过该 Provider 的整套 Emoji 添加；已经启用的旧 Emoji 清理和正常 rename 仍会执行。

### 启用和更新步骤

1. 部署者在主配置中设置 `emojis.enabled=true`，重启服务或重新创建容器。
2. 使用者在转换请求中设置 `emoji=true`，保留正常 rename 规则。此前为模拟 Emoji 添加而手工编写的 `rename_node` 规则应按需移除，避免重复处理。
3. 重新生成并应用主配置，再刷新 Provider。

总开关改变的是后续生成结果。仅刷新旧主配置中的 Provider，不会取得新规则，也不会删除旧的 `override.proxy-name` 规则。关闭总开关后同样需要重新生成并应用主配置。

rename 独立于内置 Emoji 处理，包含 Emoji 替换的 rename 规则在总开关关闭后仍会执行。若请求成功但名称未按预期变化，见 [Emoji 参数未生效](Troubleshooting#emoji-参数未生效)。

## 请求诊断：`explain=true`

```text
https://后端/sub?target=clash&url=...&explain=true
```

诊断模式执行同一组转换决策，但返回 JSON 报告而不是目标配置。报告包括：

- 目标格式和解析路径；
- 已识别、未识别和未使用的参数；
- 远程订阅、节点和 Provider 数量；
- 外部配置、规则集和输出统计；
- 安全档位和出站策略摘要；
- 脱敏错误和警告。

如果请求包含上传参数，诊断模式会抑制上传。响应禁止公共缓存，也不会返回订阅 URL、节点正文或稳定短哈希。

可视化入口：[`/inspect`](Diagnostics)。

## 外部完整规则：`ruleprepend` / `ruleappend`

外部配置 INI 示例：

```ini
[custom]
ruleprepend=https://example.com/first.list
ruleappend=https://example.com/last.yaml
```

它们只支持 `target=clash` 的非列表、非 Script 完整配置。详细顺序和失败行为见[规则与规则集](Rules-and-Rulesets)。

## IP 规则：`no-resolve`

INI：

```ini
ruleset=🎯 全球直连,clash-ipcidr:https://example.com/cn-ip.yaml,28800|no-resolve
```

TOML：

```toml
[[rulesets]]
group = "🎯 全球直连"
type = "clash-ipcidr"
ruleset = "https://example.com/cn-ip.yaml"
interval = 28800
options = ["no-resolve"]
```

它只作用于非 Script Clash/Mihomo `clash-ipcidr` 输出。其他规则类型或目标会忽略并记录警告。

## 安全档位

```toml
[security]
profile = "public"
allow_public_upload = false
```

`lan`、`public`、`strict` 控制请求方可访问的资源范围和上传权限。详见[安全与隐私](Security-and-Privacy)。

## 如何验证参数已经生效

1. 给原请求增加 `explain=true`。
2. 检查参数状态是 `applied`、`ignored`、`overridden` 还是未识别。
3. 去掉 `explain=true` 获取真实配置。
4. 检查生成的 Provider、规则或目标字段。
5. 在实际客户端更新配置。

HTTP 200 表示请求成功；参数是否生效还需结合诊断状态和生成结果确认。
