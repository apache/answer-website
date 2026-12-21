---
date: 2026-12-21
title: "Apache Answer 2.0.4 发布，让社区知识更容易被使用"
authors: [Robin]
category: Release
featured: true
image: 2026-12-21-cover@4x.png
description: "Apache Answer 2.0.4 让 AI 助手更容易找到社区里的相关讨论，支持在编辑器中翻译问题和回答草稿，并通过个人访问令牌控制脚本和 AI 助手的访问权限。"
---

过去，我们习惯于打开一个问答社区，搜索问题，阅读答案。

现在，越来越多的人开始直接向 AI 助手提问。对于一个积累了大量知识的社区来说，如何让这些知识在新的工作方式中继续发挥价值，是一个值得思考的问题。

在 **Apache Answer 2.0.4** 中，我们进一步完善了 MCP 支持，引入个人访问令牌，同时也在尝试通过 AI 翻译降低跨语言参与社区的门槛。

## 让 AI 助手更好地使用社区知识

同一个问题，提问者和回答者往往有不同的说法。有人问“为什么换了域名，旧帖里的图片就打不开了”，而社区里已有的讨论可能用的是“迁移后如何批量替换资源地址”。

在启用了向量搜索插件的社区中，通过模型上下文协议（MCP）接入的 AI 助手现在可以按语义查找相关讨论，再读取问题详情，核对原帖中的环境和条件，判断已有的解决办法是否适用。

一场有价值的讨论，往往是几个人一起完成的。有人花时间复现问题，有人提出解决办法，提问者又回来补充了验证结果。即使下一个遇到同样问题的人换了种问法，这些认真讨论、反复验证过的内容也值得被再次发现。

## 让每个人都能用熟悉的语言参与讨论

你有没有过这样的经历？在英文社区里读到一个问题，恰好知道答案，点开回复框，却因为不知道该怎么用英文把步骤讲清楚，最后还是关掉了页面。

社区管理员开启 AI 翻译后，你可以先用自己熟悉的语言写下问题或回答，再直接在编辑器里翻译草稿。发布前，你仍然可以逐句检查译文，尤其是容易引起歧义的技术术语和操作步骤。

## 让社区的访问和维护更加可控

如果你想用脚本定期整理社区里的热门问题，现在可以为它单独创建一个个人访问令牌，只授予所需的权限，设定有效期，等脚本停用时再撤销令牌。这项功能默认关闭，由社区管理员决定是否开启。

回到前面提到的域名迁移问题，管理员现在可以使用 `answer fix` 命令批量更新站点标识、头像和帖子中的旧地址。这样，过去那些靠一张截图才讲得明白的回答，搬家后也能继续帮到人。

---

## ✨ 新功能

- **个人访问令牌**。用户可为脚本或 AI 助手授予指定权限，通过 Bearer 认证以个人身份调用现有 REST 接口。令牌可设置有效期，也可随时撤销。 [#1686](https://github.com/apache/answer/pull/1686) · [@hgaol](https://github.com/hgaol)
- **草稿翻译**。提问和回答编辑器均新增 AI 翻译入口，管理员可在站点设置中开启或关闭。 [#1611](https://github.com/apache/answer/pull/1611) · [@hgaol](https://github.com/hgaol)
- **MCP 连接方式**。新增 Streamable HTTP，入口为 `POST /answer/api/v1/mcp`，同时保留 SSE。 [#1684](https://github.com/apache/answer/pull/1684) · [@shaktimaan00](https://github.com/shaktimaan00)
- **MCP 查询工具**。新增 `get_question_detail` 读取问题详情。启用 VectorSearch 插件后，外部客户端还可调用 `semantic_search`。 [#1683](https://github.com/apache/answer/pull/1683) [#1681](https://github.com/apache/answer/pull/1681) · [@shaktimaan00](https://github.com/shaktimaan00)
- **迁移工具**。`answer fix` 可替换站点标识、头像和帖子内容中的 URL 前缀，支持预览、限制处理条数和重复执行。 [#1600](https://github.com/apache/answer/pull/1600) · [@Octobug](https://github.com/Octobug)

## 🛠 体验改进

### 编辑与阅读

- 编辑器为空时也能用工具栏插入列表。 [#1629](https://github.com/apache/answer/pull/1629)
- 内容加载完成后再初始化插件，首次打开帖子就能看到渲染好的公式。 [#1664](https://github.com/apache/answer/pull/1664)
- 上传文件按登记的 MIME 类型返回，SVG 站点标识和徽章图标可正常显示。 [#1618](https://github.com/apache/answer/pull/1618)
- 扩展名为大写的附件也能正常下载。 [#1637](https://github.com/apache/answer/pull/1637)

### 搜索与通知

- `user:me` 只匹配自己的帖子，不再误匹配用户名以 `me` 开头的其他用户。 [#1666](https://github.com/apache/answer/pull/1666)
- 各语言版本的高级搜索提示都保留搜索运算符原文，方便直接复制。 [#1671](https://github.com/apache/answer/pull/1671)
- 提及用户名中带连字符或句点的用户时，对方能正常收到通知。 [#1655](https://github.com/apache/answer/pull/1655)
- 同一条通知标为已读时，未读数只减一次。 [#1644](https://github.com/apache/answer/pull/1644)

### 语言与时区

- 校验和提示信息会为 `pt_BR`、`es-MX` 等区域语言匹配最接近的已配置语言。校验信息首字母大写时也能正确处理多字节字符。 [#1651](https://github.com/apache/answer/pull/1651)
- 修订后台报错、审核理由、徽章描述和界面中的英文措辞，并补齐三条缺失的英文错误提示。 [#1607](https://github.com/apache/answer/pull/1607) · [#1672](https://github.com/apache/answer/pull/1672)
- 页面显示时间、服务端输出的 `<time datetime>` 属性及 JSON-LD 日期均采用请求指定的时区或站点时区，时区偏移符合 ISO 8601 规范。 [#1659](https://github.com/apache/answer/pull/1659) [#1670](https://github.com/apache/answer/pull/1670)

## 🔒 安全与稳定性

### 账号与访问权限

- 私有社区仅允许状态正常的账号读取内容。账号被暂停、停用或删除后，个人访问令牌自动撤销。
- 加强收藏、个人主页内容、关注关系、问题列表、受限问题、父问题、普通及语义搜索结果、非公开修订、声望和投票记录的可见性与权限检查。
- 外部登录跳转时，通过网址的片段部分传递短时有效的一次性代码，避免登录令牌出现在网址中。
- 通过登录表单收集凭据的连接器插件可使用 POST 提交跳转请求。 [#1612](https://github.com/apache/answer/pull/1612)
- 单次最多邀请 5 位用户，限制一次操作触发的通知数量。 [#1636](https://github.com/apache/answer/pull/1636)

### MCP 与插件

- MCP 搜索工具按 `page` 和 `page_size` 分页返回结果。 [#1685](https://github.com/apache/answer/pull/1685)
- MCP 工具支持文档列出的标签分隔符和字符串形式的数字参数，`top_k` 上限为 50。 [#1690](https://github.com/apache/answer/pull/1690)
- 修正 SSE 路径拼写，并将服务注册名统一为 `Apache Answer MCP Server`。
- Streamable HTTP 采用无状态模式，服务端不保留客户端会话。
- 启用或停用插件后，编辑器会随之更新。两个插件重复注册同一单例类型时，其他插件仍能继续加载。 [#1693](https://github.com/apache/answer/pull/1693)

### 文件处理与错误反馈

- 获取网站图标时设置超时，并拒绝过大的响应。 [#1656](https://github.com/apache/answer/pull/1656)
- 清理无关联的上传文件时，避免漏掉文件记录。 [#1635](https://github.com/apache/answer/pull/1635)
- 用较短内容覆盖文件时，清除旧文件尾部的残留内容。 [#1640](https://github.com/apache/answer/pull/1640)
- 问题、修订和验证码相关操作失败时，向调用方返回错误。 [#1647](https://github.com/apache/answer/pull/1647)
- 统计目录大小时，如果目录不存在，会返回错误，避免程序异常退出。 [#1660](https://github.com/apache/answer/pull/1660)

### 发布包与许可证

- 修正二进制发布包 `LICENSE` 中的 classnames 许可证链接，补齐遗漏的第三方许可证条目。 [#1700](https://github.com/apache/answer/pull/1700)

## 📦 升级提醒

本次发布修复了多处访问权限和登录相关的问题，建议使用 2.0.x 的社区升级到 **2.0.4**。

| 功能 | 升级时需要留意的事项 |
| --- | --- |
| MCP 的 SSE 连接 | 请将客户端中的旧路径 `/answer/api/v1/mcp/see` 更新为 `/answer/api/v1/mcp/sse`。 |
| 个人访问令牌 | 默认关闭。管理员可在 **Admin → Security** 开启，用户随后可在 **Settings → Personal access tokens** 创建和管理令牌。 |
| AI 翻译 | 管理员在站点设置中开启草稿翻译后，用户就能在提问和回答编辑器中使用。 |
| 迁移后的地址修复 | 请先停止 Answer 服务并备份数据库。运行 `answer fix` 时，先加上 `--dry-run` 预览变更，确认后再执行写入。数据量较大时，可用 `--limit` 分批处理。 |

## 🙌 感谢贡献者

感谢为 Apache Answer 2.0.4 贡献代码的每一位社区成员。

[@bfs2021](https://github.com/bfs2021)、[@breken-ai](https://github.com/breken-ai)、[@DanielAuerX](https://github.com/DanielAuerX)、[@farisbasha](https://github.com/farisbasha)、[@haosb](https://github.com/haosb)、[@hgaol](https://github.com/hgaol)、[@lhk0504](https://github.com/lhk0504)、[@LinkinStars](https://github.com/LinkinStars)、[@luhuadong](https://github.com/luhuadong)、[@MaxFreedomPollard](https://github.com/MaxFreedomPollard)、[@NUAAwqy](https://github.com/NUAAwqy)、[@Octobug](https://github.com/Octobug)、[@PDGGK](https://github.com/PDGGK)、[@renich](https://github.com/renich)、[@robinv8](https://github.com/robinv8)、[@rstrzelecki-inne-projekty](https://github.com/rstrzelecki-inne-projekty)、[@seiyab](https://github.com/seiyab)、[@shaktimaan00](https://github.com/shaktimaan00)、[@SiriusTL666](https://github.com/SiriusTL666)、[@sy-records](https://github.com/sy-records) 和 [@TastyHeadphones](https://github.com/TastyHeadphones)。

许多看似细小的修复，都始于有人愿意把自己遇到的问题仔细写下来。感谢每一位提交反馈、复现问题、审阅代码和测试候选版本的朋友，也感谢那些特意回到原帖，告诉大家「这个办法管用」的人。

[下载 Apache Answer 2.0.4](https://answer.apache.org/download) · [查看完整发布说明](https://github.com/apache/answer/releases/tag/v2.0.4) · [对比 2.0.3 与 2.0.4 的全部变更](https://github.com/apache/answer/compare/v2.0.3...v2.0.4)
