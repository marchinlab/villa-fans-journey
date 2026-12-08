# 06 · 测试与工程化

## 自检脚本 `check_project.py`

每次改动后跑一遍，最终 **515 项全过**。检查范围：

- `app.json` / 页面 JSON / 组件 JSON 语法与字段合法性
- 页面与组件「四件套」（js / json / wxml / wxss）齐全
- 资源路径存在性（图片、图标、封面）
- WXML 事件绑定与 JS 方法对得上
- WXML 双花括号 `{{ }}` 配平
- JS 语法（`node --check`）
- 云函数目录与定时触发器配置
- tabBar 配置与页面路径一致

> 这个脚本是「一个括号引发的血案」之后加的——当时一个 WXML 少写 `}`，整个分包白屏且报错不指向真凶。

## 专项回归测试

| 测试脚本 | 覆盖 |
|---|---|
| `test_betting_filter.js` | 博彩话术 195 项 |
| `test_video_noise.js` | 同名噪音 77 项 |
| `test_false_villa.js` | 假维拉判定 25 项 |
| `test_club_parser.js` | 官网赛程/名单解析（本地快照） |
| `test_club_parser_live.js` | 实时抓官网跑解析（每日巡检） |
| `test_official_translate.js` | 官网全文翻译链路 |
| `test_ai_translate_flow.js` / `test_ai_translate.js` | 翻译缓存与分轮续译 |
| `test_player_detail.js` / `test_player_nav.js` / `test_player_lang.js` / `test_player_zhcache.js` | 球员资料页 |
| `test_name_punctuation.js` | 译名标点规则 |
| `test_reading_theme.js` | 浅色阅读模式 |
| `test_page_skeleton.js` / `test_news_share.js` / `test_share_detail.js` | 骨架屏与分享 |
| `test_sina_cover.js` / `test_covers.js` / `test_dqd_cover.js` | 各源封面提取 |
| `test_official_cover_mirror.js` | 封面镜像 |
| `test_videorefresh.js` | 下拉刷新 |

**约定**：任何过滤规则改动，必须同时更新对应的测试样例（必拦组 + 必留组），跑全套回归 + 自检。

## 部署流程

### 云函数（即时生效，不用发版）

```bash
# 单个部署
cli.bat cloud functions deploy \
  --env <CLOUD_ENV> \
  --names <FUNCTION_NAME> \
  --remote-npm-install true \
  --project <PROJECT_PATH>

# 注意：--names 必须逐个传，逗号分隔会失败
```

部署前确认开发者工具服务端口可用；多个云函数要分别调用。

**后期改用官方云开发连接器**：可直接按函数名更新代码、查函数清单与日志，不再依赖本地命令行工具和服务端口，也不再受注册表相关拦截影响。云函数改动即时生效、不占版本号；只有前端改动才需要上传新版本。

同理，模拟器打开页面、点击元素、截图、运行时求值也可走开发者工具自带的命令行能力，绕开自动化端口不稳的问题——前提是登录账号必须是该小程序的管理员或开发者。

### 小程序体验版（必须发版才生效）

```bash
cli.bat upload \
  --version <VERSION> \
  --desc "<REVIEW_SAFE_DESC>" \
  --project <PROJECT_PATH> \
  --appid <APPID> \
  --info-output <ABSOLUTE_PATH>
```

要点：

- `--project` 和 `--appid` 必须显式传，否则上传失败
- `--info-output` 用绝对路径，相对路径会因二维码输出路径问题报错
- `--desc` 上传前自检敏感字样，用脚本 grep 一遍
- 只有 UI / 交互 / 前端兜底改动才升版本号；云端能修的绝不发版

## 备份与回滚

每次改动前把要改的文件复制到 `backups/`，文件名带改动主题和时间戳：

```
backups/videoFeed-index.js.bak-before-veravirus-20261129-2254
backups/official-detail-wxss.bak-before-zhfont-20261129-0808
```

版本号规则：只有真正要求新改动时才升；回滚/撤销时版本号跟着回退，不要用新号覆盖。

## 巡检

- 每日 12:30 定时任务跑 `check_club_parser_live.js`，实时抓俱乐部官网四梯队赛程+名单，异常告警
- 退出码：0 正常 / 1 结构疑似改版 / 2 网络问题
- 官网改版时手动跑 `test_club_parser.js`（本地快照回归）配合维护选择器

## 测试替身（mock）注意

多个测试用 `vm.runInNewContext` 模拟 `Page()` 和 `require()`。新增工具模块引用时（如 `utils/theme.js`），要在相关测试的 require stub 里补对应返回，否则测试会静默失败。这个项目踩过一次：`test_page_skeleton` 和 `test_news_share` 因为没 mock `utils/theme.js` 报错，排查后补桩解决。
