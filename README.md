# NP / LXP / FR / SKT 收割素材看板

复刻「Facerinna 收割广告看板」的 UI 与数据分析逻辑，数据源为 **NP / LXP / FR / SKT 四个品牌在 DMS 的 IG 投放数据**：NP、LXP 覆盖印尼 ID + 马来 MY，FR、SKT 覆盖马来 MY（共 6 个品牌×市场组合）。

提供两种形态：

| 形态 | 地址 | 说明 |
| --- | --- | --- |
| **实时版（Cloud Run）** | https://np-lxp-harvest-dashboard-1002667285186.asia-southeast1.run.app | 自带后端，页面右上角「刷新数据」按钮可实时向 DMS 拉取最新数据 |
| 静态版（GitHub Pages） | https://hujinweixtc-rgb.github.io/np-lxp-harvest-dashboard/ | 纯静态快照，只读 |

## 功能

- **素材快照**：素材明细与 DMS 素材页直接显示素材封面（视频显示 OSS 抽帧 + ▶ 角标，点击打开原素材）。
  DMS 素材卡片指标条为 花费 / 订单 / CTR / ROI + **CPC**（第 5 项跨整行显示，悬停可见口径提示）。
  DMS/OSS 域名有 Referer 防盗链，图片/视频统一走 `/media-proxy` 代理（live 同源；static 回退到同一个实时后端）。
  视频按 Range 分片转发（默认 8 MiB/片）：Cloud Run 单次响应上限 32 MiB，DMS 视频常见 20~60 MiB，
  整段转发会被平台掐断成 500，浏览器表现为「视频播不了 / 不支持的源」；分片后进度条拖动也正常。
  播放地址一律还原成原始 mp4（`?x-oss-process=video/snapshot` 只是封面 JPG，不能拿来播）。
  视频 206 响应带 `Vary: Range` 且只做私有缓存，避免浏览器把某一段复用给别的 Range。


- **数据概览**：花费 / GMV / ROI / 曝光 / 点击 / 订单 / CTR / CVR / CPA / CPC 等 KPI，支持对比（上一周期 / 上月 / 自定义区间）
- **每日趋势**：12 个可选指标（最多同时 6 条），每条按自身量级独立缩放，对比虚线联动，图例可点选显隐
- **品牌 × 市场大盘**：NP / LXP × 印尼 / 马来、FR / SKT × 马来 的花费、GMV、ROI、CTR、客单价、CPA、CPC 汇总
- **图文 vs 视频**：素材类型分布
- **产品排序**：按花费 / ROI / 单量 / CTR / CPC / GMV / CVR 排序
- **品类 × 标签子页**：独立 Tab，按产品名关键词把素材归入品类（套装/组合、洁面、面霜/B5、精华、防晒、沐浴露、洗发造型、止汗、唇膏、底妆、其他）。表头按「产品维度（品类/产品）→ 一级漏斗 AWA / 二级漏斗 Top5 / 三级漏斗 top3 → 素材数量 / 费用占比 / 订单占比（当前大盘） / CPM / CPC / ROI / 订单 △ / CPM △ / CPC △ / ROI △」展开，一级/二级可点箭头钻取，沿用标签树的素材创建月与达标线口径
- **标签分析**：采用 DMS 官方一二三级标签字典（`refresh_labels.py` 拉 `kol/material/label/listByLevelAndParentId`，含 `category` 与 `parentId`），素材标签按 id 取官方标准名（Tab / 多空格排版归一），缺失层级沿 `parentId` 自动回溯补全。一级 → 二级 → 三级三层的花费、订单、ROI 分布，以及树状图与层级汇总表（达标线按收割三大类 awa / consi / conv 分档，仅该分档字段参与判定）
- **素材明细**：逐素材的 Ad name、国家、产品、类型、标签、花费、曝光、链接点击、订单、GMV、ROI、CPM、CTR、CVR、CPA、CPC
- **卖点 / 文案关键词交叉表**：视觉模型从素材快照提取的卖点词 / 文案词，按花费 / CTR / CPC / 订单 / ROI 点表头切换排序，各取 Top 40
- **CPC 口径**：统一为 `花费 / 链接点击`（素材行用 `linkClick`，大盘行用 `linkClicks`，0 点击记 0，两位小数），筛选栏「指标区间」可按 CPC 区间过滤，6 张表表头、**DMS 素材快照卡片**、DMS 素材排序、CSV 导出与分享链接 URL 均含 CPC
- **级联筛选**：品牌 → 国家 → 产品 → DMS 一级标签 → DMS 二级标签 → 策划PIC 逐级收窄，每个下拉只列出当前上游口径下实际有素材的值（如只选 SKT 时国家下拉仅显示 MY），上游变化时失效的下游已选项自动剔除。策划PIC 直接取 DMS 素材库 `planPicName`（如 Helen / Faye / Linda），同时作用于主看板与 DMS 素材视图，并写入分享链接 `pic` 参数
- **华人素材维度**：中文文案素材并集口径打标（`isChinese`，来源记 `chineseSource`：name / image / name+image）——命名含「华人」或独立词 `CN`，或 `image_themes.json` 的 OCR 画面原文含汉字。命名标记不依赖关键词缓存、画面判定随增量刷新自动增多。筛选栏「华人素材」三态（全部 / 仅华人 / 非华人，URL 参数 `cn`）；概览页「华人素材分析」面板始终对比全部 / 华人 / 非华人的素材数、花费、订单、GMV、ROI、CPC、CPA、CPM，并列出华人素材分产品、分标签（收割三大类 + 一级标签）明细
- **国内 / 本地化图文对比**：按 DMS 策划 PIC（`planPicName`）判定——含 `Helen` 或 `Linda`（如「李雨帆Helen」「何琳玉Linda」）= 国内图文，含 `Faye` 或 `陈耀菲`（「陈耀菲 Faye」）= 本地化图文，其余为其他策划。概览页独立面板，默认只看图文，可切换视频 / 全部；跟随品牌、国家、产品、标签、日期等全局筛选，但不受「华人素材」三态影响。三组卡片（素材数 / 花费 / 订单 / GMV / ROI / CPC / CPA / CPM，带环比），下方两张表按品牌·市场、按产品 × 分组对比国内与本地化的花费 / 订单 / ROI / CPC
- **DMS 素材库**：包含封面预览、视频快照、下载链接（直连 OSS）
- **导出**：一键导出当前视图的所有表格为 Excel / CSV，支持「分享链接」（筛选条件写入 URL）
- **CN / EN 双语**：右上角语言切换（参考 Facerinna 看板样式），全量翻译筛选栏、Tab、KPI、表头、状态栏、提示文案；品牌 / 国家 / 素材编号 / 广告名 / 产品标签名等数据专有名保持原样。语言写入 URL 参数 `lang=EN` 与 localStorage，分享链接保留语言。切换会重载页面，保证脚本加载时按正确语言构建表头常量
  - **卖点 / 文案标签英文化**：`image_themes.json` 每个标签在 `zh` 之外新增 `en` 字段（智谱 glm-4-flash 免费模型批量翻译，缓存 `data/theme_en_cache.json`，`scripts/translate_theme_en.py --all` 增量补翻 / `--apply` 回写）。EN 模式下卡片标签、卖点/文案关键词分析表、素材大图弹窗同时显示**英文译文 + 画面原文 `src`**（英文为主、原文为辅；关键词表头为 `English / Original`）；CN 模式保持「原文 + 中文」不变。缺 `en` 时自动回退画面原文 `src`，再回退 `zh`
  - **产品 / 标签名英文化**：`data/product_en_from_xlsx.json` 保存《投放产品名称管理.xlsx》原始对照（206 条），`scripts/build_display_en.py` 合并 Excel 英文简称、视觉标签译文缓存与人工补充词典，生成 `data/display_en.json`。EN 模式下产品下拉、华人素材分组、DMS 一/二/三级标签树、素材形态、搜索框 / Min / Max 占位符全部英文；中英混排标签自动剥掉中文部分。DMS 原始素材名 / Ad name 作为专有名保留原样

## 标签体系说明

DMS 里素材标签分两套体系（`category` 字段区分）：

| category | 含义 | 规模（每品牌） | 常见标签 |
|---|---|---|---|
| `design_igad` | 素材内容标签 | L1 326 / L2 1985 / L3 445 | 功效 Function、BA、产品对比集合、多品、痛点、前后对比、场景、种草Consi、AWA |
| `test_direction` | 测试方向标签 | L1 217 / L2 121 / L3 79 | Awareness、Consideration、Conversion、GIRL MATH、直播间切片、PUGC |

看板的「DMS 一级 / 二级 / 三级标签」列与树状图基于官方标签（未打标的素材归入「未标注」组，排在最后）。

**一级标签归一口径（2026-11-18）**：`scripts/build_data.py` 的 `canonical_primary_tag()` 按
「DMS 一级标签 → 素材名 → 广告名」顺序匹配别名，命中即把 `tag1` 改写为三大类之一：

| 归一后 | 命中写法 |
|---|---|
| `conv` | `CONV` / `CONVE` / `CONVI` / `conversion` / 转化 / 促销 / 大促 |
| `consi` | `CONSI` / 种草 |
| `awa` | `AWA` / 品牌 / `brand` / `awareness` |

字母别名用字母边界匹配（`_conve_` 能命中，`convenient` 不会）。原始 DMS 标签完整保留在
`tag1Raw`；`harvestTag` 与新 `tag1` 保持一致，达标线分档与一级标签不再脱节。
不命中别名的官方标签（如「功效 Function」「BA」）保持原样，仍是独立一级标签。

> 注：NP-ID 约 42%、LXP-MY 约 50% 的素材在 DMS 里本身就没打标签（素材库列表、素材分析页、单素材回捞、广告名四个途径交叉验证一致），这部分无法通过接口补齐。

## 筛选维度

品牌、国家、素材来源（设计素材 SC / 剪辑素材 JJ）、产品、**策划PIC（DMS `planPicName`）**、一级标签、二级标签、素材类型、素材创建时间、关键词搜索、日期区间 + 对比；指标区间支持花费 / 订单 / ROI / **CPC** 四组「介于 最小值 / 最大值」过滤。

## 实时刷新（Cloud Run 版）

页面右上角徽章显示运行形态：`live` = 已连后端，`static` = 静态托管（此时不显示刷新按钮，行为与原来完全一致）。

- **单击「刷新数据」**：快速刷新（约 2–3 分钟）——重拉大盘聚合 + 素材投放窗口（`advertisedPage`，含趋势/明细回补）+ 重新组装看板数据。
- **Shift + 单击**：完整刷新（约 6–8 分钟）——额外重拉整张广告表并识别新增素材、重刷全部近期素材的趋势明细。

刷新在服务端后台线程执行，页面轮询进度并实时显示阶段；完成后自动重新加载数据，**当前筛选条件保持不变**。

补充说明：

- DMS 当天花费**次日结算**，所以当天数字偏小属正常；刷新能拿到当天未结算的实时投放。
- 刷新结果会备份到 GCS，实例回收后冷启动仍能取到最新数据（而不是退回镜像快照）。
- 同一时刻只允许一个刷新任务，重复点击会提示「已有刷新任务在进行中」。

### 每天自动刷新

`.github/workflows/daily-refresh.yml` 每天早上 **8:30（北京时间）** 通过 GitHub Actions 调用
`POST /api/refresh?quick=1`，并每 30 秒轮询状态直到完成（兼作实例保活，避免刷新途中被回收）。
所以早上打开看板即是当天最新数据，无需手动点。

- 手动跑一次：仓库 Actions 页 → `daily-refresh` → Run workflow（可选 `quick` / `full`）
- 之所以用 Actions 而非 Cloud Scheduler：当前 GCP 账号虽有 `run.admin` / `secretmanager.admin`，
  但没有 `cloudscheduler.jobs.create` 权限。

## 数据来源与口径

数据来自 DMS `igad` 模块（`/api/admin-api/igad/...`）：

| 接口 | 用途 |
| --- | --- |
| `igad/advertisement/allPage` | 素材库（按国家隔离，是本看板的行集合来源） |
| `igad/advertisement/advertisedPage` | **素材分析素材页**：素材在窗口内的精确 花费 / 曝光 / 点击 / 链接点击 / 订单（按月分桶抓取，是窗口口径的权威来源） |
| `igad/advertisement/getAdvertisementDetials` | 单素材区间明细（曝光 / 点击 / 订单总量的摊分基数） |
| `igad/ads/page/all` | 广告投放明细，用于补充 Ad name / Campaign / 投放账号 |
| `igad/advertisement/getAdvertisementTrendByDate` | 单素材逐日 花费 / GMV（趋势曲线的数据底座） |
| `igad/stat/board/*`、`igad/ads/breakdown/*`、`igad/ads/product/board/selectAdDateBoardData` | 品牌 × 市场大盘（逐日 / 产品 / 素材类型 / 策划 / 人群维度） |

口径说明：

- `igad/advertisement/allPage` **按 `fm-country` 隔离**，因此 NP-ID 与 NP-MY 素材库不同；`igad/ads/page/all` **不按国家隔离**（跨市场全量池），仅作素材元信息补充；
- `dataFromType`：`2` = 设计素材（SC，DMS 页面「购物 GF」媒介），`1` = 剪辑素材（JJ）；
- **每日指标摊分**：趋势接口只给逐日 花费 / GMV，曝光 / 点击 / 订单来自区间明细总量，按当日花费占比摊到每一天；再用 `advertisedPage` 的**月度桶精确总量**校准桶内各天（最大余数法取整，保证窗口求和精确），桶外天数用「终身总量 − 各桶总量」的残差重摊，避免双重计数。这样任何与月界对齐的区间（如 10-01 ~ 10-14）都能与 DMS 素材页精确对上；
- 币种为 **USD**；
- 达标线（用于「成功率」）：ID `ROI≥5.6 / CTR≥0.64%`，MY `ROI≥5.2 / CTR≥0.90%`。

## 目录结构

```
index.html                 看板单文件（原生 JS + Canvas，无框架）
data/                      看板数据快照（镜像内置 + 本地输出）
raw/                       DMS 原始缓存（~920MB，已 gitignore）
raw.tar.gz                 raw/ 的精简压缩包（含 SKT-MY 后约 68MB，部署时生成，已 gitignore）
Dockerfile                 Cloud Run 镜像（python:3.13-slim + TZ=Asia/Shanghai）
deploy.sh                  打包缓存 + 部署到 Cloud Run
.gcloudignore              Cloud Run 构建上下文过滤（排除 raw/、config/）
server/app.py              Cloud Run 服务：静态托管 + 刷新 API + GCS 持久化
scripts/dms_api.py         DMS API 客户端（NP / LXP / FR / SKT 共六组合配置；token 从环境变量读取）
scripts/fetch_dms.py       首次全量抓取（带本地缓存）
scripts/refresh_board.py   大盘聚合增量刷新
scripts/refresh_adv.py     素材投放窗口（advertisedPage）按月分桶抓取 + 趋势明细回补
scripts/refresh_ads.py     广告表重拉 + 新增素材趋势/明细补齐
scripts/refresh_recent.py  近期活跃素材的趋势/明细重刷
scripts/build_data.py      原始数据 -> 看板 JSON
scripts/vision_theme.py    视觉模型提取素材快照主题词（智谱 GLM-4.6V-Flash 免费档）
scripts/pack_raw.py        raw/ -> raw.tar.gz（只打包管线实际读取的文件）
.github/workflows/         GitHub Actions（daily-refresh：每天 8:30 自动刷新）
scripts/setup_secrets.sh   把 token 写入 Secret Manager 并授权
```

## 图片主题词（视觉模型）

素材卡片下方与大图弹窗左下角的主题词，由 `scripts/vision_theme.py` 读取快照生成，
产物是 `data/image_themes.json`（按素材 key 索引）。模型用智谱 **GLM-4V-Flash**（`glm-4.6v-flash` 白天常 429，已切更稳的旧版），
官方免费档，不计费；补译用文本模型 `glm-4-flash`，同样免费。

```bash
export ZHIPU_API_KEY=你的key                       # bigmodel.cn → API Keys
python scripts/vision_theme.py --limit 300         # 按花费降序取前 300 条新素材
python scripts/vision_theme.py --all               # 全量素材（当前 9502 条，已成功的会跳过）
python scripts/vision_theme.py --brand NP --country ID --limit 100
python scripts/vision_theme.py --dry-run --limit 20  # 不调模型，仅用素材名规则兜底
```

- 已成功的素材默认跳过，可反复执行做增量；`--force` 强制重跑。
- **创建时间护栏**：默认只分析 `2026-09-01` 及之后创建的素材（可用 `--created-from` 或
  `DASH_THEME_CREATED_FROM` 调整；显式设为空串才取消限制）。历史素材的已有结果照常展示，
  但不再重复送模型，避免新品牌全量素材耗尽免费额度。
- 图片下载走阿里云 OSS 直连，视频用 `x-oss-process=video/snapshot` 取帧。
- 送模型前统一压到长边 1024 / JPEG q82（单张约 1150 输入 + 190 输出 tokens）。
- **防欠费护栏**：脚本只接受 `-flash` / `-flashx` / `-free` 结尾的模型名，服务端返回
  非免费档模型会立即中止。
- 图上文案会同时输出中文翻译（`onimageZh`），历史数据可用
  `python scripts/vision_theme.py --translate-onimage` 补译（免费文本模型 `glm-4-flash`）。

### 分析底稿（给其他 AI / BI 用）

`scripts/vision_theme.py` 跑完会自动调用 `scripts/export_themes.py`，把结果和素材
元数据、DMS 标签、投放指标拼成可直接消费的数据集，输出到 `data/theme_dataset/`：

| 文件 | 说明 |
|---|---|
| `themes.jsonl` | 一行一个素材（机器读取），含 `sellZh/sellSrc`、`copyZh/copySrc`、`onimage/onimageZh`、DMS 标签、花费/GMV/订单/ROI |
| `themes.csv` | 同上，UTF-8 BOM，Excel 直接打开 |
| `sell_keywords.csv` | 卖点关键词汇总（素材数 / 花费 / 订单 / GMV / ROI） |
| `copy_keywords.csv` | 文案主题关键词汇总 |
| `README.md` | 字段级数据字典 |

单独重跑导出：`python scripts/export_themes.py`（无分析数据时会安全跳过）。

## 凭据

DMS token **不写入源码**（本仓库公开，曾因此泄露过一次）。按优先级读取：

1. 环境变量 `DMS_TOKEN_NP` / `DMS_TOKEN_LXP` / `DMS_TOKEN_FR` / `DMS_TOKEN_SKT`（Cloud Run 从 Secret Manager 注入）
2. 本地文件 `config/dms_tokens.json`（已 gitignore），格式 `{"NP": "...", "LXP": "...", "FR": "...", "SKT": "..."}`

> ⚠️ 若 token 曾出现在提交历史中，请在 DMS 后台重新生成，然后执行
> `bash scripts/setup_secrets.sh` 更新 Secret Manager，并**重新部署服务**——
> `--set-secrets ...:latest` 在部署时会固定到当时的 secret 版本，只换 secret 不会自动生效。

## 本地复现

```bash
# 0. 配置凭据
mkdir -p config && echo '{"NP":"<token>","LXP":"<token>","FR":"<token>","SKT":"<token>"}' > config/dms_tokens.json

# 1. 首次全量抓取（结果缓存在 raw/，已 gitignore）
python scripts/fetch_dms.py            # 全部六个组合
python scripts/fetch_dms.py NP-ID      # 只抓某一个组合

# 2. 生成看板数据
python scripts/build_data.py

# 3. 本地预览
python -m http.server 8790
# 打开 http://127.0.0.1:8790/index.html

# 4. 增量刷新（等价于页面上的「刷新数据」）
python scripts/refresh_board.py && python scripts/refresh_adv.py && python scripts/build_data.py
```

## 部署 / 更新

```bash
# Cloud Run 实时版（每次改代码或 data/ 后执行）
bash deploy.sh

# raw/ 没变化时跳过全量压缩，复用现有 raw.tar.gz（也避开 Windows 下文件占用）
SKIP_PACK=1 bash deploy.sh

# 静态版：把新的 data/ 与 index.html 推到 GitHub Pages
git push origin main
```

- Cloud Run 内存固定 `4Gi`：FR-MY 全量 raw 加入后，2Gi 会在组装阶段 OOM 导致实例反复重启。
- 素材代理分片大小由 `DASH_MEDIA_CHUNK_MB` 控制（默认 8，单位 MiB，上限须低于 Cloud Run 的 32 MiB
  响应限制）。改 `server/app.py` 的代理逻辑后必须重新部署 Cloud Run；静态版页面由 `git push` 更新。
- 镜像内置 `data/`（含 `image_themes.json`）；冷启动 `gcs_restore` 只在 GCS 的 `generatedAt`
  比镜像更新时才覆盖。要上线一份本地合并的新缓存，确保它的 `generatedAt` 更新即可。
- 刷新成功后服务端会把 `materials.json` / `dms_materials.json` / `board.json` /
  `image_themes.json` 回写 GCS，供后续冷启动复用。

## FR 马来（FR-MY）

- DMS 域名 `web.bersamadms.com`，`fm-brandid=4` / `fm-country=my` / `tenant-id=202`，token 存于
  Secret Manager `np-lxp-harvest-dms-token-fr`（部署时以 `:latest` 固定版本，换 token 需重新部署）。
- 首次接入按全量历史（2025-06-01 起）拉取：素材库 5079 条、广告表 78450 行、逐素材趋势 10949 份、
  明细 6535 份、`advertisedPage` 4 个月桶；组装后进入看板的 FR-MY 素材 4808 条、大盘 452 天。
- FR 素材编号同样为 `SC*` / `JJ*`，图片域名与 NP / LXP 一致，媒体代理白名单无需改动。
- 卖点 / 文案关键词由免费视觉模型增量补跑：`DASH_THEME_BATCH`（默认 300）控制每次云端刷新最多分析
  多少条新素材，避免一次新增几千条素材把刷新任务拖到数小时；未跑完的下次刷新按花费降序继续。
- 2026-11-11 首次接入时，先在本地按花费降序预跑 FR 高花费素材，再只把 `status=ok` 的条目合并进
  `data/image_themes.json`，让合并缓存随镜像一起上线（冷启动 GCS 恢复只认更新的 `generatedAt`，
  所以合并后要把 `generatedAt` 调到比 GCS 快照新）。合并结果 5493 条 / FR 799 条 / 覆盖
  FR 花费 79.1%；之后每次云端刷新（含每 6 小时的自动刷新）再按花费补 300 条并回写 GCS。
  截至 2026-11-12 12:45 已在本地一次性补完全部长尾：合并缓存 9527 条全部 `status=ok`，
  对线上最新素材表（9527 条：NP 3932 / LXP 778 / FR 4817）覆盖率 100%，三品牌花费覆盖均 100%，
  随镜像部署（revision 00048）并回写 GCS。仅 3 条模型反复无法解析的素材用素材名规则兜底
  （`mode=dry`，花费合计 < 8），其余均为视觉模型结果。

## SKT 马来（SKT-MY，SKINTIFIC）

- DMS 域名 `web.cerahdms.com`，`fm-brandid=1` / `fm-country=my` / `tenant-id=125`、`platform=ig`，
  token 存于 Secret Manager `np-lxp-harvest-dms-token-skt`。
- 与其余品牌共用同一套 DMS 接口与数据管线（`allPage` 素材库、`ads/page/all` 广告表、
  `advertisedPage` 月度桶、逐素材趋势 / 明细、标签字典、大盘聚合），素材编号同为 `SC*` / `JJ*`。
- SKT 素材库基数很大（5.5 万条素材 / 23 万条广告 / 5.8 万条有花费素材），全量进管线会撑爆
  Cloud Run 的 `/tmp`。因此 **SKT 数据本身也只收录创建时间 `>= 2026-09-01` 的素材**
  （`DASH_MATERIAL_CREATED_FROM`；其余品牌仍是全量历史）。素材库、广告表、素材分析页、
  趋势/明细都按同一口径收敛。
- **素材库白名单增量刷新（2026-11-25 修复）**：早期 `fetch_dms.py` 靠 `_meta.json` 缓存
  SKT 素材库，之后永久不再重抓；`refresh_ads.py` / `refresh_adv.py` 又用这份过期库
  做 `materialCode` 白名单，导致 11-19 之后新建的素材被全部过滤，SKT 素材停在 11-19。
  现在刷新链路第一步跑 `scripts/refresh_materials.py`：按 `id desc` 只拉素材库近期尾部
  （遇到整页早于下限即停），与现有库按编码合并；同时两处白名单改为
  「素材库编码 ∪ 行自身创建时间 ≥ 下限」双保险，即使增量刷新滞后也不会再卡死。
  修复后 SKT 素材追到 11-24，11 月素材 177 → 222。
- **FR-MY 素材库停更 / 策划PIC 空值（2026-12-03 修复）**：FR 素材库缓存停在 11-11，
  11-12 之后新建素材的 `planPicName` 取不到，看板兜底成「未标注」（如 SC2611170234
  实为陈耀菲 Faye）。刷新范围扩到 FR-MY（`REFRESH_COMBOS`，注意收敛仍只对 SKT 生效）；
  `build_data.py` 合并旧快照后按素材库 `planPicName` 统一回填空值，保证保留下来的旧行
  也能补上。另：bersamadms 接口 12 月起要求 `fm-domain-id: 202` / `fm-uid` / 
  `require-access-cache` 等 header（旧版 `fm-domain-id: 0` 会统一返回 500 Network Error），
  已同步到 `dms_api.py`，同时更新 FR token。修复后 FR-MY 空 PIC 81 → 0。
- 关键词提取同样默认只跑 `>= 2026-09-01` 创建的素材（`DASH_THEME_CREATED_FROM`），避免免费额度
  被历史长尾吃光；已有关键词缓存照常展示，不受该下限影响。新建素材的关键词由每次刷新
  末尾的 `refresh_themes.py` 增量补齐。
