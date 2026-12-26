<p><img src="assets/images/app-icon.png" alt="Emby Companion" width="96" height="96"></p>

# Emby 观影助手

[English](README.md) | **简体中文** | [繁體中文](README.zh-TW.md)

---

**更优雅地探索、订阅与播放你的 Emby 媒体库**

Emby 观影助手是一款免费的原生 Mac 应用。浏览影视榜单，同步 Emby 媒体库，查看哪些作品已入库、哪些剧集还缺几集。想看的作品已入库，就用内置播放器直接观看。还没入库，可以通过 Seerr 发起请求，或用 MoviePilot 订阅。

**没有 Emby 服务器也可以用。** 配置自己的 TMDB API Key，即可独立浏览榜单、探索 48 个厂牌与平台、搜索影视和人物，查看评分与简介。Emby 与订阅服务都可以按需连接。

[下载 GitHub 版（Mac）](https://github.com/ffinly/emby-companion/releases/latest) · [官网](https://mc.gpt2d.com?utm_source=github) · [少数派介绍](https://sspai.com/post/116958) · [版本记录](https://github.com/ffinly/emby-companion/releases) · [问题与建议](https://github.com/ffinly/emby-companion/issues/new/choose)

本仓库提供安装包、使用说明与问题反馈；应用闭源，不提供影视资源、服务器账号或第三方服务凭证。

## 下载版本

### GitHub 版（Mac）

**GitHub 版完全免费，无需购买 Pro。** 支持连接一个 Emby 服务器，同一服务器可配置多条线路。设置和缓存保存在本机，支持加密备份与恢复。App Store 版另提供 iCloud 同步。两版共用核心代码，通用改进和适用的修复会同步。

**默认启用内置播放器**，无需另装播放软件。也可在「连接与设置 → 播放 → 默认播放器」切换至 SenPlayer、Infuse 或 VidHub。

### App Store 版（iPhone、iPad、Mac）

**观影助手已上架 App Store，欢迎使用。** TMDB 相关功能免费，包括浏览榜单和片单、厂牌探索，以及通过 TMDB 搜索影视和人物等。连接 Emby、Jellyfin 或飞牛影视（Fygo TV）媒体库，以及使用订阅服务，均需解锁 Pro。Pro 可在 App 内一次性购买，支持家人共享。

除中国大陆和阿富汗外，其他 App Store 地区均可下载。 [App Store 下载](https://apps.apple.com/app/apple-store/id6839256973?pt=129864094&ct=github&mt=8)

**TestFlight** 各地区均可通过邀请链接加入。测试版内购使用 Apple 沙盒，不会实际扣费。 [加入测试](https://testflight.apple.com/join/637gGQZd)

Apple TV 版仍在开发中。

## 界面预览

截图随页面的浅色或深色主题自动切换。

### iPhone（App Store 版）

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/iPhone.zh-CN.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/iPhone.zh-CN.png">
  <img src="assets/images/iPhone.zh-CN.png" alt="观影助手：iPhone 版截图">
</picture>

*浏览榜单和片单，搜索媒体库，在 TMDB 查看人物作品。*

### Mac

macOS 26 及以上版本采用 Liquid Glass 外观，较早版本使用经典样式。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/home.zh-CN.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/home.zh-CN.png">
  <img src="assets/images/home.zh-CN.png" alt="Emby 观影助手：首页厂牌探索">
</picture>

*首页厂牌探索。连接并同步 Emby 后可显示媒体库；有可续播记录时显示“继续观看”。*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/poster-wall.zh-CN.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/poster-wall.zh-CN.png">
  <img src="assets/images/poster-wall.zh-CN.png" alt="Emby 观影助手：榜单筛选与海报网格">
</picture>

*浏览影视榜单，筛选作品并查看 Emby 入库状态。*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/what-to-watch.zh-CN.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/what-to-watch.zh-CN.png">
  <img src="assets/images/what-to-watch.zh-CN.png" alt="Emby 观影助手：选片墙">
</picture>

*选片墙：从核心片单或媒体库，挑选下一部想看的电影或剧集。*

## 配合 Emby Collection Sync 使用

如果你希望在 Emby 服务端按榜单自动创建合集，可配合 [Emby Collection Sync](https://github.com/ffinly/emby-collection-sync) 使用。脚本负责同步片单、整理 Emby 合集，并按配置通过 MoviePilot 自动补片。

Emby 观影助手在线读取该项目的公开榜单配置，并在本机保留最近一次成功同步的榜单。连接同一 Emby 服务器后，可核对入库与缺集、选片播放或手动订阅。应用内合集根据库内电影使用 TMDB 资料自动建立，不展示服务器自定义合集。两个项目均可独立使用，也可组合成从片单整理到 Mac 选片观看的一套方案。

## 主要功能

### 发现影视

- **选片墙**：连接 Emby、同步媒体库并补全库内 TMDB 资料后，从核心片单已入库作品或整个媒体库挑选电影和剧集，支持未观看筛选、全屏海报墙及独立深浅色外观。合集资料更新和库外片单资料补全不影响进入。
- **片单墙**：查看核心片单的入库和观看进度，在“核心片单设置”中调整顺序，用触控板左右滑动翻页。
- **榜单发现**：浏览 IMDb、豆瓣、TMDB、影展与奖项等榜单，查看排名和入库状态；从作品详情查看收录它的榜单。预置榜单随 [Emby Collection Sync](https://github.com/ffinly/emby-collection-sync) 更新，也可通过“添加 TMDB 片单”导入在线片单。
- **厂牌探索**：按电影厂牌、动画厂牌、欧美剧集和亚洲剧集浏览 48 个厂牌与平台的作品，支持作品筛选，展示入库、观看和订阅状态。
- **搜索与人物作品**：按片名、人物、合集名称或编号搜索，支持 TMDB／IMDb 编号及作品链接；片名留空可浏览所选地区的热门影视。查看作品宣传语、简介、评分、演职人员与人物作品集，人物作品支持按演员、导演、编剧等参与身份筛选；详情页可就地展开演职人员的库内其他作品，也可跳转至 TMDB、IMDb 和豆瓣。电影详情页还支持跳转至 Letterboxd。
- **核心片单入库率** 选择你关心的片单，重复收录的作品只统计一次。点击首页入库率，直接查看已入库的核心片单作品。
- **分享海报**：为作品、片单、人物和合集制作海报，保存图片或直接分享。片单海报可选 3:4 或 9:16 比例，也可切换浅色和深色外观。

### 媒体库与播放

- **首页与继续观看** 从首页进入电影、剧集或合集，或从「继续观看」接着看上次的版本。电影统计包含短片。
- **片单筛选** 在媒体库按全部、核心片单、其他片单或未入选筛选作品，还可以搭配观看状态、年份和类型。
- **媒体库与合集**：浏览 Emby 电影、剧集、季度与分集，支持电影／剧集／短片筛选，查看可播放版本并管理观看状态；可从播放版本或分集右键查看文件及视频、音频、字幕轨道信息。在“设置 → 外观”中可隐藏观看记录与进度，也可单独隐藏首页媒体库或“继续观看”。
- **TMDB 合集**：根据库内电影自动建立合集，查看完整成员、集齐状态与缺少作品，支持筛选、排序及批量订阅。
- **作品匹配**：Emby 缺少 TMDB ID 时，优先用 IMDb ID 查找。剧集还可用 TVDB ID 查找。无法唯一匹配时保留 Emby 原有资料。
- **剧集组**：有可用剧集组时，在剧集播放区域的季度菜单中查看自动推荐或手动切换，补全对应的分集标题和简介；季集编号与播放顺序保持不变。
- **入库与缺集核对**：根据已同步的 Emby 数据展示入库状态，按当前分季或剧集组核对缺季与缺集，并显示缺少的集号。尚未核对或总集数未知时单独提示。无需连接订阅服务即可核对缺集。
- **内置播放器** 在独立窗口中播放，支持全屏、画中画、选集、章节、倍速、音轨和字幕。
- **多线路与外部播放** 同一 Emby 服务器可分别指定同步和播放线路。也可以调用 SenPlayer、Infuse 或 VidHub 播放，并将观看进度同步回 Emby。
- **分段影片** 同一版本的多个分段在版本列表和「继续观看」中合并显示。默认选中上次观看的分段，可按 `PART 1`、`DISC 2` 等标记选段，悬停查看完整文件名。各分段单独记录进度，完整版本之间仍同步进度。

### 订阅、缓存与备份

- **Seerr 请求**：连接自己的 Seerr 服务器后，可在作品详情页请求电影或按季请求剧集，在“请求管理”中查看处理进度。
- **MoviePilot 订阅**：连接自己的 MoviePilot 服务器后，可为未入库的电影或缺集的季度提交订阅。已有订阅会自动跳过。支持搜索订阅，以及批量暂停、恢复或取消订阅。
- **默认服务**：同时连接 Seerr 和 MoviePilot 时，两边的记录会分别同步。可在“连接与设置”中切换默认服务。
- **资料与图片缓存**：同步片单与媒体库时自动补全所选语言的 TMDB 资料，供国家、类型筛选与作品详情使用；连接 Emby 后还会缓存人物及整季分集资料，图片按需加载。可查看同步结果、重试失败项，并管理缓存或重建本地搜索索引。支持自动检测与修复 TMDB 缓存中被污染的片名和人物姓名，也可手动修正。
- **备份与恢复**：按需选择配置、片单、缓存及使用偏好，导出加密备份并选择恢复范围。

## 语言与显示

在“连接与设置 → 语言”分别设置界面、预置片单、TMDB 元数据及海报语言。界面支持 33 种语言，也可跟随系统。预置片单和 TMDB 元数据可跟随界面，也可独立选择语言。

榜单同步会读取并缓存上游提供的多语言名称，切换已有名称无需重新下载。影视与人物资料、分集信息及同步历史中的作品名称跟随 **TMDB 元数据语言**，不同语言资料分别缓存；缺少对应资料时保留可用的 Emby 内容。资料刷新只更新本机，不改写服务器元数据。

海报可选原语言、中文或英文。已有图片可复用，未缓存图片仍需联网。媒体库名称支持预置中英映射与自定义显示名称，留空保留原名称，仅影响本应用。

在“连接与设置 → 外观”选择外观模式（自动／浅色／深色，默认跟随系统）、调整海报大小，并在支持的系统上切换 Liquid Glass 与经典样式。

## 键盘快捷键（macOS）

| 快捷键 | 操作 |
| --- | --- |
| ⌘1 / ⌘2 / ⌘3 | 首页 / TMDB 搜索 / Emby 媒体库 |
| ⌘4 | 选片墙 |
| ⌘5 | 本次最后浏览的榜单或厂牌；没有记录时打开默认榜单 |
| ⌘6 | 打开默认服务的请求管理（Seerr）或订阅管理（MoviePilot） |
| ⌘, / ⌘R / ⌘F | 设置 / 刷新当前页面 / 搜索 |
| ⌘[ | 返回上一页；详情中关闭当前详情 |
| ⌘] | 前进到浏览历史中的下一页（有前进记录时可用） |
| 方向键 | 在作品与分集卡片间移动选择；预览打开时切换作品 |
| 空格 | 预览鼠标指向或键盘选中的作品；再按关闭 |
| 回车 | 打开完整详情；播放弹窗中执行当前选项 |
| Esc | 关闭当前预览、详情或播放弹窗；无浮层时清除选择 |
| Tab / Shift+Tab | 切换播放弹窗选项，也支持方向键和鼠标悬停选择；点空白可关闭弹窗 |

**内置播放器中**，按空格暂停或继续。拖动进度条时向上移动鼠标，可以更精细地调整时间。按 Esc 优先取消拖动或收起打开的菜单，回到播放画面后再按 Esc 退出全屏。

**全屏选片墙内**：P 暂停／继续漂移，D 切换深浅色；在墙面上按 Esc 后，3 秒内再按一次返回。

其他浏览页面中，海报和卡片下方文字均支持空格预览。滚动保留键盘选中项；选中卡片移出可视区域，或鼠标接管后重新开始键盘操作时，从当前完整可见的第一张开始。

输入框获得焦点时，方向键、空格、回车和 Esc 保持输入框的原有操作。⌘F 会全选已有搜索文字；回车提交搜索后释放输入焦点，不自动选中结果，按方向键才开始选择。

## 下载与初次使用

需要 **macOS 14.4 或更高版本**，通用安装包支持 **Apple Silicon 与 Intel**。从 [最新 Release](https://github.com/ffinly/emby-companion/releases/latest) 下载 DMG，将 **Emby Companion.app** 拖入“应用程序”；替换旧版前先退出应用。

也可以通过 [Homebrew](https://brew.sh/) 安装：

```bash
brew install --cask ffinly/tap/emby-companion
```

安装后仍可在应用内检查和安装更新。

### 首次配置

全新安装后，首页会显示「快速设置」。你可以手动配置、体验「离线演示」，或从加密备份文件恢复。已有配置的用户可从「连接与设置 → 关于应用 → 快速设置」重新打开。

1. **配置 TMDB API**：个人使用可免费申请自己的 API Key。展开“如何申请 API Key”，按步骤打开 [TMDB API 设置](https://www.themoviedb.org/settings/api)，阅读 [API 使用条款](https://www.themoviedb.org/api-terms-of-use)，将 **32 位 API Key（v3）**填入应用，再点“测试并保存”；不要填更长的 API Read Access Token。
2. **配置 Emby 服务器（可选）**：填写服务器地址、用户名和密码，点“登录并同步 Emby”。媒体库会在后台同步，无需 Emby Premiere；没有 Emby 可以跳过，仍可浏览榜单、搜索和厂牌。
3. **配置订阅服务（可选）**：选择 Seerr 或 MoviePilot。跳过 Emby 时，这一步也会自动跳过。
   - **Seerr**：先填写可信的 Seerr 服务地址，点“继续”或按回车。根据服务器提供的选项，使用 Emby 账号、Seerr 本地账号或 Seerr API Key 登录。若检测失败，可参照 Seerr 网页端手动选择登录方式。
   - **MoviePilot**：填写服务地址，使用账号和密码登录。如有提示，输入验证码。也可使用至少 **16 位**的 API 令牌，令牌可从 MoviePilot“设定 → 系统 → 基础设置”复制。
4. 配置完成后点击「开始使用」。榜单和媒体库会在后台同步。连接 Emby 后，可在「连接与设置 → 播放 → 默认播放器」选择内置播放器或已安装的外部播放器。

TMDB 的 API 地址与图片地址通常保持默认，仅使用自建反向代理时修改。“TMDB 代理”仅用于 TMDB 资料、图片和片单；未启用时跟随系统代理。软件更新、Emby、Seerr 与 MoviePilot 始终跟随系统代理。

可分别清除 TMDB、Seerr 和 MoviePilot 的配置。清除 TMDB 配置需先退出 Emby，代理设置会保留。退出 Emby 会清除其地址、账号、令牌、线路及本机媒体库、专属图片和搜索索引，保留 TMDB 片单、共享缓存、订阅服务配置与应用偏好。尚未回传的播放进度单独保留，重新登录原服务器与账号后继续同步，不修改服务器上的媒体或观看记录。

<a id="zh-hans-emby-routes-and-players"></a>

## 线路与播放器

登录后，在“连接与设置 → Emby → 线路管理”添加和管理线路。同一服务器与账号的多条线路共用媒体库缓存，可分别指定同步主线路与默认播放线路。通过链接预览并导入配置时，GitHub 版使用 `ecplayer://importserver`，新版 App Store 和 TestFlight 版使用 `mediacompanion://importserver`。格式见“线路管理 → 通过链接导入 Emby 服务器”。如果应用提示 Emby 登录已失效，可重新登录并沿用现有线路和本地缓存。

### 内置播放器

从作品详情、媒体库或「继续观看」打开影片，播放进度会同步回 Emby。

| 想做什么 | 操作 |
| --- | --- |
| 开播时直接全屏 | 在播放设置中打开「默认全屏播放」。默认使用独立窗口。 |
| 连续追剧 | 「自动播放下一集」默认开启。连播和手动选集都会优先匹配本次选择的版本。例如，选了 4K 后，某一集只有 1080p，后续有 4K 时会自动切回。 |
| 切换版本 | 切换同一集或同一部电影的版本时，优先从当前进度继续播放。 |
| 调整倍速 | 打开倍速菜单查看当前可用的档位，最高支持 3×。 |
| 跳过片头或片尾 | 两个自动跳过选项默认关闭。影片有可识别的片段标记时，可以手动跳过。 |
| 选择剧集 | 在选集列表中查看观看进度和可用的视频规格。点击某一集即可切换。 |
| 调整字幕 | 在播放窗口中调整字幕大小和位置。同一次连续播放会沿用这些调整。 |

内置播放器使用 [AetherEngine](https://github.com/superuser404notfound/AetherEngine)。如果某个片源播放异常，可切回熟悉的外部播放器。

### 外部播放器

选择外部播放器时，请先在 Mac 上安装对应应用。

| 外部播放器 | 支持关闭播放窗口后回传进度的版本 |
| --- | --- |
| SenPlayer | 6.1.1 及以上 |
| Infuse | 8.4.7 及以上 |
| VidHub | 2.3.5 及以上 |

外部播放器的进度回传无需单独开启。**观看结束时请关闭播放窗口，避免直接退出外部播放器。** 应用只同步播放器实际返回的进度，网络异常时可在首页重试。

播放期间建议保持本程序运行，以维持 Emby 会话与播放历史。仅关闭本程序窗口不影响保活；完全退出本程序或检测到播放器退出后会停止保活，但仍可接收稍后到达的有效进度回调。

### 播放日志

在“连接与设置 → 播放 → 查看播放日志”查看播放器调用、保活、回调与同步记录，支持筛选、搜索、按播放请求查看及导出 `.log`。记录与展开的 Ping 明细随滚动自动加载；成功 Ping 默认隐藏，在全部视图中合并显示。日志仅保存在本机，保留最近 7 天、最多 20,000 条，不记录播放链接与密钥。

## 软件更新

使用 GitHub 版时，可在“连接与设置 → 软件更新”手动检查更新，或启用自动检查与下载。下载显示进度，支持中断后续传；校验通过后由用户选择安装并重新启动，校验失败会停止安装。失败时可查看并复制本次更新的诊断详情。

支持多语言的升级日志随当前界面语言显示；旧版单语言日志保留原文。

## 缓存与备份

“连接与设置”提供缓存清理、本地搜索索引重建及加密备份。清理本地缓存不删除 Emby 服务器内容，连接与登录信息保留；之后可重新同步。“TMDB 缓存清理”可单独清除搜索结果缓存，保留片单、媒体库资料与图片。

换设备时，可以导出加密备份迁移设置。要同时迁移媒体缓存或当前账号的观看记录，请勾选下表中的对应项目。

| 备份内容 | 包含的数据 |
| --- | --- |
| TMDB API 配置 | API 地址、图片地址与 API Key |
| 订阅服务器配置 | MoviePilot、Seerr 的地址、账号、登录凭据和默认服务 |
| TMDB 榜单 | 榜单内容、自定义片单、片单设置与核心片单范围 |
| TMDB 缓存 | 影视、合集、分集、人物与剧集组资料及图片 |
| 媒体服务器配置 | 服务器、线路、当前账号、登录令牌及观看记录 |
| 媒体库备份 | 媒体库、本地合集、分集、剧集组选择及 Emby 图片 |
| 使用偏好 | 语言、外观、播放与隐私偏好 |

导出时选择内容，设置至少 **8 个字符**的密码，保存为 `.ecbackup`；未配置服务对应的项目不可选择。恢复时可再次选择备份中包含的范围：配置、榜单与偏好替换对应内容，缓存合并。核心片单配置随“TMDB 榜单”备份；观看记录随“媒体服务器配置”备份，仅包含当前账号，恢复时核对服务器与账号并保留较新的记录。

备份可能包含 API 密钥与登录信息，请妥善保管文件和密码。

## 隐私与反馈

连接信息与缓存保存在本机。应用根据功能向你配置的服务、TMDB 和 GitHub 请求数据；GitHub 榜单配置与更新请求不携带 TMDB API Key 或 Emby 登录凭证。

遇到问题或有功能建议，欢迎通过 [GitHub Issues](https://github.com/ffinly/emby-companion/issues/new/choose) 选择对应模板提交。

反馈问题时，可在“连接与设置 → 关于应用”点“导出诊断信息”，附上生成的 `.txt` 文件、操作步骤及错误截图。诊断文件汇总版本、配置概况、缓存与同步状态、最近错误、更新诊断，以及最近最多 **10 次播放**的日志（连续成功 Ping 合并汇总），不发起新的网络请求。

诊断文件自动隐藏服务器地址、账号、凭据、文件路径及作品编号，作品标题替换为同一文件内一致的代号；文字跟随导出时的界面语言。应用内播放日志及其单独导出仍保留真实标题，分享这些日志或截图前，请自行隐藏观看内容与私人信息。

## 📈 Star History

<a href="https://www.star-history.com/?repos=ffinly%2Femby-companion&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;legend=top-left" />
  </picture>
</a>

## 许可与第三方说明

软件使用条款见[使用许可](LICENSE.txt)。

可在「关于应用 → 开源许可与致谢」查看组件和许可原文。GitHub 版使用的播放器、更新组件及其他依赖详见[第三方说明](THIRD_PARTY_NOTICES.md)。

## TMDB 署名

<a href="https://www.themoviedb.org"><img src="assets/images/tmdb-logo.svg" alt="TMDB" width="200"></a>

本产品使用 TMDB API，但未经 TMDB 认可或认证。

This product uses the TMDB API but is not endorsed or certified by TMDB.

[The Movie Database](https://www.themoviedb.org) · [API 使用条款](https://www.themoviedb.org/api-terms-of-use)

Emby、Seerr、MoviePilot、各播放器及 TMDB 的名称和标识归各自权利人所有。本应用与这些服务的运营方无隶属或认证关系。
