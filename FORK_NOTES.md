# 复刻定制说明（lanyaojin/fnmedia-ext）

本复刻基于上游 yujian0815/fnmedia-ext v0.2.39（2026-10-31，提交 9f6e5fe）。
每周五早上 3 点对比上游并合入更新，合入时保住下面这些定制；
合完只汇报，不自动打 FPK、不自动装到 NAS，装不装由用户确认。

## 定制 1：补上游 lite 版缺失的两个函数（2026-10-31 实测补丁）

- `proxy/providers.py`：`source_priority(source, overrides)`。
  上游 lite 版没有这个函数，导致搜索聚合崩溃、`/v/api/ext/status` 500、
  所有片的 preset.m3u8 返回 503“暂无可播片源”。
  语义与 `config.set_source_priority` 一致：用户权重优先、钳制 ±100，
  未列出取源自身 priority/weight/score，否则 0。
- `proxy/app.py`：`_pan_match(url)`。
  上游 lite 版没有这个函数，导致 preset 500、播放器报“Trim PRC 查询超时”。
  CMS 直链返回 None，仅常见网盘域名返回带 name 的 dict。

若上游后续版本已补这两个函数，同步时以官方版本为准，删掉本复刻的补丁。

## 定制 2：按分类隐藏媒体库（2026-10-31 用户要求）

- 配置键：`hidden_catalog_categories`（海量四库）、`hidden_chart_categories`（热门榜单四库）。
- 默认值均为 `["anime"]`：电影、剧集、综艺显示，动漫不显示，综艺暂不限制。
- 生效位置：`mediadb/list`、`mediadb/sum` 跳过被隐藏的分类；
  `/v/api/ext/libs` 给每个库加 `hidden` 字段，供管理台展示。
- 改法：POST `/v/api/ext/config`，body 里带
  `{"hidden_catalog_categories": [...], "hidden_chart_categories": [...]}`，
  仅接受 `movie` / `tv` / `anime` / `variety`，非法值丢弃、去重保序。
- 范围说明：这只是展示层隐藏，不拦搜索、不删后台数据。
  搜片名仍能搜到动漫（例如死神、火影忍者、海贼王），孩子在库里翻不到动漫区。
  直接拿库 guid 打开被隐藏的库也不拦，这是展示隐藏不是访问控制。

## 定制 3：短剧不显示（2026-10-31 用户要求）

- 海量库分类聚合本身已排除含“短剧”的子类，所以短剧没有独立的库卡片。
- 搜索层面：`proxy/config.py` 的 `JUNK_KEYWORDS` 默认列表加了“短剧”，
  标题或备注含短剧的搜索结果不再注入。
- 已有安装注意：`state/config.json` 里已保存的 `junk_keywords` 会覆盖默认值，
  所以在已有 NAS 上装了复刻版 FPK 后，要去管理页“噪音关键词”点“恢复默认”
  （或手动加“短剧”），短剧搜索过滤才生效；库隐藏是新增键、没有旧值覆盖，
  装完重启即生效。

## 当前 NAS 实况（2026-10-31）

NAS 上正在跑的是上游 v0.2.39-lite + 定制 1 的两个补丁（2026-10-31 直接在 NAS 上打的），
还没有装定制 2、定制 3 的复刻版。复刻版打 FPK、装 NAS 须用户另外确认，不自动做。

## 定制 4：源健康阶梯停用、自由筛选预设、海量库自定义子库（2026-11-01 开发，分支 feat/health-presets-custom-libs，未部署）

- 源健康阶梯停用：3 连败判死，15 分钟 → 24 小时 → 3 天封顶，绝不永久停用
  （源会波动，维护后可能恢复）。停用中的源连续 2 次可用即自动恢复，
  可用指起播成功或管理页探活首字节成功；单次成功只计恢复计数；
  3 天期满后源重新参与，连续可用即清零重算；手动恢复仍可提前恢复。
  搜索跳过停用源（全部停用时回退不过滤），管理页可见 tier 与最后失败原因。
  码率只显示主清单 BANDWIDTH 解析值，无值显示“源未标码率”，不起播路径探测。
  搜索无结果不记失败，免得误杀小众片源。
- 自由筛选预设：用户自定义（隐藏分类 + 噪音词 + 启用源），可保存/激活/
  删除；非固定儿童模式；激活为部分应用，停用只清标记。
- 海量库自定义子库：父库窗口按 type_name 关键字过滤的视图，无需新源；
  guid 稳定生成，隐藏复用现有机制；子库 total 为父库上界估计。
- 管理页 UI 本批未改，过渡期用 curl 调新接口。
- 部署注意：免密部署脚本现只认 app/config/providers 三个文件，
  本批的 sourcehealth/catalog/streaminfo 按原样上不了 NAS，
  部署前须先扩展脚本允许文件清单（特权改动，须用户确认）或手动换文件。

## 当前 NAS 实况（2026-11-01）

NAS 跑的是复刻版 lib-controls 分支（定制 1+2+3+4+5，2026-11-01 07:29 部署，备份
/vol1/1000/备份/fnmedia_weekly_20261101_072903；随后又补了一个 ↑/↓ 排序修正，见定制 5 末尾）。

## 定制 5：单库控制——启用 / 排序 / 源筛选 / 关键词过滤（2026-11-01 开发，分支 feat/lib-controls，已部署）

> ⚠ **已移除（2026-11-06，用户明确要求以作者/上游为准）**：上游 v0.2.72 已原生提供虚拟库统一管理（`proxy/vlibs.py`：`lib_order` / `lib_hidden` / `lib_placement` / `lib_anchor`，以及 `app.py` 的 `_virtual_lib_list()` / `/v/api/ext/libs`）。复刻定制 5 用不同配置键（`disabled_lib_guids` / `library_order` / `lib_sources` / `lib_keywords`）与不同逻辑，导致管理页勾选后显示仍按复刻旧设置走、与上游原生 UI 冲突。按复刻维护原则（作者已添加的功能，复刻不重复添加，以官方版本为准），定制 5 已于 2026-11-06 从复刻库中删除，改用上游原生实现。删除范围：`config.py` 的 4 个配置键与 11 个相关方法、`app.py` 的 4 个辅助函数＋5 个专属接口（`/lib/enable`、`/lib/move`、`/lib/order-guids`、`/lib/sources`、`/lib/keywords`）＋可见性/排序/源/关键词过滤逻辑、`catalog.py` 的 `filtered_window` 与 `allowed_sources` 透传及 `match_keywords` / `_allowed_key` / `_brief_keywords_hay` 辅助函数、`admin_ui.py` 恢复为上游原生（去掉每卡开关/↑↓/源多选/关键词输入与「⑤ 自定义子库」一节）。定制 2、3、4 全部保留；自定义子库（定制 4）本身仍在，改走上游原生 UI 的主库列表显示。旧 `config.json` 里若残留这 4 个键，现已无人读取，可忽略。以下为历史记录，仅供参考。

- 每张虚拟库卡（热门四库、海量四库、自定义子库）在管理页「虚拟媒体库」上
  直接可调：启用开关、↑/↓ 排序、置顶（保留）、源筛选、关键词过滤。
- 启用：`disabled_lib_guids`，停用的库在飞牛 App 里整张不出、直接打开也
  返回空（与整组开关关闭一致）；管理页仍列出停用的库（灰显），随时可
  重新启用，停用绝不能让库在管理页里消失。与定制 2 的分类隐藏不同：
  隐藏只影响列表展示，停用还拦直接打开。
- 排序：`library_order`，展示顺序 = 置顶组在前、组内按此顺序；未列入的
  新库按原有顺序追加在组末，永不消失。↑/↓ 在完整展示顺序里动一格
  （不是只在类型组内动），跨置顶边界时被移动库的置顶态翻转为邻居的
  置顶态，保证点一次、动一格。⚠ 首版 ↑/↓ 曾传组内子序列，导致整组
  瞬移到最前（2026-11-01 NAS 实测发现），已修正为完整展示顺序，
  修正后单测与 NAS 实测均通过（两张测试子库一格一格移动、边界正确）。
- 源筛选：`lib_sources`（{guid: [source_id]}），缺失或空 = 全部启用源。
  海量库限制深翻的规范源与回退链；热门库限制点开某部片时聚合搜索的源；
  自定义子库默认继承父库筛选，单独设置后优先于父库。未知源 id 读时丢弃，
  绝不崩溃；健康停用的回退只在筛选后的池子里算，不会把排除的源放回来。
- 关键词过滤：`lib_keywords`（{guid: {include, exclude}}，各最多 20 个、
  每词最多 30 字），在条目层过滤：海量库与子库按扫描窗口过滤、热门库按
  有限榜单过滤；匹配看标题/备注/子分类名子串，exclude 优先于 include。
  热门库点开解析时，筛选指纹记在解析产物里，筛选变化后旧解析下次点击
  自动按新筛选重新解析；失败短时记忆在筛选变化时按库清除。
- 默认全部等于现状：全部启用、顺序即现顺序、源即全部、关键词为空，
  部署后不改变任何可见行为，只有用户在管理页点了开关才生效。
- 管理页 UI 本批改了（admin_ui.py）：每张卡加启用开关、↑/↓、源多选、
  关键词输入框，另加「③ 自定义子库」一节；其余页面不动。
- 部署注意：免密部署脚本须先把 admin_ui.py 加进允许清单（特权改动，
  须用户确认），再用当次 sudo 密码部署；providers/sourcehealth/streaminfo
  本批未动，不用重传。

## 每周同步 2026-11-06：上游 v0.2.39 → v0.2.72（30 提交，已合入复刻库 main）

- 上游官方已补两个缺失函数：`providers.source_priority`（带 DEFAULT_PRIORITY
  默认权重表）与 `app._pan_match`（_PAN_PROVIDERS，覆盖夸克/UC/阿里/百度/
  迅雷/115/天翼/移动）。按本文件约定以官方版本为准，复刻补丁已删除。
  调用方只用真值判断与 .get("name")，官方返回体兼容；set_source_priority
  保存时已钳制 ±100，官方版不钳制无影响。
- 合入的上游能力：远程 T4 订阅源（t4*.py）、本片线路预测（linepredict.py）、
  榜单绑定持久化/预热模式（chartbind.py、prewarm_mode）、虚拟库统一管理
  与子账号授权（vlibs.py、fnusers.py）、搜索提速（够快即返回、聚合缓存池）、
  起播一次出正片、源级熔断、网盘线路修复、XML 订阅、资源站体检、管理页黑屏
  修复与后台重构。另有 moo.json（Moo 应用源协议）与 wheelhouse 离线依赖。
- 定制 1–5 全部保留：分类隐藏（动漫默认藏）、短剧噪音词、源健康阶梯停用
  （DEAD_FAILS=3、15 分钟→24 小时→3 天，拒绝上游 5 次/3 分钟的放宽）、
  自由筛选预设、自定义子库、单库控制（启用/排序/源筛选/关键词过滤）。
  合并时另修两处上游与复刻的正面冲突：
  ① `/v/api/ext/lib/order` 路由撞车：上游版（vlibs 库键顺序＋位置）优先，
  复刻版（整存 guid 顺序）改名 `/v/api/ext/lib/order-guids`；管理页 ↑/↓
  仍走 `/lib/move`（复刻）与 `/lib/order`（上游 lib-manage），函数重名
  moveLib 已拆为 moveLib（上游，key±1）与 moveLibByGuid（复刻，guid up/down）。
  ② `_virtual_lib_list`：hidden 取上游手动隐藏，分类隐藏另存 cat_hidden，
  管理页据此分别显示“已隐藏”与“分类已隐藏”。
- ⚠ NAS 未随本次同步更新（2026-11-06 仍跑 11-01 部署版），两个原因：
  ① 合并后的 app.py/config.py/providers.py/catalog.py 顶层 import 了上游新模块
  （netutil、t4*、vlibs、fnusers、chartbind、linepredict），而免密部署脚本
  只认 7 个文件名，单换 7 文件会在 NAS 上 ImportError、触发回滚；
  ② 同步当夜家里局域网不通（WRT 上 Tailscale 掉线，fnos-direct 连不上，
  待用户重启 WRT 或 Tailscale 服务）。NAS 更新须等部署脚本允许文件清单
  扩展（特权改动，须用户确认）＋局域网恢复后，白天补做。
- 本次合并本地验证通过：py_compile 全过、无重复顶层定义、无路由撞车、
  FastAPI 导入冒烟通过（101 路由）、_virtual_lib_list 实跑正常（动漫
  cat_hidden=True）。推送到 GitHub 与 NAS 部署待后续步骤（见当周同步报告）。
- ⚠ 补充（2026-11-06 同日，合并后）：用户明确要求以作者为准，定制 5
  已随后移除、改用上游 v0.2.72 原生虚拟库管理（见上文「定制 5」一节开头的
  移除说明）。此后复刻保留的定制为 2、3、4（定制 1 已于本次合并时随上游
  补齐而删除）。

## 每周同步 2026-11-13：合入上游 v0.2.72 → v1.1.0（保留定制 2、3、4）

- 上游 HEAD：380a86e（v1.1.0，2026-11-12）；复刻合入前 HEAD：d0bac97
  （v0.2.72 + 定制 5 已移除）。上游本周 21 个提交，全是发布/moo.json
  提交，实际代码变化在 v0.2.73 → v1.0.0 → v1.0.1-beta.1–4 → v1.1.0。
- 合入的上游改动：全端续播打通（#EXT-X-START 注入、起播定位兜底、历史快照
  驱动续播）、片头/片尾/中段跳过（skip_marks.py）、管理页按功能域重归纳
  （admin_ui.py 大改）、无安卓订阅与管理闭环（DRPY/JS 源即时同步、Guard
  只报告不导入）、订阅管理（subscriptions.py、刷新周期/失败退避）、源批量
  探活（source_probe.py）、网盘扫码（panqr.py）、二级目录首次加载修复、
  冷片 genres 修复、去广告中位数防误判、统一版本与升级（只发统一包，
  lite/full 不再分资产）、播放基线 v0.2.42 秒播保持。
- 合并：仅 1 处冲突（proxy/catalog.py 的 __init__ 缓存定义：复刻
  _custom_cache/_filtered_cache 与上游 _standalone_cache），两边都保留，
  无硬合。其余文件自动合入。admin_ui.py 与上游 v1.1.0 完全一致——复刻在
  管理页本无定制（定制 5 的管理页部分已于 11-06 随定制 5 删除），无内容丢失。
- 保留的定制：2（分类隐藏，动漫默认藏）、3（噪音词“短剧”）、4（源健康
  阶梯停用 DEAD_FAILS=3、15 分钟→24 小时→3 天；自由筛选预设；自定义子库）。
  定制 1、5 已删（上游已原生提供）。拒绝上游的改动：无（本周上游未再动
  源健康阈值；v1.1.0 的源探活与阶梯停用不冲突）。
- 本次合并本地验证：py_compile 全过；无重复顶层定义；FastAPI 导入冒烟通过
  （108 路由；source_priority({'id':'ffzy'})=45；_pan_match 夸克返回 dict、
  CMS 直链返回 None；hidden 默认 ['anime']；junk 含“短剧”；DEAD_FAILS=3；
  _virtual_lib_list 实跑 9 库，动漫 cat_hidden=True）；admin_ui 内嵌 JS
  node --check 通过；上游测试套件 261 通过 / 57 失败，与纯上游 v1.1.0
  的失败集完全一致（合并未引入新失败；失败为上游自身环境相关）。
- 未合入（推不上去，非放弃）：二进制文件——wheelhouse 新增 2 个 .whl
  （离线依赖）、proxy/assets/wechat-qr.jpg（新增）、alipay.jpg、
  placeholder.ts（上周已列）；.github/workflows（token 缺 workflow 权限）。
  不影响 NAS 插件运行。
- NAS 更新见当周同步报告（hidden_files/weekly-sync-2026-11-13.md）。
