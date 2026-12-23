# 抖音数据接口（Douyin API）：视频、评论、用户、热榜、星图、巨量算数

**抖音数据 API · 抖音评论采集 · 抖音视频数据接口 · 抖音用户主页 · 抖音热搜榜 · 星图达人数据 · 巨量算数指数。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-douyin-api) 的抖音接口示例：104 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新 key 自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-douyin-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-douyin-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-douyin-api)

## 接口清单

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [抖音视频搜索](https://okdata.online/zh/apis/douyin/videos/search/?src=gh-douyin-api) | 按关键词搜视频，带点赞、评论、转发和作者。 | $0.022 / 次 | `GET /v1/douyin/search/videos` |
| [抖音视频详情](https://okdata.online/zh/apis/douyin/videos/get/?src=gh-douyin-api) | 按 ID 或分享链接取一个视频：文案、数据、作者、音乐和话题。 | $0.0025 / 次 | `GET /v1/douyin/get/video` |
| [抖音视频评论](https://okdata.online/zh/apis/douyin/videos/comments/list/?src=gh-douyin-api) | 视频的一级评论，按最热排序（平台自己的顺序）。 | $0.0025 / 次 | `GET /v1/douyin/list/video_comments` |
| [抖音账号信息](https://okdata.online/zh/apis/douyin/users/get/?src=gh-douyin-api) | 账号的粉丝数、获赞数、作品数、简介和认证。 | $0.0025 / 次 | `GET /v1/douyin/get/user` |
| [抖音账号作品列表](https://okdata.online/zh/apis/douyin/users/videos/list/?src=gh-douyin-api) | 账号发布的视频，可按最新或最热排序，带数据。按最新排时，第一页最前面是账号置顶的视频（最多三条）；view=full 时用 ext.is_pinned 标出。 | $0.0025 / 次 | `GET /v1/douyin/list/user_videos` |
| [抖音热搜榜](https://okdata.online/zh/apis/douyin/trends/list/?src=gh-douyin-api) | 当前热搜榜，带排名和热度。 | $0.0025 / 次 | `GET /v1/douyin/list/trends` |
| [抖音星图达人搜索](https://okdata.online/zh/apis/douyin/xingtu/creators/search/?src=gh-douyin-api) | 在抖音官方达人广场「星图」按内容或昵称找达人，可按粉丝数、近期互动率和性别筛选。返回粉丝数、近 30 天互动率和播放中位数、内容类目，以及植入视频和定制视频的报价（元）。 | $0.005 / 次 | `GET /v1/douyin/search/xingtu_creators` |
| [抖音星图达人报价](https://okdata.online/zh/apis/douyin/xingtu/creators/rates/get/?src=gh-douyin-api) | 达人在星图上每种合作方式（植入视频、定制视频等）的报价（元）、是否开放接单和结算方式。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_rate` |
| [抖音评论回复](https://okdata.online/zh/apis/douyin/comments/replies/list/?src=gh-douyin-api) | 按一级评论 ID 和所在视频 ID 取评论下的回复，一页一页取：内容、回复者、点赞、发布时间和 IP 属地。评论不存在时和没有回复一样，返回空结果，不报 404。 | $0.0025 / 次 | `GET /v1/douyin/list/comment_replies` |
| [抖音话题视频](https://okdata.online/zh/apis/douyin/hashtags/videos/list/?src=gh-douyin-api) | 按话题 ID 取带这个话题的视频，可按抖音综合排序、最多点赞或最新发布：文案、作者、点赞、评论、分享、收藏和发布时间。 | $0.0025 / 次 | `GET /v1/douyin/list/hashtag_videos` |
| [抖音账号搜索](https://okdata.online/zh/apis/douyin/users/search/?src=gh-douyin-api) | 按关键词找抖音账号，每页约 30 个：账号 ID（douyin.users.get 用的 sec_uid）、名称、头像、粉丝数、作品数和获赞总数。这里没有简介和认证，账号信息接口里有。 | $0.0025 / 次 | `GET /v1/douyin/search/users` |
| [抖音视频播放量](https://okdata.online/zh/apis/douyin/videos/metrics/?src=gh-douyin-api) | 按 ID 或链接取一条视频此刻的数字：播放、点赞和分享。播放数是抖音多数接口不给的。不返回视频的其他信息；published_at 由视频 ID 推出（误差在一分钟内）。 | $0.0025 / 次 | `GET /v1/douyin/metrics/video` |
| [抖音相关视频](https://okdata.online/zh/apis/douyin/videos/related/?src=gh-douyin-api) | 按视频 ID 取抖音在这条视频旁推荐的相关视频，一次约 10 条：文案、作者、点赞、评论、分享和收藏。推荐每次可能不同；不存在的视频 ID 也会得到一批无关的推荐。 | $0.0025 / 次 | `GET /v1/douyin/related/videos` |
| [抖音视频榜](https://okdata.online/zh/apis/douyin/videos/trending/?src=gh-douyin-api) | 抖音近 24 小时的视频榜之一：低粉爆款、高点赞率、高完播率、高涨粉率或视频总榜。每条带文案、播放、点赞、作者名称和粉丝数，以及这条视频带来的新粉丝。 | $0.0025 / 次 | `GET /v1/douyin/trending/videos` |
| [抖音搜索框联想词](https://okdata.online/zh/apis/douyin/keywords/related/?src=gh-douyin-api) | 在抖音搜索框输入一个词时下拉给出的联想词（自动补全），按抖音列出的顺序，一次约 10 个。只有词和名次，没有指数。没有联想词时返回空列表。 | $0.022 / 次 | `GET /v1/douyin/related/keywords` |
| [抖音巨量算数品牌指数趋势](https://okdata.online/zh/apis/douyin/index/brands/history/?src=gh-douyin-api) | 按品牌名和起止日期取品牌在抖音上逐日的搜索指数、内容指数和传播指数（巨量算数），带品牌所属行业。指数是平台算出的分，不是次数。日期是中国时间的自然日。 | $0.0025 / 次 | `GET /v1/douyin/history/index_brand` |
| [抖音巨量算数品牌指数对比](https://okdata.online/zh/apis/douyin/index/brands/metrics/?src=gh-douyin-api) | 按品牌名和起止日期取品牌在抖音上搜索、内容、传播指数的日均值（巨量算数），并带同行业全部品牌和前 3、5、10、15、30 名品牌的均值作对照。指数是平台算出的分，不是次数。 | $0.0025 / 次 | `GET /v1/douyin/metrics/index_brand` |
| [抖音巨量算数达人热门视频](https://okdata.online/zh/apis/douyin/index/creators/videos/list/?src=gh-douyin-api) | 按抖音账号的数字 ID 和起止日期（最多 30 天）取巨量算数给的这个账号的热门视频，最多 20 条，按点赞从高到低：文案、链接、发布日期、点赞、评论、分享和带来的新粉丝。工具多从时间段最后一两天发布的视频里挑，要看哪天就把截止日期设到那天。只有一页，没有播放数。 | $0.0025 / 次 | `GET /v1/douyin/list/index_creator_videos` |
| [抖音巨量算数达人粉丝画像](https://okdata.online/zh/apis/douyin/index/creators/audience/get/?src=gh-douyin-api) | 按抖音账号的数字 ID 取巨量算数给的粉丝画像：性别、年龄、省份、城市（全部城市）、城市等级、手机品牌和兴趣各段的占比。不限星图达人，粉丝够多的账号都有；只给占比，不给人数。 | $0.0025 / 次 | `GET /v1/douyin/get/index_creator_audience` |
| [抖音巨量算数达人核心指标](https://okdata.online/zh/apis/douyin/index/creators/metrics/?src=gh-douyin-api) | 按抖音账号的数字 ID 取巨量算数给的近一周和近一个月日均新增点赞、分享、评论和关注，以及各自和上一周期相比的变化。关注数是平台口径，比粉丝净增大。平台没有数据的账号返回“不存在”。 | $0.0025 / 次 | `GET /v1/douyin/metrics/index_creator` |
| [抖音巨量算数关键词人群画像](https://okdata.online/zh/apis/douyin/index/keywords/audience/get/?src=gh-douyin-api) | 按关键词和起止日期取抖音上关注这个词的人群画像（巨量算数）：年龄、性别、省份、城市、城市等级和兴趣各段的占比和 TGI。 | $0.0025 / 次 | `GET /v1/douyin/get/index_keyword_audience` |
| [抖音巨量算数关键词热度趋势](https://okdata.online/zh/apis/douyin/index/keywords/history/?src=gh-douyin-api) | 按一个关键词或一次最多 5 个关键词加起止日期，取每个词在抖音上逐日的搜索指数和综合指数（巨量算数，即抖音指数），本期、上期和去年同期的日均值放在 ext 里（view=full 时返回；指数没有那段时间的数据时为 null）。指数还没出的日子（一般是最近一两天）为 null。指数是平台算出的分，不是次数。每个有数的词返回一条，平台没收录的词不在返回里。 | $0.007 / 次 | `GET /v1/douyin/history/index_keyword` |
| [抖音巨量算数关联词](https://okdata.online/zh/apis/douyin/index/keywords/related/?src=gh-douyin-api) | 按关键词取它在抖音上某一周的关联词（巨量算数）：一起被搜索的词和视频里一起出现的词，各带相关度、相关度名次、搜索指数和综合指数。一次约 170 个：先是一起被搜的词，再是视频里一起出现的词，每组按名次排（1 最相关；平台给的名次可能跳号）。指数是平台算出的分，不是次数。 | $0.0025 / 次 | `GET /v1/douyin/related/index_keywords` |
| [抖音巨量算数实时热点](https://okdata.online/zh/apis/douyin/index/trends/list/?src=gh-douyin-api) | 巨量算数的实时热点榜或飙升热点榜，各约 30 条：名次、热点和热点指数（热度）。热点指数是平台算出的分，不是次数。board=keywords 给它的 20 个热门关键词，带指数（热度），增长在 ext 里；board=recommended 给它推荐的几个词，没有指数。 | $0.0025 / 次 | `GET /v1/douyin/list/index_trends` |
| [抖音巨量算数关键词热门视频](https://okdata.online/zh/apis/douyin/index/videos/search/?src=gh-douyin-api) | 按关键词取巨量算数给出的视频指数最高的 20 条视频：文案、链接、作者昵称、头像和粉丝数、点赞、视频指数和发布时间。只有一页；没有作者 ID（douyin.videos.get 里有）。 | $0.0025 / 次 | `GET /v1/douyin/search/index_videos` |
| [抖音达人互动与粉丝趋势](https://okdata.online/zh/apis/douyin/users/history/?src=gh-douyin-api) | 按抖音账号的数字 ID 取最近 7 天或 30 天的变化（巨量算数）：净增粉丝、新增点赞、评论、分享和作品数，各自和上一周期相比的变化，以及现在的总数。一次最多 5 个账号（其中一个不存在，整批都取不到）。给的是一个周期的合计，不是逐日序列。 | $0.0025 / 次 | `GET /v1/douyin/history/user` |
| [抖音星图达人资料](https://okdata.online/zh/apis/douyin/xingtu/creators/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人在星图上的资料：昵称、头像、所在地、性别、粉丝数和内容类目。取一个时带抖音账号 ID（sec_uid）、抖音号、签约机构和内容标签；一次取多个（最多 50 个）时改为带植入和定制视频报价、预期 CPM（元）和预估播放量。 | $0.005 / 次 | `GET /v1/douyin/get/xingtu_creator` |
| [抖音星图达人粉丝画像](https://okdata.online/zh/apis/douyin/xingtu/creators/audience/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人的粉丝画像：性别、年龄、省份、城市（前十）、城市等级、兴趣、手机品牌、八大人群、消费品类和客单价各段的人数和占比，以及星图最近一次统计的时间。占比是这一段的人数除以所列各段的合计。 | $0.005 / 次 | `GET /v1/douyin/get/xingtu_creator_audience` |
| [抖音星图达人传播数据](https://okdata.online/zh/apis/douyin/xingtu/creators/metrics/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人近 30 天或 90 天视频的传播数据：视频数、播放中位数、平均点赞评论分享、互动率和完播率及其排名，以及预期千次播放成本和单次互动成本（元）。数据算的是全部视频，星图不单给商单视频的数。 | $0.005 / 次 | `GET /v1/douyin/metrics/xingtu_creator` |
| [抖音星图达人作品表现](https://okdata.online/zh/apis/douyin/xingtu/creators/videos/list/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人的视频，从新到旧，每页 20 条，带星图给的数据：播放、点赞、评论、完播率、互动率和时长。商单和日常视频混在一起，不做标注。达人不存在时和没有作品一样，返回空结果。 | $0.005 / 次 | `GET /v1/douyin/list/xingtu_creator_videos` |
| [抖音星图达人内容热词](https://okdata.online/zh/apis/douyin/xingtu/creators/keywords/get/?src=gh-douyin-api) | 按星图达人 ID 取星图从这位抖音达人少量近期视频里提出的词，最多约 20 个，每个带出现次数（通常是个位数）。这些词常只来自一两条视频，可能是商单，不代表达人的整体内容；看内容方向请用内容分布接口。 | $0.0025 / 次 | `GET /v1/douyin/get/xingtu_creator_keyword` |
| [抖音星图达人星图指数](https://okdata.online/zh/apis/douyin/xingtu/creators/scores/get/?src=gh-douyin-api) | 按星图达人 ID 取星图给这位抖音达人的六项指数：星图指数（综合）和传播、种草、转化、合作、性价比五个分项，每项带得分、同类达人平均分、名次和名次所在的前百分比。 | $0.009 / 次 | `GET /v1/douyin/get/xingtu_creator_score` |
| [抖音星图达人内容分布](https://okdata.online/zh/apis/douyin/xingtu/creators/content_mix/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人近期视频的内容分类：每一类的视频数和占比，用来看达人的内容是否集中在某个品类。 | $0.005 / 次 | `GET /v1/douyin/get/xingtu_creator_content_mix` |
| [抖音星图达人转化能力](https://okdata.online/zh/apis/douyin/xingtu/creators/conversion/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人带货视频的转化数据：相关视频数和播放中位数、推荐商品数，以及销售额、千次播放成交额、商品价格、点击成本、组件点击次数和点击率所在的区间。区间是星图给的文字，不是精确值；很多达人（包括带货多的）没有区间，完全没有带货数据的达人返回“不存在”。 | $0.005 / 次 | `GET /v1/douyin/get/xingtu_creator_conversion` |
| [抖音星图营销活动日历](https://okdata.online/zh/apis/douyin/xingtu/campaigns/list/?src=gh-douyin-api) | 取星图营销日历上和一段时间有交集的活动：平台大事件、电商节点、情绪节点、创意营销和行业活动，每个带名称、介绍、类型、阶段、招商期和活动期。一次给全。 | $0.005 / 次 | `GET /v1/douyin/list/xingtu_campaigns` |
| [抖音星图视频数据报告](https://okdata.online/zh/apis/douyin/xingtu/videos/get/?src=gh-douyin-api) | 按视频 ID 或链接取星图对一条抖音视频的数据报告：播放、点赞、评论、分享和收藏，加上完播率、互动率、时长、作者粉丝数和作者的星图达人 ID（可接着查达人数据）。只有星图收录的视频才有，多是星图达人的视频。 | $0.005 / 次 | `GET /v1/douyin/get/xingtu_video` |
| [抖音星图达人评论热词](https://okdata.online/zh/apis/douyin/xingtu/creators/comment_keywords/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人视频评论区里最常出现的词，最多 30 个，每个带星图给的热度（越高说明提到它的评论越多），不含表情。看的是观众在聊什么；视频本身讲什么请看内容热词。 | $0.0025 / 次 | `GET /v1/douyin/get/xingtu_creator_comment_keyword` |
| [抖音星图达人转化视频](https://okdata.online/zh/apis/douyin/xingtu/creators/conversion_videos/list/?src=gh-douyin-api) | 按星图达人 ID 取星图记为有转化的这位抖音达人的视频，每页 10 条：播放、点赞、评论、完播率、互动率和时长，以及星图给每条的成交额区间、GPM、组件点击数和点击率。很多达人没有或只有几条。 | $0.005 / 次 | `GET /v1/douyin/list/xingtu_creator_conversion_videos` |
| [抖音星图相似达人](https://okdata.online/zh/apis/douyin/xingtu/creators/similar/?src=gh-douyin-api) | 按星图达人 ID 取星图认为和这位抖音达人相似的达人，最多 12 位，可按综合、内容、粉丝或商业能力来找。每位带昵称、头像、所在地、性别、粉丝数、类目、预估播放和预期 CPM（元），以及星图给的相似理由。一次给全。 | $0.0035 / 次 | `GET /v1/douyin/related/xingtu_creators` |
| [抖音星图达人榜](https://okdata.online/zh/apis/douyin/xingtu/creators/trending/?src=gh-douyin-api) | 取星图品牌种草榜上某个行业本周或本月的前 5 位抖音达人，可选品牌优选榜、投流榜、高潜榜、带货榜和 A3 种草榜。每位带名次、上期名次、榜单分、粉丝数、平均播放、预期 CPM（元）、完成订单数区间和复购率区间。 | $0.0025 / 次 | `GET /v1/douyin/trending/xingtu_creators` |
| [抖音星图营销活动详情](https://okdata.online/zh/apis/douyin/xingtu/campaigns/get/?src=gh-douyin-api) | 按营销日历里的活动 ID 取星图上的一个活动：名称、介绍、类型、阶段、招商期和活动期，以及招商权益档位和活动方案链接。 | $0.0025 / 次 | `GET /v1/douyin/get/xingtu_campaign` |
| [抖音直播间信息](https://okdata.online/zh/apis/douyin/live/rooms/get/?src=gh-douyin-api) | 按直播间号或 live.douyin.com 链接取抖音直播间此刻的情况：是否在播、标题、主播、开播时间、当前在线人数、累计观看人数、点赞数、小黄车里的商品数和封面。没在播的直播间返回 status 为 offline。 | $0.0025 / 次 | `GET /v1/douyin/live/rooms/get` |
| [抖音账号开播状态](https://okdata.online/zh/apis/douyin/live/users/get/?src=gh-douyin-api) | 按账号 ID（sec_uid）或主页链接查抖音账号此刻是否在直播。在播时带直播间号和链接、标题、开播时间、当前在线和累计观看人数、封面；点赞和小黄车商品数在 douyin.live.rooms.get 里。没在播时返回 status 为 offline 和账号信息。 | $0.005 / 次 | `GET /v1/douyin/live/users/get` |
| [抖音直播达人榜](https://okdata.online/zh/apis/douyin/live/streamers/trending/?src=gh-douyin-api) | 星图发布的抖音直播达人榜，可选最新一期的日榜、周榜或月榜，每榜 100 位：按商品类目的带货榜（销售额和 GPM 区间、带货商品数）、娱乐和游戏主播的头部榜（场次、场均观看、互动率），以及涨粉最快的黑马榜（涨粉数）。每位带名次、昵称、头像、粉丝数和星图达人 ID（可传给 douyin.xingtu.creators.get）。 | $0.007 / 次 | `GET /v1/douyin/live/streamers/trending` |
| [抖音主播直播数据](https://okdata.online/zh/apis/douyin/live/streamers/metrics/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音主播近 30 天或 90 天的直播数据：直播场次，以及平均每场的观看次数、观看人数、平均和最高同时在线、观众停留秒数和互动率；带货的还有场均销售额和 GPM 区间、所卖商品的平均价格和商品数。可以只看带货、游戏或其他类型的场次。 | $0.045 / 次 | `GET /v1/douyin/live/streamers/metrics` |
| [抖音图文搜索](https://okdata.online/zh/apis/douyin/image_posts/search/?src=gh-douyin-api) | 按关键词搜抖音图文（多图轮播）：文案、全部图片、点赞、评论、分享和收藏、作者和话题。视频搜索不含这类内容。 | $0.045 / 次 | `GET /v1/douyin/image_posts/search` |
| [抖音视频转文字](https://okdata.online/zh/apis/douyin/videos/transcript/get/?src=gh-douyin-api) | 按视频 ID 或分享链接取抖音视频里说的话：全文和带时间的分段，由语音识别从视频声音转写。支持 30 分钟以内的视频，更长的会被拒绝。同一个视频再次查询直接返回已转好的文字。 | $0.06 / 次 | `GET /v1/douyin/get/video_transcript` |
| [抖音视频画面文字](https://okdata.online/zh/apis/douyin/videos/screen_text/get/?src=gh-douyin-api) | 按视频 ID 读出抖音视频画面上出现的文字：烧录字幕、花字和标题，从画面中抽帧读取（每 2 秒一帧；更长的视频均匀取 60 帧），带出现时间，重复的合并。说的话请用 douyin.videos.transcript.get。再次查询直接返回已读好的文字。 | $0.016 / 次 | `GET /v1/douyin/videos/screen_text/get` |
| [抖音话题搜索](https://okdata.online/zh/apis/douyin/hashtags/search/?src=gh-douyin-api) | 按关键词搜抖音 #话题#，每页约 20 个：话题 ID（douyin.hashtags.videos.list 直接用）、名称、简介、播放量和参与人数。 | $0.022 / 次 | `GET /v1/douyin/search/hashtags` |
| [抖音音乐搜索](https://okdata.online/zh/apis/douyin/music/search/?src=gh-douyin-api) | 按关键词搜抖音视频用的音乐和原声，每页约 10 首：音乐 ID、标题、作者、时长、封面、音频地址和使用它的作品数。 | $0.022 / 次 | `GET /v1/douyin/search/music` |
| [抖音音乐详情](https://okdata.online/zh/apis/douyin/music/get/?src=gh-douyin-api) | 按音乐 ID 取一首抖音音乐或原声：标题、作者、专辑、时长、封面、音频地址、是否原声和使用它的作品数。 | $0.0025 / 次 | `GET /v1/douyin/get/music` |
| [抖音视频/图集文件地址](https://okdata.online/zh/apis/douyin/videos/media/get/?src=gh-douyin-api) | 按作品 ID 或分享链接取抖音作品的文件地址：视频的各个清晰度（宽高、码率、大小；不需要 Referer 的 CDN 链接排在前面），视频自带的原声音频，或图集的全部图片，以及封面和时长。链接会过期，多数几小时内失效，请拿到后尽快下载。 | $0.0025 / 次 | `GET /v1/douyin/get/video_media` |
| [抖音热点榜](https://okdata.online/zh/apis/douyin/hotspots/list/?src=gh-douyin-api) | 抖音热点榜之一，每几分钟更新：热点总榜、上升热点榜、挑战热榜、近 24 小时搜索热榜、搜索飙升榜、热门内容词，或某个城市的热点榜。每条带排名、名称和热度（搜索类榜单为搜索量）。 | $0.0025 / 次 | `GET /v1/douyin/hotspots/list` |
| [抖音话题热榜](https://okdata.online/zh/apis/douyin/hashtags/trending/?src=gh-douyin-api) | 抖音近 24 小时话题热榜，按热度排，或（board=rising）上升最快的话题：话题 ID 和名称、总播放、投稿数、榜单热度值和平均每条播放。 | $0.0025 / 次 | `GET /v1/douyin/hashtags/trending` |
| [抖音热门账号榜](https://okdata.online/zh/apis/douyin/users/trending/?src=gh-douyin-api) | 抖音近 24 小时热门账号榜：账号 ID（douyin.users.get 用的 sec_uid）、名称、头像、粉丝、获赞总数和作品数，以及新增粉丝和新增点赞。 | $0.0025 / 次 | `GET /v1/douyin/users/trending` |
| [抖音音乐榜](https://okdata.online/zh/apis/douyin/music/trending/?src=gh-douyin-api) | 抖音热歌榜，按榜单顺序，约 50 首：音乐 ID、歌名、歌手、时长、封面和音频链接，榜单热度在 ext 里。 | $0.0025 / 次 | `GET /v1/douyin/music/trending` |
| [抖音音乐下的视频](https://okdata.online/zh/apis/douyin/music/videos/list/?src=gh-douyin-api) | 按音乐 ID 取使用这段音乐的视频，按抖音的顺序：文案、作者、点赞、评论、分享、收藏和发布时间。 | $0.0025 / 次 | `GET /v1/douyin/music/videos/list` |
| [抖音合集详情](https://okdata.online/zh/apis/douyin/mixes/get/?src=gh-douyin-api) | 按合集 ID 取一个合集：名称、简介、封面、已更新集数、总播放、收藏、作者，以及创建和最近更新时间。 | $0.0025 / 次 | `GET /v1/douyin/mixes/get` |
| [抖音合集视频](https://okdata.online/zh/apis/douyin/mixes/videos/list/?src=gh-douyin-api) | 按合集 ID 取合集里的视频，从第一集起：文案、作者、点赞、评论、分享、收藏和发布时间。 | $0.0025 / 次 | `GET /v1/douyin/mixes/videos/list` |
| [抖音短剧详情](https://okdata.online/zh/apis/douyin/series/get/?src=gh-douyin-api) | 按短剧 ID 取一部短剧：剧名、简介、封面、已更新集数和总集数、总播放、收藏、出品账号，以及创建和最近更新时间。 | $0.0025 / 次 | `GET /v1/douyin/series/get` |
| [抖音短剧分集](https://okdata.online/zh/apis/douyin/series/videos/list/?src=gh-douyin-api) | 按短剧 ID 取短剧的分集视频，从第一集起：文案、点赞、评论、分享、收藏和发布时间。平台不公开的付费集不在其中。 | $0.0025 / 次 | `GET /v1/douyin/series/videos/list` |
| [抖音视频评论关键词](https://okdata.online/zh/apis/douyin/videos/comment_keywords/list/?src=gh-douyin-api) | 按视频 ID 取这条抖音视频评论里出现最多的词，按权重从高到低，取自抖音热点宝的统计：每个词带权重。不含评论原文，评论用 douyin.videos.comments.list 取。 | $0.0025 / 次 | `GET /v1/douyin/list/video_comment_keywords` |
| [抖音视频弹幕](https://okdata.online/zh/apis/douyin/videos/danmaku/list/?src=gh-douyin-api) | 按视频 ID 取抖音视频的弹幕，从新到旧，一页一页取：弹幕内容、出现在视频第几秒、点赞数和发送时间，不含发送者。 | $0.0025 / 次 | `GET /v1/douyin/list/video_danmaku` |
| [抖音热门道具榜](https://okdata.online/zh/apis/douyin/props/trending/?src=gh-douyin-api) | 抖音创作者中心的热门道具榜，每榜 20 个：道具名称，ext 里有道具 ID、用它发布的视频数、拍摄次数、曝光、点赞和收藏；热度是这些视频的播放量。可按类目筛选，按播放、投稿、曝光或收藏排序，看近一天、一周或一个月。 | $0.0025 / 次 | `GET /v1/douyin/trending/props` |
| [抖音品牌热榜](https://okdata.online/zh/apis/douyin/brands/trending/?src=gh-douyin-api) | 按类目取抖音品牌热榜，每榜 30 个品牌，按热度排：排名、品牌名和热度，以及热度和排名的变化、logo 和品牌的抖音官方账号（有的话：url，以及 ext.account_id，即 douyin.users.get 用的 sec_uid）。 | $0.0025 / 次 | `GET /v1/douyin/trending/brands` |
| [抖音话题详情](https://okdata.online/zh/apis/douyin/hashtags/get/?src=gh-douyin-api) | 按话题 ID 取一个抖音话题：名称、简介、总播放量、参与人数和封面；话题下的视频用 douyin.hashtags.videos.list 取。 | $0.0025 / 次 | `GET /v1/douyin/get/hashtag` |
| [抖音账号的短剧](https://okdata.online/zh/apis/douyin/users/series/list/?src=gh-douyin-api) | 取一个抖音账号发布的短剧：每部的 ID、名称、简介、封面、已更新集数和总集数、播放量、状态和创建时间。每部的剧集用 douyin.series.videos.list 取。 | $0.0025 / 次 | `GET /v1/douyin/list/user_series` |
| [抖音账号的合集](https://okdata.online/zh/apis/douyin/users/mixes/list/?src=gh-douyin-api) | 取一个抖音账号建的合集：每个合集的 ID、名称、简介、封面、集数、播放量，以及创建和最近更新时间。合集里的视频用 douyin.mixes.videos.list 取。 | $0.0025 / 次 | `GET /v1/douyin/list/user_mixes` |
| [抖音推荐视频](https://okdata.online/zh/apis/douyin/videos/recommended/list/?src=gh-douyin-api) | 抖音网页版首页或某个频道（美食、音乐、二次元、游戏、知识）推荐的视频，每翻一页换一批：文案、作者、点赞、评论、分享、收藏和发布时间。推荐不针对个人，是抖音给未登录访客看的内容。 | $0.0025 / 次 | `GET /v1/douyin/list/recommended_videos` |
| [抖音巨量算数相似达人](https://okdata.online/zh/apis/douyin/index/creators/similar/?src=gh-douyin-api) | 按抖音数字 uid 取巨量算数给出的相似达人，最多 20 位，最像的在前：昵称、头像、账号 ID（sec_uid）和主页链接、抖音号、粉丝数和内容类目，获赞和作品数在 ext 里。 | $0.0035 / 次 | `GET /v1/douyin/related/index_creators` |
| [抖音账号粉丝爱看的话题](https://okdata.online/zh/apis/douyin/users/fans/interest_topics/list/?src=gh-douyin-api) | 取一个抖音账号的粉丝近 3 天最爱看的话题，取自抖音热点宝的粉丝画像：20 个话题，带话题 ID、名称、总播放和投稿数，ext 里有平均每条播放、封面和创建时间。是整个粉丝群体的统计，不列出、也不含任何粉丝。 | $0.0025 / 次 | `GET /v1/douyin/list/user_fan_interest_topics` |
| [抖音账号粉丝还关注的账号](https://okdata.online/zh/apis/douyin/users/fans/interest_accounts/list/?src=gh-douyin-api) | 取一个抖音账号的粉丝还关注最多的账号，取自抖音热点宝的粉丝画像：20 个账号，带账号 ID（sec_uid）、昵称、头像、粉丝数、获赞数和作品数，ext 里有近期新增粉丝和新增点赞。是整个粉丝群体的统计，不列出、也不含任何粉丝。 | $0.0025 / 次 | `GET /v1/douyin/list/user_fan_interest_accounts` |
| [抖音账号粉丝搜索的词](https://okdata.online/zh/apis/douyin/users/fans/interest_searches/list/?src=gh-douyin-api) | 取一个抖音账号的粉丝近 3 天在抖音上搜得最多的词，取自热点宝的粉丝画像：最多 100 个搜索词，每个带热度。是整个粉丝群体的统计，不列出、也不含任何粉丝。 | $0.0025 / 次 | `GET /v1/douyin/list/user_fan_interest_searches` |
| [抖音视频逐日数据](https://okdata.online/zh/apis/douyin/videos/history/?src=gh-douyin-api) | 按视频 ID 取一条抖音视频发布后前 30 天每天新增的数据（较新的视频取到报告已有的最近一天，通常是一两天前），取自巨量星图的视频报告：ext.days 里是每天的播放、有效播放、点赞、评论、分享、收藏和互动数（点赞、评论、分享之和），当天的互动率和完播率（小数），以及热度值。每天的数是当天新增的，当天有评论被删时评论数会是负数。published_at 是视频上传时间，由视频 ID 推出。不含视频的累计总数，总数用 douyin.videos.get 或 douyin.videos.metrics 取。 | $0.007 / 次 | `GET /v1/douyin/history/video` |
| [抖音巨量算数视频数据](https://okdata.online/zh/apis/douyin/videos/index/?src=gh-douyin-api) | 按视频 ID 和起止日期（最多 30 天）取一条抖音视频在巨量算数的数据：ext.days 是每天的指数、点赞、评论和分享，ext.totals 是这几天的合计，ext.compare 是它所在类目的视频、同一作者的视频和同样时长的视频中，这几项的最高值和平均值。指数是平台算出的分，不是次数。只有指数收录的视频（热门视频）有数据；视频在这几天没有任何数据时返回 not_found。指数晚两三天才出，还没出的日期为 null。published_at 是视频上传时间，由视频 ID 推出。 | $0.0025 / 次 | `GET /v1/douyin/history/video_index` |
| [抖音巨量算数垂类热词和热门话题](https://okdata.online/zh/apis/douyin/index/verticals/trending/?src=gh-douyin-api) | 取巨量算数创作指南里一个内容垂类（美食、旅行、游戏等）近 1 天、3 天或 7 天最热的 50 个关键词或话题：关键词带指数和搜索指数；话题可按指数或飙升速度排，带指数、创作指南给出的视频数、播放量和点赞数，以及排名前五的视频（ext）。指数是平台算出的分，不是次数。日期按中国时间。按天的数据大约两天后才有，按周（周一到周日）的大约一周后才有，所以默认取它肯定已有的最近几天或最近一周；要更早的用 until。 | $0.0025 / 次 | `GET /v1/douyin/trending/index_vertical` |
| [抖音巨量算数热点详情](https://okdata.online/zh/apis/douyin/index/hotspots/get/?src=gh-douyin-api) | 按热点名称取巨量算数热点榜上的一个热点，名称用 douyin.index.trends.list（board 取 topics 或 rising）给出的：ext 里有它现在和最近几个小时的指数（index_trend）、热门视频及其点赞数和评论数、发过相关视频的创作者按点赞、粉丝和评论的排名，以及关注它的人在省份、城市、性别和年龄上的占比（群体统计）。 | $0.0025 / 次 | `GET /v1/douyin/get/index_hotspot` |
| [抖音短剧榜](https://okdata.online/zh/apis/douyin/series/trending/?src=gh-douyin-api) | 抖音短剧频道的榜单，可看全部或按题材，每页 16 部：每部的 ID、名称、简介、封面、已更新集数和总集数、播放量、收藏数、状态、发布它的账号和创建时间。每部的剧集用 douyin.series.videos.list 取。 | $0.0025 / 次 | `GET /v1/douyin/trending/series` |
| [抖音热榜历史](https://okdata.online/zh/apis/douyin/hotspots/history/?src=gh-douyin-api) | 取抖音一个热榜（热榜总榜、娱乐榜、社会榜或挑战榜）最近 1 到 168 小时内上过榜的所有话题，按峰值热度排：每个带峰值热度，ext 里是最高排名、第一次和最后一次在榜的时间、出现在多少次榜单快照里，以及现在是否还在榜。榜单当前的样子用 douyin.hotspots.list 取。 | $0.0025 / 次 | `GET /v1/douyin/history/hotspots` |
| [抖音分类作品榜](https://okdata.online/zh/apis/douyin/categories/videos/trending/?src=gh-douyin-api) | 抖音三份分类作品榜，每份 50 条：每日点赞飙升榜（surge，默认）、近 7 日点赞飙升榜（surge_week）和每日热门作品榜（hot）：文案、作者、发布时间、点赞、评论、分享、收藏和封面；飙升榜的 ext 里有新增的点赞、评论、分享和收藏，热门榜带作者粉丝数。飙升榜每天 20:00（中国时间）出前一天的，热门榜 10:00 出。 | $0.022 / 次 | `GET /v1/douyin/trending/category_videos` |
| [抖音创作者活动](https://okdata.online/zh/apis/douyin/creator/campaigns/list/?src=gh-douyin-api) | 抖音创作者中心面向创作者的活动（带奖励的话题征稿），取 since 到 until 之间展示的：活动 ID、名称、封面、起止时间，ext 里有热度。某个活动的规则、奖励、话题和示例视频用 douyin.get.creator_campaign。 | $0.0025 / 次 | `GET /v1/douyin/list/creator_campaigns` |
| [抖音创作者活动详情](https://okdata.online/zh/apis/douyin/creator/campaigns/get/?src=gh-douyin-api) | 按活动 ID 取一个抖音创作者活动：名称、参与方式（description）和封面；ext 里有活动日期和投稿日期、奖励说明、活动话题及链接和示例视频。 | $0.0025 / 次 | `GET /v1/douyin/get/creator_campaign` |
| [抖音创作者课程](https://okdata.online/zh/apis/douyin/creator/courses/list/?src=gh-douyin-api) | 抖音创作者学习中心的课程视频：热门课程（默认）或某个栏目，按推荐、最受欢迎或最新排，每页 24 条：课程标题及视频的作者、播放、点赞、评论、分享和收藏；ext 里有课程收藏数和排名。 | $0.0025 / 次 | `GET /v1/douyin/list/creator_courses` |
| [抖音热点日历](https://okdata.online/zh/apis/douyin/hot_calendar/list/?src=gh-douyin-api) | 抖音热点日历：创作者可以提前准备的节日、活动和热点时刻，取 since 到 until 之间的：名称、起止时间、封面和对应抖音话题的链接；ext 里有分类、城市（全国即全国范围）、等级、话题 ID 和建议发布时间。某个热点的介绍、投稿数和示例视频用 douyin.get.hot_calendar_event。 | $0.0025 / 次 | `GET /v1/douyin/list/hot_calendar` |
| [抖音热点日历详情](https://okdata.online/zh/apis/douyin/hot_calendar/get/?src=gh-douyin-api) | 按 ID 取抖音热点日历里的一个热点：名称、介绍、起止时间、封面和话题链接；ext 里有分类、城市、等级、建议发布时间、已投稿视频数、相关话题和示例视频。 | $0.0025 / 次 | `GET /v1/douyin/get/hot_calendar_event` |
| [巨量算数报告搜索](https://okdata.online/zh/apis/douyin/index/reports/search/?src=gh-douyin-api) | 抖音在巨量算数发布的趋势报告，新的在前，可按标题关键词、类型和年份筛选，每页 16 份：标题、简介、链接、发布日期、浏览数和封面；ext 里有 PDF 链接和文件名、下载数、关键词、所属行业和涉及的产品。 | $0.0025 / 次 | `GET /v1/douyin/search/index_reports` |
| [巨量算数报告详情](https://okdata.online/zh/apis/douyin/index/reports/get/?src=gh-douyin-api) | 按报告 ID 取一份巨量算数报告：标题、简介、链接、发布日期、浏览数和封面；ext 里有 PDF 链接、按顺序排好的每页图片（page_images）、下载数、关键词、所属行业和涉及的产品。 | $0.0025 / 次 | `GET /v1/douyin/get/index_report` |
| [巨量算数相关报告](https://okdata.online/zh/apis/douyin/index/reports/related/?src=gh-douyin-api) | 按报告 ID 取巨量算数在这份报告旁推荐的相关报告，约 4 份：标题、简介、链接、发布日期和封面。 | $0.0025 / 次 | `GET /v1/douyin/related/index_reports` |
| [抖音评论搜索](https://okdata.online/zh/apis/douyin/comments/search/?src=gh-douyin-api) | 按关键词搜抖音视频下的评论（搜索页的「讨论」栏），每页约 10 条：内容、时间、评论者的 ID、昵称和头像、点赞数、回复数、IP 属地，以及所在视频（post_id；ext 里有视频链接、文案和作者）。 | $0.022 / 次 | `GET /v1/douyin/search/comments` |
| [抖音经验搜索](https://okdata.online/zh/apis/douyin/experiences/search/?src=gh-douyin-api) | 按关键词搜抖音搜索页「经验」栏的作品（教程和亲身经验），每页约 10 条：视频和图文，带文案、作者、发布时间、播放、点赞、评论、分享、收藏和封面。 | $0.022 / 次 | `GET /v1/douyin/search/experiences` |
| [抖音 DOU+ 视频榜](https://okdata.online/zh/apis/douyin/douplus/videos/trending/?src=gh-douyin-api) | DOU+（抖音的作品加热工具）的视频榜，按垂类取，约 40 条：热度指数榜（默认）、低粉爆款榜（small_accounts）、高完播率榜、高点赞率榜或高涨粉率榜：文案、作者昵称和粉丝数、发布时间，以及榜单周期内新增的播放和点赞；ext 里有排名、热度指数、新增粉丝、完播率、点赞率和涨粉率。 | $0.0025 / 次 | `GET /v1/douyin/trending/douplus_videos` |
| [抖音 DOU+ 达人搜索](https://okdata.online/zh/apis/douyin/douplus/creators/search/?src=gh-douyin-api) | DOU+ 达人广场某个分类下的创作者，每页 20 个：账号 ID（sec_uid）、主页链接、抖音号、昵称、头像和粉丝数。 | $0.0025 / 次 | `GET /v1/douyin/search/douplus_creators` |
| [抖音热门内容词视频](https://okdata.online/zh/apis/douyin/hotspots/words/videos/list/?src=gh-douyin-api) | 按词取抖音热门内容词背后的视频（词来自 douyin.hotspots.list 的 board=words），约 30 条：文案、作者昵称和头像、发布时间、点赞、评论、分享、时长和封面。这个词须在近一天的热门内容词榜上。 | $0.005 / 次 | `GET /v1/douyin/list/hot_word_videos` |
| [抖音账号数据概览](https://okdata.online/zh/apis/douyin/users/metrics/?src=gh-douyin-api) | 按账号 ID（sec_uid）或主页链接取一个抖音账号的数据：抖音号、昵称、头像、粉丝数、关注数、作品数和获赞数；ext 里有近期作品的表现：统计了多少条、作品类型分布、点赞/评论/分享/收藏的平均值、中位数和最高值、每周发布数、最新和最早一条的时间，以及表现最好的作品。 | $0.0035 / 次 | `GET /v1/douyin/metrics/user` |
| [抖音星图达人连接用户](https://okdata.online/zh/apis/douyin/xingtu/creators/links/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人在星图上的连接用户：总数、在同类达人中的位置、星图给的连接类型（传播、种草等），以及星图分的四个层级，每层带用户数、占比和同行业达人的中位数。用户来自哪里见 douyin.get.xingtu_creator_link_sources。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_links` |
| [抖音星图达人连接用户来源](https://okdata.online/zh/apis/douyin/xingtu/creators/link_sources/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人在星图上连接用户的来源：达人自己的视频（个人）或星图订单视频（星图），各带用户数，以及用户经由的内容类目和子类目。总数和层级见 douyin.get.xingtu_creator_links。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_link_sources` |
| [抖音星图达人接单行业](https://okdata.online/zh/apis/douyin/xingtu/creators/order_industries/get/?src=gh-douyin-api) | 按星图达人 ID 取近 30 天或 90 天里在星图向这位抖音达人下单的品牌所在行业：每个行业一条，带它在达人订单中的占比（videos 为 null）；ext.subcategories 是各行业里的商品类目及占比。这段时间在星图没有订单的达人返回“不存在”。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_order_industries` |
| [抖音星图达人带货商品榜](https://okdata.online/zh/apis/douyin/xingtu/creators/products/list/?src=gh-douyin-api) | 按星图达人 ID 取近 30 天这位抖音达人视频和直播里表现最好的商品，最多 10 个：按销售额（默认）、新客数或好评率排。每个带商品 ID、链接、名称和图片；ext 里有名次，以及星图给的销售额、买家数和新客数区间（文字，不是精确值）。没有带货的达人返回空列表。 | $0.06 / 次 | `GET /v1/douyin/list/xingtu_creator_products` |
| [抖音星图主播搜索](https://okdata.online/zh/apis/douyin/xingtu/anchors/search/?src=gh-douyin-api) | 按关键词（昵称、抖音号、星图 ID 或直播内容词）搜星图上的直播主播，每页 20 个：星图达人 ID、主页链接、昵称、头像、粉丝数和直播类目；ext 里有抖音 uid 和近 30 天的直播数据：场次、平均和峰值在线人数、场均观看人数和人次、场均时长和观看时长、互动率、近 15 天涨粉和星图直播订单数。视频达人见 douyin.search.xingtu_creators。 | $0.0025 / 次 | `GET /v1/douyin/search/xingtu_anchors` |
| [抖音星图达人直播观众画像](https://okdata.online/zh/apis/douyin/xingtu/creators/live_audience/get/?src=gh-douyin-api) | 按星图达人 ID 取这位抖音达人直播间观众的画像：性别、年龄、省份、城市、城市等级、兴趣、手机品牌和八大人群各段的人数和占比，是星图给广告主看的数据。占比是这一段的人数除以所列各段的合计。星图没有直播观众数据的达人返回未找到。达人的粉丝画像用 douyin.get.xingtu_creator_audience。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_live_audience` |
| [抖音星图内容趋势指南（星图指南和案例）](https://okdata.online/zh/apis/douyin/xingtu/trend_guides/list/?src=gh-douyin-api) | 星图给广告主的「内容趋势指南」，约 70 篇报告和营销攻略，按星图给的顺序：标题、文章链接、封面，ext 里有所属行业（美妆、食饮、汽车等）、星图的分栏（content 或 hot）、一句话介绍和适用时段（from、to）。星图的营销案例用 douyin.list.xingtu_marketing_cases。 | $0.005 / 次 | `GET /v1/douyin/list/xingtu_trend_guides` |
| [抖音星图营销案例（星图指南和案例）](https://okdata.online/zh/apis/douyin/xingtu/marketing_cases/list/?src=gh-douyin-api) | 星图给广告主看的「营销活动案例」，约 25 个，按星图给的顺序（不按时间）：标题、文章链接、封面和发布时间。星图的趋势报告用 douyin.list.xingtu_trend_guides。 | $0.005 / 次 | `GET /v1/douyin/list/xingtu_marketing_cases` |
| [抖音星图达人种草数据](https://okdata.online/zh/apis/douyin/xingtu/creators/seeding/get/?src=gh-douyin-api) | 按星图达人 ID 取抖音达人视频的种草效果，统计近 30 天（默认）或近 90 天：星图给出的看后搜次数、看后搜率、视频搜索词点击率和 A3 人群（种草人群）增长的区间，以及各项超过的同类达人比例。星图视频（sponsored）和个人视频（personal）各一份；这段时间星图没有数据的那份为 null，两份都没有时返回未找到。达人的星图指数用 douyin.get.xingtu_creator_score。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_seeding` |
| [抖音星图达人合作记录](https://okdata.online/zh/apis/douyin/xingtu/creators/cooperation/get/?src=gh-douyin-api) | 按星图达人 ID 取抖音达人在星图上的合作记录，统计近 30 天（默认）或近 90 天：信用分（满分 100）、回复广告主消息的比例、接单数、当前进行中的订单数和同时进行中订单数的最大值。哪些行业找过他下单用 douyin.get.xingtu_creator_order_industries。 | $0.045 / 次 | `GET /v1/douyin/get/xingtu_creator_cooperation` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-douyin-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/douyin/search/videos" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=露营装备'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「抖音视频搜索：露营装备」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新 key 自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-douyin-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-douyin-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-douyin-api

## English

Examples for the okdata Douyin API: 104 live endpoints behind one API key, pay per call from $0.0025, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-douyin-api, docs at https://okdata.online/apis/?src=gh-douyin-api, MCP at https://okdata.online/mcp/?src=gh-douyin-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
