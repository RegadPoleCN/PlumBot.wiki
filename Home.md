# PlumBot 服主文档

PlumBot 把 Minecraft 服务器和 QQ / IM 群连起来：群消息进游戏、游戏聊天进群、群内申请白名单、卡片式图片消息。

这份 wiki 面向**服主与管理员**——会装插件、会改 yml、看得懂日志就够了，不需要读源码。

> 三端差异只在「装在哪、能干什么」，配置项与指令是完全一致的。先看下面的能力表，再挑你的平台入口。

---

## 从这里开始

按顺序走完三步就能跑起来，遇到岔路再点进对应页面。

| 步骤 | 做什么 | 看这篇 |
|---|---|---|
| **1. 装** | 把 jar 放进插件目录，启动一次生成配置 | [Paper/Spigot](Install-Paper-Spigot) · [Velocity](Install-Velocity) · [Hytale](Install-Hytale) |
| **2. 配** | 填 4 个必填项，接上机器人 | [接入与基础配置](Setup) |
| **3. 验** | 群里发 `/在线人数`，收到回复即通 | [故障排查](Troubleshooting) |

**4 个必填项**：`bot.type`、OneBot 地址、`groups`、`admins`。填完执行 `/plumbot reload`，不用重启服务器。

---

## 支持的平台

| 平台 | 最低版本 | 装在哪 | 数据目录 |
|---|---|---|---|
| Paper / Spigot | 1.13+ | `plugins/` | `plugins/PlumBot/` |
| Velocity | 3.5+ | `plugins/`（**仅代理端，后端服不装**） | `plugins/plumbot/` |
| Hytale | 0.5.3+ | `mods/` | `mods/RegadPole_PlumBot/` |

三端都要求 **JDK 25**。低于 25 会直接报 `UnsupportedClassVersionError`，没有别的表现。

---

## 平台能力速查

这张表是全文的锚点，其他页面只引用、不重复。

| 能力 | Paper/Spigot | Velocity | Hytale |
|---|---|---|---|
| 群消息转发到游戏 | ✅ | ✅ | ✅ |
| 游戏聊天转发到群 | ✅ | ✅ | ✅ |
| 白名单拦截登录 | ✅ | ✅ | ✅ |
| 进服 / 退服广播 | ✅ | ✅ | ✅ |
| 切服广播 | ❌ | ✅ | ❌ |
| 死亡 / 成就广播 | ✅ | ❌ | ❌ |
| TPS / MSPT 状态卡片 | ✅ | ❌ 返回「不支持」 | ✅ |
| 远程控制台 | ✅ | ✅ | ✅ |
| 机器人适配器 | OneBot / MiraiMC | OneBot / MiraiMC | **仅 OneBot** |
| 管理指令 | `/plumbot` | `/plumbot` | `/plumbot`（别名 `/pb`） |

标 ❌ 的能力开着也不会生效，也不报错——这是设计，不是故障。

---

## 全部页面

### 一、安装

| 页面 | 内容 |
|---|---|
| [安装 · Paper / Spigot](Install-Paper-Spigot) | 单服或群组服后端，能力最全 |
| [安装 · Velocity](Install-Velocity) | 只装在代理端，能广播切服 |
| [安装 · Hytale](Install-Hytale) | 装进 `mods/`，仅支持 OneBot |

### 二、配置与使用

| 页面 | 内容 |
|---|---|
| [接入与基础配置](Setup) | 机器人连接、群号、管理员、数据库 |
| [群内指令](Commands) | 玩家能用的指令 + 管理指令速查 |
| [白名单](Whitelist) | 绑定、审核、踢人、常见进不来 |
| [消息转发与广播](Forwarding) | 聊天互通、进服退服、死亡成就、敏感词 |
| [图片卡片渲染](Render) | 卡片开关、字体、头像、降级策略 |
| [远程控制台](Remote-Console) | 在群里执行控制台指令与权限边界 |

### 三、参考

| 页面 | 内容 |
|---|---|
| [配置项手册](Config-Reference) | 逐个配置项的含义、默认值、示例 |
| [故障排查](Troubleshooting) | 按现象索引：连不上、没消息、白名单不生效…… |

---

## 术语

| 词 | 含义 |
|---|---|
| **群会话** | 机器人工作的 QQ 群或频道，由 `groups` 指定 |
| **账号** | 申请白名单时用的 IM 账号（QQ 号），由 `admins` / 绑定表识别 |
| **绑定** | 「账号 ↔ 游戏 ID」的一条记录，白名单校验的依据 |
| **互通群** | 允许机器人收发消息的群，即 `groups` 列表 |
| **卡片** | PlumBot 渲染出来的图片消息，可被 `render.outputs` 逐项开关 |
| **降级** | 出图失败时自动改发纯文本，不丢消息 |

---

## 相关文档

- [开发者文档](https://github.com/RegadPoleCN/PlumBot/blob/v3/coding-docs/README.md)——架构、渲染管线、扩展开发
- [README](https://github.com/RegadPoleCN/PlumBot/blob/v3/README.md)——项目门面与快速开始
- [CHANGELOG](https://github.com/RegadPoleCN/PlumBot/blob/v3/CHANGELOG.md)——版本变更与升级说明

## 获取帮助

- 使用问题与交流：QQ 群 **825894832**
- 安全漏洞请勿公开 issue，按 [SECURITY.md](https://github.com/RegadPoleCN/PlumBot/blob/v3/SECURITY.md) 走私密渠道
