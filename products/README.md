# 商品展示媒体

`wanderlite.png`（P1003）、`drypack.png`（P1018）、`budgetpack.png`（P1049）复制自
`docs/previews/assets/`，由内置图像生成工具于 2026-09-09 生成。完整生成记录在
`docs/previews/assets/图像生成记录.md`。

这些图片仅展示虚构商品的概念外观，**不是平台商品实拍，不证明某个 SKU 的颜色、尺寸或材质**。
接口始终标记 `image_kind: "illustration"`，页面应保留“商品示意图”标识；切换 SKU 不改变该说明。
没有媒体的商品返回 `image_url: null`、`image_kind: "placeholder"`，由前端展示品类图标或占位内容。

目录内评分与评论数来自版本化评测数据，`rating_is_live` 为 `false`，不得表述为实时评分。

## 2026-10-10：32 类商品示意图库

新增 `catalog-atlas-a-v1.png` 和 `catalog-atlas-b-v1.png`，通过内置 image_gen 生成，各为 4×4 等分图集。原始图完整保留，页面用 SVG 视口呈现对应单元，不需要下载 32 张重复文件。完整生成规格见 [generation-20261010.json](generation-20261010.json)。没有外站图片、真实品牌标志或平台图片授权依赖。

- A 图：背包、收纳袋、颈枕、充电器、头戴耳机、移动电源、扩展坞、保温瓶、露营灯、睡袋、窗帘、收纳盒、杯子、玻璃餐盒、手冲壶、保鲜袋。
- B 图：台灯、笔记本支架、笔记本、宠物包、饮水机、婴儿浴巾、分装瓶、吹风机、折叠凳、行李箱、旅行三件套、登山杖、眼罩、耳塞、证件包、行李秤。

映射源是 `app/presentation/assets/product-media-v1.json`，由 `python -m scripts.build_product_media` 根据已知目录构建并提交。运行时按精确商品 ID 或 SKU 读取，**不按标题猜图**。新图为同类商品概念图；例如背包的不同容量、不同语言条目可以共用示意外观，不代表它们实际长得一样。

`GET /commerce/product-media` 只公开展示注册表，不包含买家信息；前端统一消费。新搜索结果、历史卡片、收藏、订单、详情及工具结果小卡均可补图，无需重写商品数据库或历史快照。工具输入输出及冻结评测商品集保持原样。真实目录已经提供的图片优先。

本批覆盖 catalog-v3 的 3,440/3,700 件商品，含原有 3 件专属示意图；其余 260 件仍占位。新增/替换图片时需核对商品类型、更新映射和素材文件版本，并验证刷新、错误回退及快照不变性。页面必须保留“商品示意图 · 非实物照片”说明。


## 2026-11-24：独立 ShopWise Demo 的包型与图片校正

以下映射仅用于 `frontend/src/demo/workspace.ts` 的独立演示目录，不改正式商品媒体注册表或后端数据。

| 演示商品 | 图片 | 定位与容量 |
| --- | --- | --- |
| Metro 商务背包 | `businesspack.png` | 商务通勤，22L 为演示设定 |
| TrailMini 户外小背包 | `outdoorpack_s.png` | 用户指定 12L，短途户外，不设电脑保护层 |
| CrossDay 日常斜挎包 | `crosspack.png` | 用户指定 14L，日常斜挎，不适配电脑需求 |
| AirTrail 户外背包 | A 图集首格 | 按用户校正为 35L 户外徒步包，移除商务定位及电脑保护层 |

保留 WanderLite、Everyday 与 DryPack 的独立图片。移除重复使用 A 图集背包图的 Summit 演示条目，避免同一外观被随意设成不同商品。图集通过显式 SVG clipPath 裁切单元，宽高不同的卡片与详情视口均不能露出相邻商品。

`businesspack.png`、`outdoorpack_s.png`、`crosspack.png` 由用户在本次提供；不将其登记为此前 AI 生成图，也不将前面关于旧图集“无真实品牌标志”的说明扩展到新图片。新增图片的外部来源与授权证明未提供，本记录不作授权结论；原始图片不改写。

12L、14L 与 35L 来自用户说明；价格、重量、材质、电脑适配、配送与库存等其余字段均为 Demo 合成设定，不从照片推断真实规格。所有展示仍保留“商品示意图 · 非实物照片”标识。

## 2026-11-27：首页场景抠图

`scenes/` 保存 imagegen 基于现有商品图制作的透明背景衍生图，仅供独立 Demo 首页入口展示：`metro-cutout.png` ← `businesspack.png`，`trailmini-cutout.png` ← `outdoorpack_s.png`，`crossday-cutout.png` ← `crosspack.png`，`airtrail-cutout.png` ← `catalog-atlas-a-v1.png` 左上背包。不替换原图，不改变结果商品媒体、规格或检索逻辑。生成式背景去除可能产生细节差异，仍属于商品示意图，不作为实物或 SKU 证明。
