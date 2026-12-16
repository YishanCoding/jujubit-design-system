> JuJuBit 设计规范 v2 素材清单 | 2026-10-14

# JuJuBit 设计素材清单

新页面要用的素材都在这个目录里。图标、字标和字体直接引用，不要重新导出，也不要换成别的版本。
来源：设计团队 Figma（组件库、对外规范）和设计素材归档。原始文件找设计团队。

## 字体 `fonts/`

| 文件 | 用途 | 来源 |
|---|---|---|
| `InstrumentSans-Regular.woff2` / `-SemiBold` / `-Bold` | 品牌字体，标题与正文，`tokens.css` 的 @font-face 加载 | 徐莹睿品牌资源库；文件取自 Google Fonts，SIL OFL 1.1（`InstrumentSans-OFL.txt`） |
| `BebasNeue-Regular.ttf` | 已停用，历史；原用于标题、导航、tab | 设计素材归档 |
| `Outfit-VariableFont_wght.ttf` | 已停用，历史；原用于正文、按钮、App | 设计素材归档 |

`tokens.css` 用 Instrument Sans（2026-11-02 起取代 10-22 的 SF Pro 版）。Apple 许可不允许在网页嵌入 SF Pro，不托管 SF Pro 文件。Bebas Neue、Outfit 两个 TTF 仅作历史归档，不再通过 CSS 加载。

## Logo `logo/`

| 文件 | 用途 | 来源 |
|---|---|---|
| `wordmark-orange.svg` | 主字标，89×22，橙色 `#FF5A11`。sprite 里已有 `#logo-wordmark`，颜色跟随 `currentColor` | Figma 对外规范 |
| `wordmark-white.svg` | 白色字标，用在橙底或深色底上 | Figma 对外规范 |
| `wordmark-orange-transparent-512.png` | 字标位图，透明底。邮件、第三方平台等不能用 SVG 的地方用它 | 设计素材归档 |
| `wordmark-white-on-orange-512.jpg` | 橙底白字方图，用作头像或社媒 | 设计素材归档 |
| `juju-mark.svg` | JuJu 3D 角色标，1.1MB。只用在品牌图里，网页上不用 | Figma |
| `juju-app-icon-square.svg` | App 图标矢量，1.1MB，网页上不用 | Figma |

Logo 源文件 `.ai`不进仓库。需要时找设计团队要。

## App `app/`

| 文件 | 用途 | 来源 |
|---|---|---|
| `app-icon-juju-square-1025.png` | App Store / 下载引导区用的方形图标 | 设计素材归档 |
| `app-icon-juju-rounded-824.png` | 带圆角的图标，用在网页的下载 App 卡片上 | 设计素材归档 |
| `sticker-pack-spec.png` | 贴纸素材规范：封面和素材都是 500×500 PNG，四周留 30px，白色外描边 10px | 设计素材归档 |

## 品牌人物 `people/`

| 文件 | 用途 | 来源 |
|---|---|---|
| `maya-portrait.jpg` · `danny-portrait.jpg` | 两位代言人的设定照 | AI 设定图（2026-10-14）；Maya 于 2026-10-15 改用 Google Play feature graphic 里的女性做脸部参考 |
| `maya-3-styles.jpg` · `danny-3-styles.jpg` | 锚点跨风格示例：大头潮玩、3D 动画、跑团微缩 | 同上 |

使用规则见设计页第 02 节「品牌人物」。

## 图标 `icons/`

- 共 58 个 SVG，来自 Figma 组件库 `136:20281`–`136:20339`。黑色描边和填充已改为 `currentColor`。
- `sprite.svg` 由 `build.py` 生成，不要手改。每个图标是一个 `<symbol id="i-<文件名>">`，另外有一个 `logo-wordmark`。
- 用法：在页面里内联一次 sprite，然后写 `<svg class="jjb-icon" aria-hidden="true"><use href="#i-cart"/></svg>`。颜色跟随文字颜色。
- 加新图标：把 SVG 放进 `icons/`，然后跑 `python3 build.py`。
- 已知问题：缺 `report`。`close_circle` 和 `inspire` 里有灰色填充，不会跟随 `currentColor`。

## 动效视频 `motion/`

720p 压缩预览版（H.264，无声，透明底已铺白）。上线需要原片时找设计团队。

| 名称 | 文件 | 用途 |
|---|---|---|
| 品牌动效 横版 1920×1080 | `brand-landscape.mp4` | 独立站横幅、视频封面 |
| 品牌动效 方版 1200×1200 | `brand-square.mp4` | 独立站方形位、社媒 |
| 品牌动效 竖版 1080×1920 | `brand-portrait.mp4` | 手机首屏、短视频 |
| App 登录页 方版（快/慢） | `app-login-fast.mp4` / `app-login-slow.mp4` | App |
| App 开屏 | `app-splash.mp4` | App |
| App 下滑刷新 | `app-pull-refresh.mp4` | App |
| 骨架屏 | `skeleton.mp4` | 节奏参考（网页用 `.jjb-skeleton`） |
| 列表点赞 / 详情页点赞 | `like-list.mp4` / `like-detail.mp4` | App |
| 换头像 | `avatar-change.mp4` | App |
| 灵感饼干按钮 | `inspire-cookie.mp4` | App |
| 创作按钮弥散光效 | `create-glow.mp4` | App |
| 内容流上滑引导 | `feed-swipe-guide.mp4` | App |
| 撒花 | `confetti.mp4` | App 成功反馈 |


## 不在这里的素材

- 商品图：用 Shopify CDN 上的商品原图。playground 只用了 4 张做示例，价格也是示例。
- UI 截图包 、包装图、Onboarding `.mov`：在设计团队的素材归档里，还没有整理成规范。

## 品牌背景 `backgrounds/`

| 文件 | 用途 | 来源 |
|---|---|---|
| `make_backgrounds.py` | 生成器。颜色取自 `tokens.css`，`&` `!` 取自 Outfit 字体，其余图形手绘 | 按 GP feature graphic、礼盒侧面、感谢卡重绘（2026-10-15） |
| `<变体>--<尺寸>.svg` | 4 种变体 × 6 种尺寸，可直接放进设计稿 | 同上 |
| `previews/*.png` | 设计页预览图 | 同上 |
| `glyphs.svg` | 底纹图形一览 | 同上 |

全尺寸 PNG：`python3 assets/backgrounds/make_backgrounds.py --png`，输出到 `backgrounds/out/`（已 gitignore）。设计源文件到位后替换脚本里的 `GLYPHS`。用法见设计页第 01 节「品牌背景」。

## 品牌包装 `packaging/`

| 文件 | 用途 | 来源 |
|---|---|---|
| `flip-box.jpg` | 14×14×14cm 磁吸翻盖礼盒正反面（5–10cm 小人） | 飞书「JuJuBit 设计素材归档 · 品牌包装」 |
| `double-door-box.jpg` | 14×14×9cm 双开门硬盒正反面（5cm 以下） | 同上 |
| `flip-box-structure.jpg` | 翻盖盒结构、海绵内衬、感谢卡尺寸 | 同上 |
| `thank-you-cards.jpg` | 10.8×8cm 感谢卡三版 | 同上 |

压缩预览版。刀版、印刷文件找设计团队。AI 出图里出现盒子时，把 `flip-box.jpg` 作为参考图传入。
