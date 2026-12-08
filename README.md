<div align="center">

# 维拉球迷图文助手

**Aston Villa · 从零到上线的完整开发实录**

一个微信原生小程序的真实开发全过程：需求取舍、架构设计、云函数踩坑、审核申诉、迭代运营。

> 把俱乐部官网、主流媒体、看台内容聚到一个入口 —— 图文卡片 + 原文外链 + 中文翻译。
> **非官方球迷站**，队徽与内容版权归各权利方所有。

![围巾概念图](docs/assets/scarf.jpg)

</div>

---

## 一眼看懂

| 项 | 内容 |
|---|---|
| 形态 | 微信原生小程序（WXML / WXSS / JS） |
| 后端 | 微信云开发，9 个云函数 + 云数据库缓存 |
| 频道 | 首页 / 媒体 / 赛事 / 看点 / 官网（5 个 tabBar） |
| 分包 | `pkgVilla` + `pkgPano` 两个分包，十余个二级页面 |
| 内容源 | 俱乐部官网、主流体育媒体 RSS/HTML、虎扑社区、公开内容索引 |
| 版本节奏 | 从 v1.0.0 迭代到 v1.9.89，v1.9.0 起稳定上线 |
| 工程化 | 500+ 项自检脚本 + 多组专项回归测试 |

---

## 界面一览

**首页** · 冠军荣誉 + 下一场对阵倒计时

![首页](docs/assets/screen-home.png)

<table>
  <tr>
    <td width="50%" align="center"><b>媒体报道 · 浅色阅读模式</b><br/><img src="docs/assets/screen-light.jpg" width="240"/></td>
    <td width="50%" align="center"><b>赛事 · 队员名单</b><br/><img src="docs/assets/screen-squad.jpg" width="240"/></td>
  </tr>
  <tr>
    <td width="50%" align="center"><b>官网 · 官网与球迷入口</b><br/><img src="docs/assets/screen-official.jpg" width="240"/></td>
    <td width="50%" align="center"><b>设计概念稿</b><br/><img src="docs/assets/stadium.jpg" width="240"/></td>
  </tr>
</table>

**新增功能速览**

- 🌗 **浅色阅读模式** —— 媒体报道、官网全文五个页面一键切换天蓝底黑字，默认深色
- 👤 **球员资料页** —— 赛事页队员名单点进去看号码、位置、国籍、赛季数据，中文简介译一次即固定
- 📰 **官网 / 邮报 / 外媒全文** —— 官网、伯明翰邮报、天空体育等外媒直连全文页，后台预翻译、打开即中文
- 🖼 **官网图集** —— 训练/比赛图集收进正文下方，三列方格点开大图
- 🏟 **球场全景** —— 15 个区域实拍图集，分组吸顶、全屏滑动看图
- 🎟 **票务座位图** —— 维拉公园 3D 座位视角，双指缩放、看台分区切换
- 📜 **球队故事配图** —— 1874 建队 → 1982 欧冠 → 2026 欧联夺冠，官方配图时间线
- ⏱ **下一场倒计时** —— 首页常驻，切页面回来继续走

**十二月迭代 · 图文速览**（点图看对应复盘）：

<table>
  <tr>
    <td width="33%" align="center">
      <b><a href="docs/09-december-iteration.md#一外媒全文与翻译四天打通一条链路">外媒全文阅读页</a></b><br/>
      <a href="docs/09-december-iteration.md#一外媒全文与翻译四天打通一条链路"><img src="docs/assets/dec-extdetail.jpg" width="150"/></a><br/>
      天空体育稿 · 预翻译打开即中文
    </td>
    <td width="33%" align="center">
      <b><a href="docs/09-december-iteration.md#二内容源与展示扩张">媒体列表页</a></b><br/>
      <a href="docs/09-december-iteration.md#二内容源与展示扩张"><img src="docs/assets/dec-news.jpg" width="150"/></a><br/>
      多源聚合 · 出口过滤链后的结果
    </td>
    <td width="33%" align="center">
      <b><a href="docs/09-december-iteration.md#球场全景">球场全景</a></b><br/>
      <a href="docs/09-december-iteration.md#球场全景"><img src="docs/assets/dec-panorama.jpg" width="150"/></a><br/>
      15 个区域实拍 · 全屏滑动看图
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <b><a href="docs/09-december-iteration.md#票务座位图">票务座位图</a></b><br/>
      <a href="docs/09-december-iteration.md#票务座位图"><img src="docs/assets/dec-seat.jpg" width="150"/></a><br/>
      3D 视角 · 双指缩放与看台切换
    </td>
    <td width="33%" align="center">
      <b><a href="docs/09-december-iteration.md#十页面效果一览">球队故事页</a></b><br/>
      <a href="docs/09-december-iteration.md#十页面效果一览"><img src="docs/assets/dec-story.jpg" width="150"/></a><br/>
      1874 → 1982 → 2026 官方配图时间线
    </td>
    <td width="33%" align="center">
      <b><a href="docs/09-december-iteration.md#十页面效果一览">看点列表页</a></b><br/>
      <a href="docs/09-december-iteration.md#十页面效果一览"><img src="docs/assets/dec-watch.jpg" width="150"/></a><br/>
      球员名单当搜索词后的内容池
    </td>
  </tr>
</table>

> 截图来自开发者工具模拟器，已裁去状态栏与调试残留；队徽与媒体内容版权归各权利方所有。

---

## 视觉概念稿

从围巾、帽子到徽章与球场，四张概念图构成小程序的视觉底色。

<table>
  <tr>
    <td width="25%" align="center"><img src="docs/assets/scarf.jpg" width="160"/><br/>围巾</td>
    <td width="25%" align="center"><img src="docs/assets/cap.jpg" width="160"/><br/>帽子</td>
    <td width="25%" align="center"><img src="docs/assets/badge.jpg" width="160"/><br/>徽章</td>
    <td width="25%" align="center"><img src="docs/assets/stadium.jpg" width="160"/><br/>球场</td>
  </tr>
</table>

---

## 开发实录目录

每一篇都是一段真实踩过的坑，点开细看。

| 章节 | 讲什么 |
|---|---|
| [01 · 背景与产品取舍](docs/01-background.md) | 为什么做、砍掉什么、5 个频道的由来 |
| [02 · 技术架构](docs/02-architecture.md) | 云函数清单、数据流、缓存与降级策略 |
| [03 · 开发时间线](docs/03-timeline.md) | 从注册到上线的关键节点与版本脉络 |
| [04 · 踩坑与解法](docs/04-pitfalls.md) | 超时、风控、解析、图片、分享等真实故障复盘 |
| [05 · 内容治理](docs/05-content-governance.md) | 噪音过滤、博彩话术、同名误收、审核口径 |
| [06 · 测试与工程化](docs/06-engineering.md) | 自检脚本、回归测试、部署流程 |
| [07 · 审核合规实战](docs/07-compliance.md) | 类目资质、备案、申诉、隐私指引 |
| [08 · 经验总结](docs/08-lessons.md) | 可复用的方法论 |
| [09 · 十二月迭代](docs/09-december-iteration.md) | 外媒翻译、新入口、性能瘦身、滚动页串稿修复 |

---

## 脱敏说明

本项目在发布前做过全量脱敏扫描，以下类别一律不入库：

- 小程序 AppID / AppSecret、云环境 ID、开放平台账号、管理接口口令
- API Key、LLM 密钥、数据库地址、第三方服务凭据
- 真实公网/内网 IP、部署域名、云存储访问地址
- 本机用户名、绝对路径、开发者工具安装路径、计划任务脚本
- 运行日志、缓存数据、用户数据、通讯录、个人称呼与偏好
- 真实手机号、邮箱、社交媒体账号

代码中的账号位置统一用占位符表示，例如：

```
AppID:      <YOUR_APPID>
CloudEnv:   <YOUR_CLOUD_ENV>
AdminToken: <YOUR_ADMIN_TOKEN>
```

---

## 许可

本项目文档为个人开发经验总结，可自由参考。涉及第三方俱乐部标识、媒体内容的部分版权归原权利方所有。
