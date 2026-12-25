# 港中深许艺馨事件小红书公开帖子归档

本仓库整理并归档了 2026-12-25 在小红书网页版检索「华为 许艺馨」「许艺馨 跳楼」「华为 许艺馨 跳楼」三个关键词获取的公开帖子数据，包含去重后的结构化数据（JSON / CSV）以及每篇帖子的独立 Markdown 归档。

## 一、数据统计总览

| 指标 | 数值 | 说明 |
| --- | ---: | --- |
| 原始采集搜索卡片总数 | 850 | 华为 许艺馨 (260) + 许艺馨 跳楼 (295) + 华为 许艺馨 跳楼 (295) |
| 按 `note_id` 去重后总卡片数 | 606 | 跨关键词合并去重 |
| 过滤无关历史旧帖数 | 203 | 剔除非事件相关的早期/同名历史帖 |
| **最终保留事件相关独立帖子数** | **403** | 与 `data/posts.json`、`data/posts.csv`、`posts/*.md` 一一对应 |
| 其中：详情页全文已采集 (`accessible`) | 47 | 含完整正文、发布时间、点赞/收藏/评论数 |
| 其中：采集期间已删除/404 (`deleted_404`) | 9 | 点开详情页返回 404，保留搜索卡片字段 |
| 其中：仅采集搜索卡片 (`card_only`) | 347 | `detail_fetched: false`，保留标题/作者/时间/点赞/链接 |
| 采集时间戳 | `2026-12-25T03:15:00Z` | UTC 时间 |

## 二、事件概览与时间线（基于已采集公开帖子文本）

> 以下内容仅汇总自已采集的小红书公开帖子与校友/网友转述，不代表官方结论。

- **2026-07-17**：香港中文大学（深圳）经管学院官方账号发布毕业采访视频《SME毕业说·通关策 | 许艺馨》（[`6a59cdbb000000001e034b6d`](posts/6a59cdbb000000001e034b6d.md)），记录其会计学应届毕业、曾任羽毛球队队长及支教经历。
- **2026 年秋季**：许艺馨通过校招入职华为集团财经（深圳坂田），进入约 3 个月的试用期。
- **2026-12-24（平安夜）**：多篇公开帖子及搬运的家属/微信聊天记录称，许艺馨在员工宿舍 24 楼坠亡；相关聊天记录提及试用期疑遭带教冷暴力、言语否定、工作边缘化等问题。
- **2026-12-24 晚至 2026-12-25 上午**：小红书出现大量校友、同学及网友的悼念、追问与讨论帖，话题涵盖职场冷暴力、大厂校招生保护机制、优绩主义与原生家庭压力、校方撤下采访视频争议及校内联名信倡议等；同时多篇帖子反映原帖及高赞帖存在大范围删帖/404 与限流现象。

## 三、仓库目录结构

- `data/posts.json`：完整去重后的 403 条结构化数据（UTF-8 JSON）
- `data/posts.csv`：表格版数据（UTF-8 with BOM，便于 Excel 直接打开）
- `posts/<note_id>.md`：403 篇独立 Markdown 归档，与数据文件 1 对 1 对应，每篇均包含原帖链接与采集时间
- `README.md`：本说明与索引文档

## 四、重点详情帖索引（按点赞数排序，前 30 篇）

| 标题 | 作者 | 发布时间 | 点赞 | 收藏 | 评论 | 原帖 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [同样遭受职场80的应届生为其发声](posts/6b2d62a5000000002a010542.md) | momo | 编辑于 8小时前 广东 | 3810 (后续搜索卡片显示升至8829) | 589 | 821 | [原帖](https://www.xiaohongshu.com/explore/6b2d62a5000000002a010542) |
| [🕯️善良 体面不是被霸凌的理由](posts/6b2dc0a9000000000401a4b1.md) | 星星不说话 | 1小时前 广东 | 8415 | 339 | 500 | [原帖](https://www.xiaohongshu.com/explore/6b2dc0a9000000000401a4b1) |
| [星星老师🕯🕯🕯](posts/6b2d660a00000000280224ba.md) | 小红薯64804E79 | 编辑于 3小时前 广东 | 5730 | 163 | 254 | [原帖](https://www.xiaohongshu.com/explore/6b2d660a00000000280224ba) |
| [momo](posts/6b2d5ff1000000000401b40d.md) | momo | 编辑于 8小时前 北京 | 3697 | 262 | 346 | [原帖](https://www.xiaohongshu.com/explore/6b2d5ff1000000000401b40d) |
| [我也曾是许艺馨。](posts/6b2db8f1000000001201d50c.md) | slight smile | 2小时前 广东 | 3435 (搜索卡片) | 219 | 186 | [原帖](https://www.xiaohongshu.com/explore/6b2db8f1000000001201d50c) |
| [不喝乌龙茶-](posts/6b2d61f30000000015026bcd.md) | 不喝乌龙茶- | 编辑于 8小时前 阿联酋 | 3143 (搜索卡片) | 109 | 98 | [原帖](https://www.xiaohongshu.com/explore/6b2d61f30000000015026bcd) |
| [华为财经事件](posts/6b2d544a000000002a00577a.md) | jiaojiao | 9小时前 北京 | 2369 (搜索卡片) | 155 | 245 | [原帖](https://www.xiaohongshu.com/explore/6b2d544a000000002a00577a) |
| [我的小小避难所](posts/6b2db9c200000000290112d7.md) | 我的小小避难所 | 2小时前 重庆 | 2110 | 20 | 116 | [原帖](https://www.xiaohongshu.com/explore/6b2db9c200000000290112d7) |
| [晚安小许🕯️ 希望你在另一个世界明媚开心](posts/6b2db03c000000000c00ff2e.md) | moneysharp | 3小时前 广东 | 1720 | 42 | 102 | [原帖](https://www.xiaohongshu.com/explore/6b2db03c000000000c00ff2e) |
| [优绩主义下00后少年时代的提前破产](posts/6b2dbc63000000001203ae48.md) | T | 2小时前 山东 | 1719 (搜索卡片) | 119 | 146 | [原帖](https://www.xiaohongshu.com/explore/6b2dbc63000000001203ae48) |
| [为港中深学妹许艺馨感到痛心，平安夜不平安](posts/6b2d6036000000001203ecd5.md) | 小薇今天也很开心 | 编辑于 8小时前 美国 | 1603 | 155 | 128 | [原帖](https://www.xiaohongshu.com/explore/6b2d6036000000001203ecd5) |
| [华为许艺馨](posts/6b2dd6300000000033026fc0.md) | Claire在路上 | 37分钟前 | 1592 | 78 | 152 | [原帖](https://www.xiaohongshu.com/explore/6b2dd6300000000033026fc0) |
| [四年，四公里，生与死。](posts/6b2d65b100000000060248b5.md) | 蜩与学鸠唠嗑 | 8小时前 广东 | 1391 | 70 | 124 | [原帖](https://www.xiaohongshu.com/explore/6b2d65b100000000060248b5) |
| [能做事的做事，能发声的发声](posts/6b2dcde20000000026010810.md) | Vic.H | 1小时前 上海 | 1365 | 19 | 40 | [原帖](https://www.xiaohongshu.com/explore/6b2dcde20000000026010810) |
| [可悲可叹](posts/6b2d7e1800000000130095dd.md) | Sean_ | 编辑于 6小时前 墨西哥 | 1231 | 32 | 94 | [原帖](https://www.xiaohongshu.com/explore/6b2d7e1800000000130095dd) |
| [坚决反对职场霸凌](posts/6b2d7bef000000000d005e50.md) | To be or not to be | 6小时前 广东 | 1214 | 22 | 90 | [原帖](https://www.xiaohongshu.com/explore/6b2d7bef000000000d005e50) |
| [我不想自己手里的钞票成为行凶的陶片……](posts/6b2d5ebc0000000033025a0c.md) | 双下巴托臼 | 9小时前 四川 | 875 | 14 | 115 | [原帖](https://www.xiaohongshu.com/explore/6b2d5ebc0000000033025a0c) |
| [晚安，许艺馨](posts/6b2dbfaf000000000f031aa5.md) | EricWoo | 2小时前 | 846 | 74 | 54 | [原帖](https://www.xiaohongshu.com/explore/6b2dbfaf000000000f031aa5) |
| [很难过 希望在另一个世界安好](posts/6b2d6c6600000000250397f1.md) | 爱吃饭的喵🐱 | 8小时前 广东 | 789 | 54 | 41 | [原帖](https://www.xiaohongshu.com/explore/6b2d6c6600000000250397f1) |
| [不负故人，不负来者](posts/6b2dc7aa0000000009018b60.md) | 我是坩锅 | 1小时前 北京 | 706 | 23 | 0/未显示 | [原帖](https://www.xiaohongshu.com/explore/6b2dc7aa0000000009018b60) |
| [许艺馨](posts/6b2dcb7b0000000028010f00.md) | 帅哒被人砍 | 1小时前 广东 | 691 | 54 | 34 | [原帖](https://www.xiaohongshu.com/explore/6b2dcb7b0000000028010f00) |
| [🕯️愿学妹安息，但生者无法安心](posts/6b2db31b000000001600b019.md) | 要管理体重的小李（小鲤鱼妈版） | 3小时前 广东 | 508 | 14 | 7 | [原帖](https://www.xiaohongshu.com/explore/6b2db31b000000001600b019) |
| [不要在沉船上寻求升舱](posts/6b2d6491000000000d033f8f.md) | 西关巷内食牛杂 | 8小时前 加拿大 | 500 | 34 | 9 | [原帖](https://www.xiaohongshu.com/explore/6b2d6491000000000d033f8f) |
| [我们是千千万万个许艺馨](posts/6b2dc9830000000014020d79.md) | 素矢梨 | 1小时前 广东 | 489 | 11 | 13 | [原帖](https://www.xiaohongshu.com/explore/6b2dc9830000000014020d79) |
| [野🐶公司 压榨国人](posts/6b2db9f90000000028012b32.md) | 可乐叫话梅 | 编辑于 2小时前 | 458 | 8 | 3 | [原帖](https://www.xiaohongshu.com/explore/6b2db9f90000000028012b32) |
| [我不认为不优秀的人就应该去s](posts/6b2dce95000000001201c8d7.md) | 赵一婕律师 | 编辑于 1小时前 江西 | 440 | 14 | 12 | [原帖](https://www.xiaohongshu.com/explore/6b2dce95000000001201c8d7) |
| [倒放的色块](posts/6b2d661b000000000f02a822.md) | 倒放的色块 | 编辑于 8小时前 江苏 | 408 | 13 | 12 | [原帖](https://www.xiaohongshu.com/explore/6b2d661b000000000f02a822) |
| [许艺馨的事情](posts/6b2d6823000000000201e000.md) | momomomo | 8小时前 美国 | 392 | 7 | 12 | [原帖](https://www.xiaohongshu.com/explore/6b2d6823000000000201e000) |
| [老一辈的赶紧腾位置好吧](posts/6b2dbc89000000000401981d.md) | hhhhh | 编辑于 1小时前 四川 | 379 | 4 | 2 | [原帖](https://www.xiaohongshu.com/explore/6b2dbc89000000000401981d) |
| [我们不能再保持沉默了](posts/6b2d70e800000000280101e5.md) | 百分百恩格尔少女 | 7小时前 上海 | 368 | 7 | 27 | [原帖](https://www.xiaohongshu.com/explore/6b2d70e800000000280101e5) |

## 五、采集期间已删除 / 404 帖子列表（共 9 篇）

| 标题 | 作者 | 卡片点赞 | 原帖 |
| --- | --- | ---: | --- |
| [关于许艺馨这件事的一些思考](posts/6b2d955d000000001201f45e.md) | 原味甜筒冰淇淋 | 1000 | [原帖](https://www.xiaohongshu.com/explore/6b2d955d000000001201f45e) |
| [晚安 许艺馨](posts/6b2d8eeb000000001300690d.md) | 小狗与Pixy特调啡 | 720 | [原帖](https://www.xiaohongshu.com/explore/6b2d8eeb000000001300690d) |
| [🕯希望引起重视](posts/6b2d4ef0000000000b004302.md) | 冷不冷啊 | 498 | [原帖](https://www.xiaohongshu.com/explore/6b2d4ef0000000000b004302) |
| [馨哥](posts/6b2d6c83000000000f031970.md) | 尢 | 463 | [原帖](https://www.xiaohongshu.com/explore/6b2d6c83000000000f031970) |
| [许艺馨 RIP.](posts/6b2d6c78000000000b03bacd.md) | 等风来 | 404 | [原帖](https://www.xiaohongshu.com/explore/6b2d6c78000000000b03bacd) |
| [Say never,never give up,like a fire](posts/6b2dc2d0000000002a00667f.md) | 豆仔qvq | 372 | [原帖](https://www.xiaohongshu.com/explore/6b2dc2d0000000002a00667f) |
| [一个toxic的职场环境是真的会毁了一个人](posts/6b2d8805000000000a03ee74.md) | 朱古力可可小姐 | 355 | [原帖](https://www.xiaohongshu.com/explore/6b2d8805000000000a03ee74) |
| [RIP🕯️](posts/6b2d4cf8000000001401a161.md) | momo | 230 | [原帖](https://www.xiaohongshu.com/explore/6b2d4cf8000000001401a161) |
| [22岁许艺馨，需要我们查清真相](posts/6b2d540e000000001203d604.md) | Oli | 165 | [原帖](https://www.xiaohongshu.com/explore/6b2d540e000000001203d604) |

## 六、采集范围与限制说明

1. **数据来源**：小红书网页版（已登录会话）公开搜索结果，检索关键词为「华为 许艺馨」「许艺馨 跳楼」「华为 许艺馨 跳楼」，全程未触发验证码或滑块拦截。
2. **分页与长尾限制**：三个关键词分别向下滚动 12–15 轮，共采集 850 条搜索卡片；搜索结果尾部逐渐转为无关历史旧帖（已过滤 203 条），未触及固定页数上限，但因事件持续发酵，采集时间点之后仍有新帖不断产生。
3. **详情页抽样与 404 限制**：对 56 篇高赞/代表性帖子点开详情页，其中 47 篇成功提取完整正文与互动数据，9 篇在采集期间已返回 `404`（页面不存在/已删除）；其余 347 篇事件相关帖子保留搜索卡片字段并标注 `detail_fetched: false`。
