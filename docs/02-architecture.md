# 02 · 技术架构

## 整体架构

```
┌─────────────────────────────────────────────────────┐
│  微信客户端（小程序）                                  │
│  主包：5 个 tabBar 页 + 公共组件                       │
│  分包 pkgVilla：详情 / 列表 / 座位视角 等                │
│  分包 pkgPano：球场全景 / 球队故事 + 历史图集            │
└───────────────┬─────────────────────────────────────┘
                │ wx.cloud.callFunction
                ▼
┌─────────────────────────────────────────────────────┐
│  云函数层（9 个）                                      │
│  sportsData   clubData    videoFeed   newsFeed       │
│  officialFeed aiTranslate uploadBadges officialTweets │
│  secCheck                                             │
└───────┬─────────────────────┬─────────────────────────┘
        │                     │
        ▼                     ▼
┌──────────────────┐  ┌──────────────────────────────┐
│  云数据库（缓存）   │  │  外部数据源                   │
│  news_cache      │  │  俱乐部官网（Nuxt SSR 页面）    │
│  video_cache     │  │  媒体 RSS / HTML 列表页         │
│  club_cache      │  │  公开视频平台详情/搜索接口       │
│  player_cache    │  │  俱乐部图片/队徽素材站           │
│  official_detail │  └──────────────────────────────┘
│  app_config      │
└──────────────────┘
```

## 目录结构（精简）

```
project/
├── app.js / app.json / app.wxss      # 全局配置与主题变量
├── pages/
│   ├── index/       # 首页：徽章墙、倒计时、精选
│   ├── news/        # 资讯列表（三档切换）
│   ├── match/       # 赛事：四梯队
│   ├── watch/       # 看点：四分类 + 清单管理入口
│   └── official/    # 官网：三栏目
├── pkgVilla/                          # 分包：详情与工具
│   ├── news-detail/ news-list/
│   ├── video-detail/ official-detail/ player-detail/
│   ├── standings-full/ seat-view/ profile/
│   └── bv-admin/ about/
├── pkgPano/                           # 分包：球场内容
│   ├── panorama/                      # 15 区域实拍图集
│   ├── club-story/                    # 球队故事 + 维拉公园
│   └── venue-assets/                  # 历史照片
├── components/
│   ├── team-badge/ player-avatar/ news-card/ reels-card/
├── cloudfunctions/                    # 9 个云函数
├── utils/
│   ├── cloud.js       # 云环境开关 + callRaw
│   ├── data.js        # 演示数据 / 应用名 / 版本号
│   ├── theme.js       # 阅读模式状态
│   └── util.js
└── tools/                             # 自检与回归测试脚本
```

## 云函数职责

| 云函数 | 做什么 | 缓存 / 定时 |
|---|---|---|
| `sportsData` | 英超积分榜、赛程 | `sports_cache` |
| `clubData` | 官网四梯队赛程 + 名单 + 球员资料 | `club_cache` 30 分钟，`player_cache` |
| `videoFeed` | 多源看点清单、分类、噪音过滤、管理接口 | `video_cache`，每天 06:30 预热 |
| `newsFeed` | 多源资讯聚合、去重、博彩过滤、出网诊断 | `news_cache`，每 3 小时整点 |
| `officialFeed` | 官网 + 邮报全文抓取、封面镜像、译文回传 | `official_detail` |
| `aiTranslate` | 正文/标题/球员简介翻译，分轮续译 | 译文写 `official_detail` 复用 |
| `uploadBadges` | 队徽 / 球员头像批量写入云存储 | 一次性任务 |
| `officialTweets` | 官方社媒 RSS（已停用，保留代码） | 30 分钟 |
| `secCheck` | 文本安全校验 | 无 |

## 关键数据流

### 资讯流（stale-while-revalidate）

1. 定时触发器每 3 小时跑 `newsFeed refresh`，抓 14 个源、去重、过滤，写 `news_cache/villa_latest`
2. 客户端 `list` 只读缓存，首屏秒开
3. 下拉刷新 = `refresh`，但设总预算 40 秒，超时降级上次缓存
4. 缓存版本（`CACHE_V`）不匹配时强制重抓——每次改解析器/过滤规则就升一档

### 官网全文与翻译

1. `officialFeed` 用特制 UA 抓官网/邮报文章页
2. 正文存 `official_detail`，md5(url) 作文档 ID；**常驻滚动页改用「URL + 当期标题」做键**，避免多期内容串稿
3. `aiTranslate` 分轮翻译，未译完先显示英文；译过的段落永久缓存
4. 后台预翻译定时器提前译好新稿（含球员简介），打开即中文，不用等用户点开
5. 球员简介复用同一套 `official_detail` 缓存——只要有人打开翻译过一次，后续用户直接看中文

### 图片处理

- 队徽、球员头像镜像到云存储，避免境外图床在境内手机上加载失败
- 官网封面也做镜像：云函数抓一次写到云存储，下发 `cloud://` 文件 ID
- `team-badge` 三层兜底：云存储图 → 包内本地图 → 缩写圆
- `player-avatar` 三层兜底：https → `cloud://` → 姓名首字

## 降级策略（重要）

- **云环境未配置**：`utils/cloud.js` 的 `CLOUD_ENV` 为空则全走本地演示数据，方便无账号开发
- **境外源出网失败**：`app_config/news.overseasEnabled = false` 一键切国内源
- **B 站搜索 412 风控**：走手工维护的 BV 清单 + 缓存
- **视频详情接口风控**：搜索接口为主，详情接口兜底，按 BV 号反查
- **官网改版**：`clubData` 失败读 `club_cache`，再降级包内 `CLUB_TEAMS` 快照

## 性能设计

- 主包只放 5 个 tabBar 页，二级页面全进分包；`preloadRule` 预下载高频分包
- 图片压缩：球员头像 1280×1280 原图（2MB/张）→ 200×200 缩略（53KB/张）
- 请求预算：`getRemote` 用独立定时器硬截止，防 DNS/建连被静默丢弃挂到 60 秒上限
- 抓页面加 gzip：官网视频页 1.2MB → 44KB，耗时 7 秒 → 2 秒
- 当天缓存：看点页每天只抓一次，当天 `list` 零次外部请求
- 3 小时定时 + stale-while-revalidate：内容新鲜但首屏不等待
