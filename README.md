# DataXAPI：给 AI 和开发者用的社媒、电商、AI 回答和搜索 API

想用程序或 AI 读小红书、抖音、公众号、视频号的公开数据？[DataXAPI](https://dataxapi.com/zh/?ref=gh-profile) 一把 Key 就能查，不用登录平台账号，也不用 Cookie。按次付费，每次 $0.0003 起，失败不扣费。[免费试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-profile)。

## 查商品价格、AI 回答和搜索结果

| 想查什么 | 从这里开始 |
|---|---|
| 淘宝、京东、1688、闲鱼、亚马逊、eBay 等平台的商品、价格和评价 | [电商数据 API 和比价脚本](https://github.com/data-x-api/ecommerce-data-api) 按平台和币种列出最低价和中位价，导出 CSV |
| 豆包、DeepSeek、元宝、千问、ChatGPT 等 AI 的回答里有没有提到你的品牌，引用了哪些网页 | [AI 回答和引用采集脚本](https://github.com/data-x-api/ai-answers-api) 导出回答全文，区分明确引用和仅列出的来源 |
| Google、必应搜索结果，网页转 Markdown，SEO 排名、外链和网站流量 | [搜索与 SEO 接口](https://dataxapi.com/zh/categories/search-seo/?ref=gh-profile) |

还可以查[应用和商家评价](https://dataxapi.com/zh/categories/apps-reviews/?ref=gh-profile)、[招聘职位和房源](https://dataxapi.com/zh/categories/jobs-real-estate/?ref=gh-profile)，或用 AI [生成图片和视频](https://dataxapi.com/zh/categories/ai-generation/?ref=gh-profile)。

## 现成的小工具，一个解决一件事

| 要办的事 | 仓库 |
|---|---|
| 每天盯小红书、抖音、公众号的同行，新发和涨幅推到飞书、企业微信、钉钉 | [social-media-monitor](https://github.com/data-x-api/social-media-monitor) |
| 小红书、B 站、抖音、快手、视频号、TikTok、YouTube 视频批量转文字，贴一批链接或给一个博主 / Bulk video transcripts | [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts) |
| 浏览器插件：打开网页点一下，导出抖音、小红书等 27 个平台的评论，视频转文字 | [comment-exporter-extension](https://github.com/data-x-api/comment-exporter-extension) |
| 用浏览器插件批量查小红书、抖音达人报价，导出 Excel | [influencer-rates-extension](https://github.com/data-x-api/influencer-rates-extension) |
| 在竞品网站打开插件，查 Facebook、Instagram、Google、TikTok 和 LinkedIn 广告，导出 Excel | [competitor-ads-extension](https://github.com/data-x-api/competitor-ads-extension) |
| 按词和按号核对公众号文章，批量导出 Markdown 和 CSV | [wechat-article-export](https://github.com/data-x-api/wechat-article-export) |
| 把微信公众号变成 RSS 订阅 | [wechat-rss](https://github.com/data-x-api/wechat-rss) |
| 让 Claude Code、Cursor 读小红书，不用登录和 Cookie | [xiaohongshu-mcp-no-login](https://github.com/data-x-api/xiaohongshu-mcp-no-login) |
| 让 Claude Code、Cursor 读公众号文章、阅读数和评论，不用扫码 | [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login) |
| 按关键词把小红书、抖音、B 站、微博等 15 个平台的内容和评论导成 CSV，MediaCrawler 停更后的替代 | [social-media-export](https://github.com/data-x-api/social-media-export) |
| 查某一天的微博热搜，抖音、知乎、B 站、快手的也有，免费下载 | [hot-search-archive](https://github.com/data-x-api/hot-search-archive) |
| youtube-transcript-api 在服务器上报 RequestBlocked、IpBlocked，改一行就好 / Fixes RequestBlocked and IpBlocked | [youtube-transcript-fallback](https://github.com/data-x-api/youtube-transcript-fallback) |
| 小红书按关键词搜笔记，再取同一篇的详情和评论，导出 CSV（英文） | [xiaohongshu-search-comments](https://github.com/data-x-api/xiaohongshu-search-comments) |
| 查抖音指数（巨量算数）关键词热度，导出 CSV | [douyin-index-api](https://github.com/data-x-api/douyin-index-api) |
| B 站视频评论和楼中楼回复导出成 CSV，不用登录 | [bilibili-comments-export](https://github.com/data-x-api/bilibili-comments-export) |
| 抖音博主主页的作品导出成 CSV，含点赞、评论、转发、收藏 | [douyin-user-videos-export](https://github.com/data-x-api/douyin-user-videos-export) |
| 抖音多条视频的评论和楼中楼回复批量导出成 CSV | [douyin-comments-export](https://github.com/data-x-api/douyin-comments-export) |
| 按视频号作品导出评论和回复，支持断点续取 | [wechat-channels-video-comments](https://github.com/data-x-api/wechat-channels-video-comments) |
| 导出 Reddit 原帖和讨论，保留回复层级和原文链接 | [reddit-thread-export](https://github.com/data-x-api/reddit-thread-export) |
| 查小红书蒲公英达人的报价和粉丝画像 | [pugongying-api](https://github.com/data-x-api/pugongying-api) |
| 找爆款选题、导评论、视频转文字、盯同行（技能合集） | [zimeiti-skills](https://github.com/data-x-api/zimeiti-skills) |

## 接进 AI 和工作流

- **MCP**（Claude、ChatGPT、Cursor 等）：`https://api.dataxapi.com/mcp`，说明在 [dataxapi-mcp](https://github.com/data-x-api/dataxapi-mcp)
- **Claude、Codex、DeepSeek Harness 插件**：[claude-dataxapi](https://github.com/data-x-api/claude-dataxapi)（`/plugin install dataxapi --marketplace data-x-api/claude-dataxapi`）、[codex-dataxapi](https://github.com/data-x-api/codex-dataxapi)（`codex plugin marketplace add data-x-api/codex-dataxapi`）、[dsh-dataxapi](https://github.com/data-x-api/dsh-dataxapi)，装上就有 MCP 和办事技能
- **Agent 技能**：`npx skills add data-x-api/skills`，见 [skills](https://github.com/data-x-api/skills)
- **工作流**：[Dify 插件](https://github.com/data-x-api/dify-plugin-dataxapi)、[n8n 节点](https://github.com/data-x-api/n8n-nodes-dataxapi)、[LangChain 工具](https://github.com/data-x-api/langchain-dataxapi)
- **SDK 和命令行**：`pip install dataxapi`、`npm install @dataxapi/sdk`、`npx dataxapi`，源码和文档在 [dataxapi](https://github.com/data-x-api/dataxapi)

## 按平台找接口

[抖音](https://github.com/data-x-api/douyin-api) · [小红书](https://github.com/data-x-api/xiaohongshu-api) · [微信公众号](https://github.com/data-x-api/wechat-api) · [视频号](https://github.com/data-x-api/wechat-channels-api) · [微博](https://github.com/data-x-api/weibo-api) · [B站](https://github.com/data-x-api/bilibili-api) · [知乎](https://github.com/data-x-api/zhihu-api) · [快手](https://github.com/data-x-api/kuaishou-api) · [TikTok](https://github.com/data-x-api/tiktok-api) · [X](https://github.com/data-x-api/x-twitter-api) · [YouTube](https://github.com/data-x-api/youtube-api) · [Reddit](https://github.com/data-x-api/reddit-api) · [Instagram](https://github.com/data-x-api/instagram-api) · [广告库](https://github.com/data-x-api/ad-library-api)

## English

DataXAPI is a social and market data API for AI agents and developers: Douyin, Xiaohongshu (RedNote), WeChat, TikTok, X, YouTube and more. Use the same key to compare product prices, track brand mentions and citations in AI answers, search the web or convert pages to Markdown. No platform login or cookies. Paid per call from $0.0003. Failed calls are free. [Free trial, up to 333 calls, no card](https://dataxapi.com/signin/?button=gh-profile) · [All endpoints](https://dataxapi.com/apis/?ref=gh-profile) · [MCP](https://dataxapi.com/mcp/?ref=gh-profile)

Questions: support@dataxapi.com
