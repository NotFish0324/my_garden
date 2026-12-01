# 🌿 我的花园 · my_garden

**你是不是也想过：拥有一座真正属于自己的花园，能亲手打理它，还能随时翻到专业、靠谱的植物资料？**

这个项目就来自一座 200㎡ 的花园。备忘录、群聊和纸片终于装不下那么多植物了，于是干脆把它做成了一个 App。它完全跑在浏览器里：不注册、不下载安装包、不订阅、没有广告，打卡记录只留在你自己的手机上。

**打开 [notfish0324.github.io/my_garden](https://notfish0324.github.io/my_garden/) → 点「添加到桌面」→ 你就拥有了一个花园 App。** 断网也能打卡，221 种植物资料随手可查。

如果它也帮到了你，欢迎点个 ⭐，或者转给身边的植物达人——这是我继续做下去的动力。

[English](README.md)

---

## 为什么做它

一座 200㎡ 的花园真正需要的，其实就四件事——而且最好断网也能用：

- **今天该做什么** —— 浇水 / 施肥 / 治病，逾期、今天、即将到期一目了然（待办中心）
- **这株植物是什么** —— 结构化的百科条目：光照、浇水、土壤、毒性、常见病害（我的花园）
- **它住在哪、那一区怎么养** —— 水培组、室内盆栽、北阳台、室外院子各有一套节奏，规则随时可改（区域看板）
- **问题出在哪** —— 病虫害突发事件，以及「为什么只长叶不开花」这类课题的长期观察记录（应急 & 科研）

技术上它同样轻：没有构建步骤、没有框架、没有服务端。整个 App 只有 `index.html`、`sw.js`、`manifest.json` 和 `data/`、`images/` 这些静态文件——它是用 **Trae 的 vibe coding** 聊出来的：我描述花园里的真实需求，AI 写代码，我在手机上试用后再调整。所以仓库里看不到任何 Python 脚本或构建配置，App 本身也不需要它们。

## 特性一览

| | |
|---|---|
| **零构建** | 一个 `index.html`（HTML + CSS + JS）+ 一份 JSON 字典，改完刷新即可 |
| **离线优先 PWA** | Service Worker 预缓存应用外壳，可安装到桌面，飞机上也能打卡 |
| **221 种植物** | `data/plants.json` 使用统一、严格的 Schema 组织百科数据 |
| **排程引擎** | 按株 × 按任务计算下次到期；施肥自动交替；逾期 / 今天 / 即将到期分级；支持补卡与撤销 |
| **区域看板** | 每个物理区域拥有独立养护规则，区域暂时没植物也不丢日程 |
| **页内查找** | 类似手机浏览器 `Ctrl+F`：高亮当前页签、统计其他页签命中数，但不擅自跳页 |
| **Vibe coding** | 由 Trae 对话式开发完成；仓库只保留运行所需的静态文件，没有 Python、没有构建配置 |

## 四个模块

| 页签 | 作用 |
|---|---|
| ⚡ **待办中心** | 汇总所有到期事项：植物养护、全园缓释肥、进行中的病虫害应急、自定义一次性 / 周期待办。一键打卡、补卡、看历史、撤销。 |
| 📖 **我的花园** | 已种植 / 愿望清单 / 已 die 三态列表 + 分类树。卡片点开是详情页：百科属性、实时养护状态、所属区域、个人备注。 |
| 🏡 **区域看板** | 每个区域一张卡片，列出该区养护规则与区内植物。间隔、说明、交替施肥都可改；空区域也有自己的日程。 |
| 🔬 **应急 & 科研** | 病虫害事件（含处置间隔与用药措施）与科研课题（含观察日志）。解决后归档，可重新激活。 |

## 快速开始

### 1. 直接使用（推荐）

在手机或电脑浏览器打开：

**👉 https://notfish0324.github.io/my_garden/**

然后把它变成桌面上的 App：

- **Android / Chrome**：菜单 →「添加到主屏幕」
- **iOS / Safari**：分享 →「添加到主屏幕」

首次联网打开后，应用外壳会被缓存，之后断网也能使用。植物图片是「滚到哪缓存到哪」，建议联网时把花园先翻一遍。

### 2. 本地运行（开发 / 自建）

必须通过 HTTP（或 `localhost`）访问——用 `file://` 直接打开 `index.html` 会被浏览器拦截 `fetch()` 植物字典。

```bash
git clone https://github.com/NotFish0324/my_garden.git
cd my_garden

# 任意静态服务器均可
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 目录结构

```text
my_garden/                        # 仓库里只有运行 App 所需的静态文件
├── index.html                    # 全部界面、样式与逻辑
├── sw.js                         # Service Worker（外壳 / 图片 / 字典缓存）
├── manifest.json                 # PWA 清单
├── data/
│   └── plants.json               # 静态植物百科，221 条（运行时只读）
└── images/
    ├── *_main.jpg                # 主图（详情页使用原图）
    ├── icon-*.png                # PWA 图标
    └── thumbs/                   # 420px 缩略图，卡片列表使用
```

准备数据用到的 Python 脚本、`docs_merged/`、`docs_incremental/` 都留在本地，没有上传到仓库（见下方「本地工具链」）。

## 数据模型

### 静态字典 —— `data/plants.json`

固定 Schema 的数组，每条包含英文 `plant_id`、分类学信息、环境需求、养护建议与「症状 → 成因 → 处方」三联：

```json
{
  "plant_id": "dahlia_01",
  "basic_info": {
    "name": "大丽花",
    "aliases": ["大理花", "天竺牡丹"],
    "scientific_name": "Dahlia pinnata Cav.",
    "family": "菊科",
    "genus": "大丽花属",
    "plant_type": "多年生草本，具肉质纺锤状块根…",
    "garden_fit_tag": "地栽极旺",
    "difficulty_level": "中等（块根越冬与排水是关键）",
    "toxicity": "块根含菊糖微毒…"
  },
  "media": { "cover_image": { "url": "./images/dahlia_main.jpg" }, "gallery": [] },
  "environment_requirements": {
    "light": { "description": "…", "ideal_location": "…" },
    "watering": { "strategy": "…", "actionable_steps": "…", "humidity_warning": "…" },
    "temperature": { "optimal_range": "15–25℃", "min_limit": "…" }
  },
  "care_and_maintenance": { "fertilization": "…", "repotting_and_soil": "…", "pruning": "…" },
  "troubleshooting": [
    { "symptom": "叶片白粉", "cause": "白粉病，高温高湿", "solution": "…" }
  ]
}
```

页面**从不写回**这个文件。若字典加载失败（弱网），会退回 `localStorage` 中最近一次成功缓存的副本。

### 个人数据 —— `localStorage`

| 键 | 内容 |
|---|---|
| `garden.members.v1` | 名下植物：`planted` / `wishlist` / `dead` |
| `garden.zones.v1` | 区域及其可编辑的养护规则 |
| `garden.care.v1` | 每株每任务的打卡状态 `{ last, next, altIdx }` |
| `garden.zcare.v1` | 同上，区域暂无植物时使用 |
| `garden.gcare.v1` | 全园大事件（缓释肥等） |
| `garden.emergency.v1` | 病虫害应急事件 |
| `garden.research.v1` | 科研课题与观察日志 |
| `garden.custom.v1` | 自定义一次性 / 周期待办 |
| `garden.history.v1` | 打卡历史（含撤销快照） |
| `garden.rulesRev.v1` | 规则版本号，用于旧数据迁移 |
| `garden.kbcache.v1` | 最近一次成功加载的植物字典 |

## 排程是怎么算的

- 每个区域定义若干任务（`water`、`fert` 等）及其**间隔天数**。
- 已种植的每株植物继承所属区域的任务；区域暂时没有植物时保留区域级日程，避免「不知不觉消失」。
- `下次到期 = 上次 + 间隔`。任务分为**逾期 / 今天 / 即将到期 / 以后**，待办中心默认全部显示，可切「仅到期」。
- 任务可配置 `alt` 交替列表（如 `补铁 ⇄ 花多多`）：卡片直接告诉你「本次做哪个」，每次打卡自动轮换。
- **补卡**支持指定过去的日期，下次日期从那天往后推。
- 每次打卡写入快照，历史面板可一键**撤销**。
- 修改间隔时，会按「上次打卡 + 新间隔」重算下次日期，而不是直接重置成今天。

## PWA 与缓存策略

见 [sw.js](sw.js)：

| 资源 | 策略 |
|---|---|
| 应用外壳（`index.html`、manifest、图标、字典） | 安装时预缓存 |
| 页面导航 | 网络优先，断网回退缓存外壳 |
| `data/plants.json` | Stale-While-Revalidate：秒开 + 后台静默更新 |
| `images/` | 缓存优先，按需缓存并裁剪到固定上限 |
| 第三方天气接口 | 网络优先 + 超时兜底（预留） |

两条刻意的约束，避免手机上反复下载几十 MB 图片：

1. **图片缓存名不随版本变化**；
2. **不做全量图片预热**，只在滚动到可见时才下载。

修改 `index.html` 后请同步升 `sw.js` 里的 `VERSION`，已安装的客户端才会更新外壳。

## 本地工具链（不随仓库发布）

仓库只发布 App 本体。下面这些 Python 脚本是我在本地准备数据用的，**不在 GitHub 仓库里**，运行 App 也不需要它们：

| 脚本 | 用途 |
|---|---|
| `python add_plant.py 植物名` | 从离线知识库新增一种植物，原子写入 `plants.json`，并生成 `docs_incremental/` 下的单植物笔记。参数：`--slug`、`--online`、`--force`。 |
| `python plant_scraper.py` | 从中文维基 / Wikimedia Commons 抓取资料与高清图，用于初始建库或补全。 |
| `python _build_kb.py` | 重新生成 `plant_kb.py`（`add_plant.py` 使用的离线数据源）。 |
| `python convert_json_to_merged_md.py` | 把 `plants.json` 导出为 `docs_merged/` 下按类型合并的 Markdown。 |
| `_check.py`、`_check_kb.py`、`_verify.py`、`_dedup_json.py`、`_fetch_missing_images.py` | 维护脚本：Schema / 图片校验、去重、补齐缺失图片。 |

### 新增一种植物（本地流程）

1. `python add_plant.py 新品名`（离线库里没有时加 `--online`）。
2. 检查 `data/plants.json` 与生成的 `images/<slug>_main.jpg`。
3. 生成对应的 `images/thumbs/<slug>_main.jpg` 缩略图。
4. 上传 `plants.json` + 两张图片即可。与多数项目不同，**纯数据变更不需要重新发布前端**。

## 部署

任意静态托管都能跑：GitHub Pages、Netlify、Cloudflare Pages 或其他 Web 服务器。所有资源路径都是相对路径（`./…`），因此可以直接放在 `/my_garden/` 这样的子路径下，无需额外配置。

```text
发布目录：/（仓库根目录）
```

## 已知限制

- 查找与数据以中文为主，不支持拼音 / 模糊匹配。
- 个人数据仅存于 `localStorage`，清除站点数据等于清空花园；暂无云同步。
- 图片来自 Wikimedia Commons 与人工整理，再分发前请自行确认授权。