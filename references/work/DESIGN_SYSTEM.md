# E:\work 统一设计系统

## 通知图标补充（2026-10-29 最新人类规则）

- 通知入口采用与 Codex/Figma 同类的线性铃铛，不以消息气泡替代。先复用合适本地组件；缺失时仅从 https://www.iconfont.cn/ 获取，保留来源、图标ID，按本地 Icon Library 规范归档为组件并以实例使用，不无依据宣称商用授权。
- 未读通知红圆点不加白色描边；保留并核验当前界面要求的通知入口尺寸、位置及头像间距。

> 更新日期：2026-08-10
> 来源任务：（原任务链接未公开）
> Figma 文件：AI 专家分身系统 / `〔Figma 文件标识未公开〕`
> 实时事实页：`1731:918` / 「专家小程序」
> 适用范围：`E:\work` 下 AI 专家分身、OPA 专家端、患者 C 端小程序、Figma/HTML 原型与设计系统任务。

## 使用规则

1. 修改 `E:\work` 下任何 UI、HTML、Figma、原型、设计系统或产品界面前，先读取：
   - `E:\work\AGENTS.md`
   - 本文件
   - 当前子项目自己的 `AGENTS.md`
   - 如存在，读取 `.migration/MIGRATION_STATE.md`
2. 不要凭会话记忆复现风格；每次先检查当前 Figma frame、HTML、CSS、截图、组件、变量和同类页面。
3. Figma -> HTML 是显式操作：只有用户明确要求“同步/落回/更新 HTML”时才执行。
4. Figma 同文件夹/同项目新建内容必须沿用既有栅格、页面宽度、列间距、组件变量、字体层级、卡片/表格/抽屉/弹窗结构和同类页面节奏。
5. 优先事实源顺序：当前 Figma 文件实时状态 > 已批准页面/交互 > `maiberry-arco-teal-design` skill 文档 > Arco Design / Luxe Icon Pack。

---

# Maiberry AI 专家分身设计系统

## 目录

1. 设计定位与事实源
2. 色彩系统
3. 文本规范
4. 间距、尺寸、圆角与阴影
5. 组件、命名与状态
6. PC / OPA 页面模式
7. 小程序页面模式
8. 交互、响应式与无障碍
9. Figma 与开发交付
10. 发布前检查

## 1. 设计定位与事实源

产品定位：AI 专家分身、专家团队协作、患者服务与运营管理平台。

视觉关键词：专业、临床科技、冷静、可信、效率、信息密集但可读。

采用 Arco Design 作为中文 B 端组件与交互基线；当前 Figma 文件内的 `OPA /`、`Mini /` 组件、变量和样式优先于外部库。

事实源优先级：

1. 当前 Figma 变量、文字样式、效果样式和本地组件。
2. 已批准页面与交互状态。
3. 本 skill 的 `tokens.json` 与本文档。
4. 已订阅 Arco Design / Luxe Icon Pack。

禁止：

- 用旧色阶覆盖当前 Figma token。
- 为已有能力重复创建组件。
- 使用营销页式大 Hero、装饰渐变、泛紫蓝“AI 风”、过量玻璃拟态。
- 用嵌套卡片堆叠制造层级。

## 2. 色彩系统

品牌识别色为 `#23CAC2`，在当前 Figma 色阶中对应 `Palette/Brand/400`。

### 2.1 Brand

| Token | Hex | 主要用途 |
|---|---:|---|
| `Palette/Brand/900` | `#074C4D` | 深色品牌面、白字可用背景 |
| `Palette/Brand/800` | `#087F7B` | 品牌前景、链接、强调文字 |
| `Palette/Brand/600` | `#0FA9A4` | 语义品牌背景与边框 |
| `Palette/Brand/400` | `#23CAC2` | 品牌识别与高亮 |
| `Palette/Brand/200` | `#61D8D1` | 柔和边框、图表辅助 |
| `Palette/Brand/100` | `#C8F7F4` | 轻强调面 |
| `Palette/Brand/50` | `#E9FBFA` | 选中、悬停、品牌浅底 |

### 2.2 Neutral

| Token | Hex | 主要用途 |
|---|---:|---|
| `Palette/Neutral/900` | `#07162F` | 标题、关键数字、On Brand |
| `Palette/Neutral/800` | `#1D2129` | 高强调正文 |
| `Palette/Neutral/600` | `#4E5969` | 正文、次级文字 |
| `Palette/Neutral/400` | `#86909C` | 弱化与禁用前景 |
| `Palette/Neutral/200` | `#C9CDD4` | 强边框 |
| `Palette/Neutral/100` | `#E5E8EF` | 默认边框 |
| `Palette/Neutral/50` | `#F7F8FA` | 画布、表头、弱背景 |
| `Base/White` | `#FFFFFF` | Surface、卡片、弹层 |

### 2.3 状态色

| Role | Core | Soft | Border | Strong foreground |
|---|---:|---:|---:|---:|
| Info | `#3370FF` | `#EDF3FF` | `#9DB8FF` | `#2F63D8` |
| Success | `#00B578` | `#EAFAF4` | `#A7E3CD` | `#067A55` |
| Warning | `#D88B0A` | `#FBF4E3` | `#E9C77B` | `#7D5700` |
| Danger | `#F76560` | `#FFF0EF` | `#FFBBB8` | `#B93430` |

### 2.4 黄/蓝/红/绿低明度档

语义色卡仅使用 `Blue`、`Green`、`Yellow`、`Red` 四组；每组的 `/900` 与 `/800` 为低明度档，分别用于深色状态面、强前景或高对比图标，不新增其它色系。

| Palette | /900 | /800 | 标准语义 Core |
|---|---:|---:|---:|
| Blue | `#2454B8` | `#2F63D8` | `#3370FF` (`/600`) |
| Green | `#064E3B` | `#067A55` | `#00B578` (`/600`) |
| Yellow | `#4C3814` | `#7D5700` | `#D88B0A` (`/600`) |
| Red | `#7A2724` | `#B93430` | `#F76560` (`/600`) |
### 2.4 语义角色

| Figma variable | Alias / value |
|---|---|
| `Color/Background/Canvas` | `Palette/Neutral/50` |
| `Color/Background/Surface` | `Base/White` |
| `Color/Background/Brand` | `Palette/Brand/600` |
| `Color/Background/Brand Soft` | `Palette/Brand/50` |
| `Color/Border/Default` | `Palette/Neutral/100` |
| `Color/Border/Brand` | `Palette/Brand/600` |
| `Color/Border/Focus` | `Palette/Brand/600` |
| `Color/Foreground/Primary` | `Palette/Neutral/900` |
| `Color/Foreground/Body` | `Palette/Neutral/600` |
| `Color/Foreground/Muted` | `Palette/Neutral/600` |
| `Color/Foreground/Disabled` | `Palette/Neutral/400` |
| `Color/Foreground/Brand` | `Palette/Brand/800` |
| `Color/Foreground/On Brand` | `Palette/Neutral/900` |

明亮青绿色面上使用深色文字。普通白色正文不得直接放在 `#23CAC2` 或 `#0FA9A4` 上；确需白字时使用 `Palette/Brand/900` 等足够深的背景并复核对比度。

## 3. 文本规范

Figma 设计稿字体统一使用当前已验证可加载的 `Noto Sans SC`；若后续 Figma 字体清单提供 `Microsoft YaHei`（微软雅黑）或 `Source Han Sans`（思源黑体），可在完成字体可加载验证后切换。代码回退栈：

`"Noto Sans SC", "Microsoft YaHei", "Microsoft YaHei UI", Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", sans-serif`

### 3.1 强制最小字号

- **PC / OPA / Web 正文最小 16px。** 包括表格正文、真实业务值、输入内容、导航项和主要操作正文；不得通过改叫辅助字将关键内容降到12px。
- **小程序内容文字不得小于 14px。**
- **Web 标签类和辅助字类文本统一12px。** Tag/状态标签、辅助说明、计数、标注、辅助时间与图表刻度按语义使用12px；控件辅助字/占位若为辅助语义同样12px，实际输入值与关键业务时间仍按正文16px以上。旧11/14px例外不再用于Web交付。
- 小于内容下限的文字不得承载关键决策、必填信息或唯一的操作说明。
- 2026-10-26 人类新要求覆盖旧 Web 源组件字级例外；在慢病共管文件 `〔Figma 文件标识未公开〕` 中适用于所有设计系统及消费者。只读源/历史包保留原值作为差异证据，本地当前交付需逐主件/变体/实例整改并验实际字号，不能因写入规则即宣称全部符合。姓名、标题和指标可高于16px，不改变其既有层级。

### 3.2 PC / OPA 样式

| Figma style | Size / Line | Weight | 用途 |
|---|---:|---:|---|
| `OPA / Display / 25` | 25 / 34 | Bold | 展示型结果 |
| `OPA / Page Title / 22` | 22 / 30 | Bold | 页面主标题 |
| `OPA / Section Title / 18` | 18 / 26 | Medium | 一级内容分区 |
| `OPA / Panel Title / 16` | 16 / 24 | Medium | 面板、卡片、弹窗内容标题 |
| `OPA / Body / 16` | 16 / 24 | Regular | 主内容下限 |
| `OPA / Body Strong / 16` | 16 / 24 | Medium | 强调内容下限 |
| `OPA / Auxiliary / 12` | 12 / 18 | Regular | Web辅助说明、次级元数据；交付角色要求，旧14样式需逐消费者迁移 |
| `OPA / Caption / 12` | 12 / 18 | Regular | 标注、标签补充 |
| `OPA / Micro / 12` | 12 / 18 | Regular | Web刻度、系统微文案；旧11样式不再作为Web交付豁免 |
| `OPA / Metric / 28` | 28 / 36 | Bold | 指标数字 |

### 3.3 小程序样式

| Figma style | Size / Line | Weight | 用途 |
|---|---:|---:|---|
| `Mini / Page Title / 20` | 20 / 28 | Bold | 页面主标题 |
| `Mini / Section Title / 17` | 17 / 24 | Medium | 一级内容分区 |
| `Mini / Body / 14` | 14 / 22 | Regular | 主内容下限 |
| `Mini / Body Strong / 14` | 14 / 22 | Medium | 强调内容下限 |
| `Mini / Auxiliary / 12` | 12 / 18 | Regular | 辅助说明、次级元数据 |
| `Mini / Navigation Label / 12` | 12 / 18 | Medium | 导航辅助标签 |
| `Mini / Caption / 11` | 11 / 16 | Regular | 标注、时间戳、刻度 |
| `Mini / Metric / 26` | 26 / 34 | Bold | 关键金额与指标 |

## 4. 间距、尺寸、圆角与阴影

### 4.1 间距

使用 `OPA / Layout`：`4, 8, 12, 14, 16, 20, 24, 32, 40, 48`。

- PC 页面内边距优先 16、20、24、32。
- 面板间距优先 16 或 24。
- 同类表单字段保持固定节奏，避免临时 6/10/18 等值。

### 4.2 PC 尺寸

| Token | Value |
|---|---:|
| `size/sidebar` | 248 |
| `size/topbar` | 64 |
| `size/brand` | 72 |
| `size/control` | 36 |
| `size/parse-strip` | 40 |
| `size/table-header` | 42 |
| `size/tab-underline` | 46 |
| `size/pagination` | 52 |
| `size/panel-header` | 56 |
| `size/table-row-default` | 54 |
| `size/table-row-training` | 64 |
| `size/table-row-feedback` | 66 |

小程序主画板基准宽度为 393px。优先保证 14px 内容可读性和触控空间，不等比缩放 PC。

### 4.3 圆角

- `radius/control = 6`
- `radius/panel = 8`
- 其余可用 `4, 5, 9, 10, 999(full)`，按现有组件语义复用。

### 4.4 阴影

| Style | Value |
|---|---|
| `OPA / Shadow / Panel` | `0 4px 16px rgba(24,48,64,0.035)` |
| `OPA / Shadow / Floating` | `0 8px 24px rgba(24,48,64,0.07)` |
| `OPA / Shadow / Modal` | `0 20px 60px rgba(0,0,0,0.22)` |

采用边框优先；仅在浮层、弹窗或明确的空间层级中使用阴影。

## 5. 组件、命名与状态

复用顺序：

1. 当前文件本地 `OPA /` 或 `Mini /` 组件。
2. 已订阅 Arco Design / Luxe Icon Pack。
3. 新建本地组件。

主要本地组件族：

- 结构：`OPA / Sidebar`, `OPA / Topbar`, `OPA / Navigation Item`, `OPA / Panel`。
- 操作：`OPA / Button`, `OPA / Search Button`, `OPA / Pagination`, `OPA / Underline Tab`。
- 表单字段：全端统一复用 `OPA / Input` 组件集 `168:71` 与 `OPA / Select` 组件集 `770:1142`；不再使用 `Context` 设备轴，也不再保留平行的 Mini 输入、搜索或下拉主件。其他输入族包括 `OPA / Checkbox`, `OPA / Switch`, `OPA / Search Group`。
- 数据：`OPA / Table Row`, `OPA / Table Action Cell`, `OPA / Tag`, `OPA / Score Ring Card`。
- 反馈：`OPA / Modal`, `OPA / Modal Close Button`, `OPA / Toast`, `OPA / Parse Strip`。
- AI：`OPA / Conversation Composer`, `OPA / Conversation Message`, `OPA / AI Avatar Canvas`。
- 小程序：`Mini / Account Menu Row`, `Mini / Profile Edit Button`, 随访封面轮播；表单直接使用统一 OPA Field 主件，并通过实例宽度适配 393px 样机。

命名：

- PC 组件：`OPA / Component`。
- 小程序组件：`Mini / Component`。
- 变体：`Type=Primary`, `State=Hover`, `Checked=true`, `Tone=Danger`。
- 页面：`模块｜页面`。
- 弹层：`一级弹窗_用途`, `二级弹窗_用途`。

通用控件至少覆盖 Default、Hover、Focus、Pressed、Disabled。业务组件按需补齐 Selected、Loading、Empty、Error、No Permission、Pending、Completed。

## 6. PC / OPA 页面模式

### 6.1 全局壳层

- Sidebar 248、Topbar 64、内容区使用 Canvas 背景。
- 主要内容采用 Surface 面板与 1px 默认边框。
- 页面标题、筛选、主操作保持清晰层级，不使用营销页式居中窄栏。

### 6.2 业务模块

- 工作台与全局概览。
- 分身管理、分身训练、三维知识库与素材库。
- 专病资产、专病知识与验证集。
- 应用、专病、用户反馈治理。
- 会话管理、患者档案、患者管理与随访计划。
- 内容管理、账户与营销、交易交付。
- 团队账号、账号类型与权限矩阵。

### 6.3 数据与权限

- 表格第一列识别对象，状态使用 Tag/Badge，操作使用文字按钮或图标按钮。
- 筛选放在表格上方紧凑工具栏。
- 权限矩阵按业务域分组，明确不可删除、可启用、只读与继承关系。
- 弹窗标题、说明、表单与底部操作区使用固定层级。

## 7. 小程序页面模式

- 账号主页、健康资料编辑与头像编辑。
- 实名核验、核验中、已认证和重新认证。
- 账户、充值与消费记录。
- 随访历史、随访详情、多阶段卡片、待提交与已提交状态。
- 浏览历史、点赞、设置与退出/注销确认。
- 专家随访计划弹窗。

保持 393px 画板下的真实移动端信息密度。主要内容使用 14px 或以上；底部导航、时间戳和状态补充可使用指定辅助样式。

## 8. 交互、响应式与无障碍

- Hover 120–160ms，Modal/Drawer 180–220ms，使用克制的 ease-out。
- 支持键盘 Focus、Disabled、Loading、Empty、Error 与权限状态。
- PC 宽度收缩时先调整列数，再降级为纵向；不要缩小内容字号突破 16px。
- 小程序空间不足时优先换行、折叠、滚动或分步，不把内容字号压到 14px 以下。
- 颜色不可作为唯一状态编码；同时使用文案、图标或形状。
- 明亮青绿色背景使用深色前景；白字仅放在通过对比度检查的深色品牌背景上。

## 9. Figma 与开发交付

每个页面或流程应包含：

- 目标用户与业务目标。
- 页面结构与响应式规则。
- 组件清单与复用来源。
- 变量、文字样式和效果样式名称。
- Default/Hover/Focus/Pressed/Disabled/Loading/Empty/Error/权限状态。
- 开发映射、数据边界与交互说明。

修改 Figma 时：

1. 读取页面、变量、样式和组件。
2. 绑定现有 token，不复制 raw hex。
3. 新组件使用 Auto Layout、变量绑定、变体与组件属性。
4. 用 metadata 检查结构，用 screenshot 检查视觉。

## 10. 发布前检查

- [ ] PC 主内容和主要控件文案均为 16px 或以上。
- [ ] 小程序主内容和主要控件文案均为 14px 或以上。
- [ ] 小于下限的文字仅用于辅助、标注、元数据、刻度、时间戳或系统微文案。
- [ ] 关键决策信息未仅存在于辅助文字中。
- [ ] 已优先复用本地 OPA / Mini 组件与变量。
- [ ] 明亮青绿色面上没有普通白色正文。
- [ ] 状态、权限、空、错、载、禁用均已覆盖。
- [ ] 命名可映射到前端组件与 token。
- [ ] 已完成 metadata 与 screenshot 复核。


---

# Figma 文件画像补充

# AI 专家分身系统 Figma 文件画像

## 文件

- 名称：AI 专家分身系统
- File key：`〔Figma 文件标识未公开〕`
- URL：`（设计链接需单独授权）`
- 快照日期：2026-08-06

进入新任务时先重新盘点；本文件记录的是可复用的结构与命名，不替代实时检查。

## 页面

| ID | 页面 |
|---|---|
| `484:62` | 项目目录 |
| `0:1` | opa端画布 |
| `265:432` | 小程序端 |
| `164:107` | 专家分身系统组件规范 |
| `1731:918` | 专家小程序 |

## 当前设计系统库存

- 变量集合：3
- 变量：111
- 文字样式：18（10 个 OPA + 8 个 Mini）
- 效果样式：3
- 网格样式：1
- 本地组件集：22
- 本地组件：253
- 已订阅库：Arco Design System、Luxe Icon Pack

### 变量集合

1. `AI 专家分身 / Color Palette`：44 个 primitive color。
2. `AI 专家分身 / Semantic Colors`：35 个 Light semantic color。
3. `OPA / Layout`：32 个 spacing、radius 与 size token。

### 效果与网格

- `OPA / Shadow / Panel`
- `OPA / Shadow / Floating`
- `OPA / Shadow / Modal`
- `OPA / Grid / Desktop / 12 Col`

## Skill 配置镜像

组件规范页包含可视化配置框架：

- Frame：`Skill Config / maiberry-arco-teal-design / v2`
- Node ID：`1232:1120`
- Typography：`1233:1119`
- Foundations + Layout：`1237:1119`
- Components + Workflow + QA：`1238:1119`

该框架显示：

- PC 内容文字最小 16px。
- 小程序内容文字最小 14px。
- 辅助、标注、元数据、时间戳、导航辅助字、图表刻度和系统微文案的例外边界。
- 当前色彩、布局、阴影、组件、业务模块、命名、工作流与 QA。

## PC / OPA 画布画像

主要画板与流程包括：

- 工作台与全局壳层。
- 分身管理中心。
- 分身训练中心与三维知识库。
- 专病资产中心、知识库与验证集。
- 应用、专病、用户反馈治理。
- 会话管理与患者档案。
- 患者管理与随访计划。
- 内容管理、账户与营销、交易交付。
- 团队账号、账号类型与权限详情/编辑弹窗。

典型 PC 壳层使用 Sidebar 248、Topbar 64、Surface 面板和 Canvas 背景。

## 小程序画布画像

主要画板与流程包括：

- 账号主页、健康资料和头像编辑。
- 实名核验、核验中、已认证和重新认证。
- 账户、充值与消费记录。
- 随访历史、随访详情、多阶段状态与提交状态。
- 浏览历史、点赞、设置、退出和注销。
- 专家随访计划弹窗。

主要画板宽度为 393px。

## 组件画像

优先搜索并复用：

- `OPA / Button`、`168:71` `OPA / Input`、`770:1142` `OPA / Select`、`770:1151` `OPA / Dropdown Option`、`Checkbox`、`Switch`；字段主件无设备 Context 轴，全端直接复用。
- `OPA / Navigation Item`, `Sidebar`, `Topbar`, `Panel`。
- `OPA / Table Row`, `Table Action Cell`, `Tag`, `Pagination`。
- `OPA / Modal`, `Modal Close Button`, `Toast`, `Parse Strip`。
- `OPA / Conversation Composer`, `Conversation Message`, `AI Avatar Canvas`。
- `Mini / Account Menu Row`, `Mini / Profile Edit Button`, `Mini / Role Selection Card`；小程序表单不得另建重复输入、搜索、Select 或 Option 主件，统一使用 OPA Field 组件。

## 执行注意

- 现有业务画板中仍有大量未绑定文字样式的历史节点，也有低于新内容下限的文字。
- 新建或明确改造的内容应执行 16px/14px 下限。
- 不要在未确认范围时批量重排全部历史文字；先按内容、控件、辅助、标注等角色审计，再逐流程修复。
- 保持变量与组件 API 稳定；新增规则优先写入文字样式描述、组件说明和可视化规范框架。


---


# 2026-08-10 专家小程序最终规范（实时 Figma 事实源）

## 1. 文件、页面与画板

- Figma file key：`〔Figma 文件标识未公开〕`。
- 独立 Page：`1731:918`「专家小程序」，位于 `265:432`「小程序端」之后。
- 核心专家工作台仍由 5 个 393×852 画板组成，按 460px 间距横排：
  1. `1675:5627` 患者消息列表；
  2. `1671:5200` 患者聊天详情；
  3. `1672:5393` 我的患者；
  4. `1673:5509` 我的；
  5. `1678:5842` 二维码状态。
- 登录流程另有 2 个独立 393×715.2 frame，均在 `1731:918`：
  - `1805:20277`「初始登录页」，坐标 `(-1288,345)`；
  - `1815:1451`「登录_选择角色」，坐标 `(-1117,299)`，与登录页保持 460px 节距。
- `1670:5148` 切换账号留在原 Page，通过 Prototype URL 跳转到 `1675:5627`；源 Page 不保留上述 5 个画板副本。
- 仅聊天详情保留业务 Header `1671:5203`。患者消息、我的患者、我的、二维码状态只保留系统状态栏/灵动岛与底部导航。
- 本次未同步或修改 HTML；实时 Figma 为唯一界面事实源。

## 2. 完整顶部 Tab 组件

- 用户标注的原始 `c端小程序顶部Tab` FRAME `1741:18365` 已删除并替换为组件实例 `1771:18839`。
- 唯一整条组件集：`1771:2457` `Mini / Top Segmented Tabs`：
  - `1771:2420` `Items=2`；
  - `1771:2419` `Items=3`；
  - `1771:2436` `Items=4`。
- 组件尺寸：355.4×44；背景 `#E5E8EF`；1px 内描边；圆角 18；内边距 4；间距 4。
- 激活项：白底、圆角 14、14px 粗体 `#07162F`、`0 5px 14px rgba(7,22,47,.08)`；非激活项透明底、14px 粗体 `#86909C`。
- 内部继续复用 `1734:2406` `Mini / Filter Tab Item`，不新增重复 Item 组件。每项保留 `Label / State / Show Count / Count`；Count 为灰色 18px 圆形/短胶囊，可按项显示或隐藏。
- 业务实例：
  - `1775:1379` 患者消息，Items=4，`全部 / 低重叠度 / 高重叠度 / 随访审核`；
  - `1775:1418` 我的患者，Items=2，`全部患者 / 专病患者`。
- 两个实例上方均保留 355.4px FILL 搜索框 `1735:18754` / `1735:18773`。

## 3. 患者消息行与聊天详情

- `1771:18863` `Mini / Patient List Row` 是唯一消息行组件集：
  - `1665:2379` `State=Default`，白底；
  - `1771:18855` `State=Selected`，整行浅青 `#E8FFFD`。
- 主件与 6 个实例统一为 355.4×72，解决旧主件 304px 被拉伸后出现的局部填充/色块不一致问题。
- 6 个实例：`1677:5794 / 5805 / 5815 / 5825 / 5835 / 5845`；首行 Selected，其余 Default；Unread Dot 全部关闭。
- 患者消息在左侧，保留 30px 真实头像 `1753:1388–1391`；己方普通气泡 `1671:5218 / 5225 / 5241 / 5257` 在右侧且没有头像。
- 两类己方结构化消息主件 `1603:2302`、`1504:4472` 也已关闭头像并右对齐；不再用医生头像标识己方消息。

## 4. 我的患者、既有标签与图片差异

- 患者卡继续复用 `1665:2388` `Mini / Patient Card`，保留 `Name / Meta / Service / Follow-up` 属性契约。
- 专病标签继续复用 `1520:2849` `Mini / Source Tag`，没有新建 `Specialty Tag`。现有 Pill 增加 6 个 Tone：Teal、Blue、Green、Violet、Amber、Rose。
- 6 张卡的头像、标签文本与色调均不同：
  - 王女士：冠心病管理 / Blue；
  - 黄女士：心脏康复 / Teal；
  - 李先生：高血压管理 / Green；
  - 赵女士：术后随访 / Violet；
  - 周先生：心律监测 / Amber；
  - 刘先生：血脂管理 / Rose。
- 标签位于姓名右侧，单行 HUG，不再使用固定宽度的同色同文案标签。

## 5. “我的”顶部、资料编辑与二维码

- 既有 `1667:2395` `Mini / Expert Profile Card` 直接重构，没有新建第二个资料卡组件。
- 结构与视觉基线为患者“我的” `292:145 / 292:146`：安全区下浅青资料面、66px 圆形头像、姓名与次级信息、下方三项指标。
- 专家语义：张主任的 AI 分身、心血管内科专家、北京协和医院、患者 128、待随访 6、今日消息 12。
- 姓名右侧原二维码按钮实例 `1751:2439` 已改为编辑按钮，继续复用 `930:1144` `Mini / Profile Edit Button`，图标直接实例交换为 `172:59` `OPA / Icon / square-pen`，不新增 icon wrapper。
- “我的”资料卡实例 `1673:5899` 的内部编辑按钮 `I1673:5899;1751:2439` Navigate → `1846:19566`；二维码状态背景实例 `1678:5854` 同步同一资料卡主件与编辑视觉。
- 二维码入口保留在菜单 `1673:5911`，文案为“我的二维码”，Navigate → `1678:5842`；关闭 `I1678:5964;1669:2389` 返回 `1673:5509`。顶部编辑与菜单二维码职责不混用。
- `1669:2386` `Mini / QR Dialog` 保留。假二维码 `1669:2394` 已删除，替换为真实可扫描 SVG `1774:2446`；目标为专家小程序患者消息原型入口，深海军蓝 `#07162F`、白底、四模块安静区、ECC M。
- 二维码源文件：`E:\work\AI专家分身New\figma设计画布\.assets\qr\expert-mini-entry-qr.svg` / `.png`；源文件在 160、171、180px 均通过独立解码。
## 6. Unsplash 图片素材

全部人物图片为 640×640 JPEG、单张小于 300KB；7 个哈希互不相同。Figma 中患者消息、患者卡、聊天患者头像和专家资料头像均使用这些素材。

| 角色 | Unsplash 原始页面 | 本地文件 | 大小 |
|---|---|---|---:|
| 王女士 | https://unsplash.com/photos/an-old-woman-wearing-a-straw-hat-and-smiling-_Qi5XLmQ754 | `.assets/unsplash/patient_wang_f_senior.jpg` | 88,622 B |
| 黄女士 | https://unsplash.com/photos/woman-in-black-shirt-smiling-OuxJHYeUYpk | `.assets/unsplash/patient_huang_f_middle.jpg` | 40,143 B |
| 李先生 | https://unsplash.com/photos/close-up-of-an-older-asian-mans-face-zyBwlE8ATHQ | `.assets/unsplash/patient_li_m_older.jpg` | 57,941 B |
| 赵女士 | https://unsplash.com/photos/a-woman-with-short-hair-wearing-a-white-shirt-rtdd0Sb013k | `.assets/unsplash/patient_zhao_f_short.jpg` | 44,001 B |
| 周先生 | https://unsplash.com/photos/a-smiling-man-in-a-white-polo-shirt-XGs1bSZ9P6s | `.assets/unsplash/patient_zhou_m_middle.jpg` | 72,329 B |
| 刘先生 | https://unsplash.com/photos/an-older-man-wearing-glasses-and-a-blue-shirt--qqUhL0NSQw | `.assets/unsplash/patient_liu_m_senior_glasses.jpg` | 85,491 B |
| 张主任 | https://unsplash.com/photos/a-smiling-doctor-with-glasses-and-stethoscope-stands-arms-crossed-XqMo4OlBnh0 | `.assets/unsplash/doctor_zhang_m.jpg` | 61,954 B |

## 7. 登录角色分流与图标实例候选

- `930:1134` `Mini / Account Menu Row` 保持原组件和属性契约；`Leading icon#930:1` 仍为 `INSTANCE_SWAP`，但 `preferredValues` 已收敛为项目真实使用的 9 个 22px 图标组件。实例属性下拉直接展示图标缩略图，不再要求先进入 `Icon` 文件夹；没有新增 icon wrapper、别名组件或重复图标。
- 新组件集 `1812:2508` `Mini / Role Selection Card`：
  - `1812:2459` `Role=Patient`；
  - `1812:2483` `Role=Doctor`；
  - 公共属性：`Role` 与 `Show illustration`；
  - 单卡 340×220、圆角 18；患者使用 Brand Soft，医生使用 Info Soft；患者/医生角色插画改为组件内部轻量二维图像填充：半身侧像、卡通比例与平面线稿，配少量医疗/几何背景元素，头部可越出圆形背景框且不强调地域特征；通过 Show illustration 控制显示，实例随主组件同步。
- 组件规范展示 frame：`1812:2456`。页面不得复制裸卡片，必须使用上述组件实例。
- `1815:1451`「登录_选择角色」复用 `1805:20277` 的设备壳、登录渐变、48px 状态栏和 118×34 灵动岛；两张卡纵向排列，实例为 `1815:1793` / `1815:1817`，间距 16px。
- 医生卡点击后进入 `1822:1468`「医生登录」：账号输入 `1822:1480`、密码输入 `1822:1482`、登录按钮 `1822:1484`；返回按钮 `1822:1474` 回到 `1815:1451`。`1822:1468` 使用同一设备壳与状态栏，顶部为二维医生插画。
- 原型关系：
  - `1805:20700` 一键登录或注册 → `1815:1451`；
  - 返回按钮 `1815:1785` → `1805:20277`；
  - 患者卡 `1815:1793` → 患者账号主页 `292:118`（跨 Page Prototype URL，同标签打开）；
  - 医生卡 `1815:1817` → 专家患者消息 `1675:5627`。
- 本次仍未同步或修改 HTML；实时 Figma 是界面事实源。

## 8. AI 气泡交互与专家基础信息编辑

### 8.1 AI 气泡长按菜单与编辑状态

- 唯一交互组件集：`1846:2628` `Mini / AI Message Interaction`，位于组件规范 Page `164:107`；不得复制裸菜单或重复编辑气泡。
- Variant：
  - `1846:2599` `State=Action Menu`：黑色 196×44 操作气泡，包含“本人认证”与“编辑文本”；
  - `1846:2617` `State=Editing`：浅青编辑气泡、两行编辑文本、右下角绿色确认与红色取消按钮。
- 组件文本接口：`Body#1848:0`、`Time#1848:3`、`Editable Text#1848:6`、`Editing Hint#1848:9`；业务实例可修改正文、时间与编辑提示，不拆组件。
- 操作图标直接复用现有实例：本人认证 `172:102` `shield-check`、编辑文本 `172:59` `square-pen`、确认 `732:904` `check / 14`、取消 `1602:17888` `Mini / Icon / Close / 12px`。
- 独立状态画板：
  - `1846:18847` `10A3_患者信息_AI气泡长按菜单`，组件实例 `1846:19032`；
  - `1846:19050` `10A4_患者信息_AI气泡编辑中`，组件实例 `1846:19235`。
- 触发源 `1671:5221` 与状态实例正文/时间已对齐；编辑状态展示恰好两行已编辑文本。Figma 以 `ON_CLICK` 作为长按演示入口，产品实现语义为长按 AI 气泡后显示菜单。
- 原型链：`1671:5221` → `1846:18847`；“编辑文本” → `1846:19050`；“本人认证”与确认 → `1671:5200`；取消 → `1846:18847`。同 Page 链路均为 `NODE / NAVIGATE`，不是外链。

### 8.2 统一 Field API（Input / Select / Search / Option / Required Icon）

- `168:71` `OPA / Input` 是全端唯一填写、搜索与轻量选择组件集，不再暴露设备 `Context`。接口为 `Type=Input/Search/选择`、`Lines=Single/Multiple`、`State=Default/Disabled`；`Multiple` 仅属于填写框能力，不构成第四种字段样式。
- Input 单行主件为 `168:57 / 168:59`，Search 主件为 `168:61 / 168:66`，Input 多行主件为 `1866:2511 / 1866:2517`。Search 固定隐藏 Label 与 Required，实例面板开关不产生可见标题或占位间距。
- `770:1142` `OPA / Select` 是全端唯一下拉选择框。状态主件为 Default `770:1127`、Focus `770:1132`、Disabled `770:1137`、Open `1880:2527`；右侧始终复用 `172:161` chevron，Open 旋转 180°，其他状态向下。
- `770:1151` `OPA / Dropdown Option` 是全端唯一菜单项，状态主件为 Default `770:1143`、Hover `770:1145`、Selected `770:1147`、Disabled `770:1149`。所有 Page 的 Option 实例统一为 36px 高、内部文字 14px。
- Input 与 Select 均暴露 `Label`、`Show Label`、`Show Required`。灰色 Label 使用 12px；控件内辅助值/占位文本统一 14px；二者均以控件左边缘内缩 12px 对齐。隐藏 Label 或 Required 时不得留下空白间距。
- `Type=Input`（包括 `Lines=Multiple` 与 `错误状态=on`）在控件右下角提供字数辅助文本：`Noto Sans SC Regular / 12px / #86909C`，默认 `0/300`。该能力通过被暴露的 `3589:1619` `OPA / Input Character Counter` 嵌套实例提供，实例可编辑 `辅助文本` 并开关 `显示辅助文本`；`Type=Search` 与 `Type=选择` 不显示，且实例属性面板不得暴露这两个辅助文本相关项。组件样式升级须同步至既有页面实例，但不得覆写实例既有的标签、输入/占位文本、辅助文本、状态或图标替换。
- 必填标识必须使用 `1863:2477` `OPA / Icon / asterisk` 实例，不得输入文字 `*`。
- 旧 `Mini / Search Field`、Mini Input、Mini Select 与 Mini Dropdown Option 主件已从文档树移除且实例数为 0；业务实例 ID 保留并全部迁移到上述 OPA 主件。
- 组件样例 frame 已原位重建为 `1873:2516` `Spec / OPA / Field Controls`，只展示填写框、下拉选择框、搜索框三种样式。统一体系共 118 个实例：专家小程序 22、OPA 画布 19、患者小程序 18、项目目录 55、组件规范 4。
### 8.3 专家基础信息编辑跳转页

- 独立全屏画板 `1846:19566` `10D_编辑专家基础信息` 为 393×852；按用户要求使用跳转页，不复刻 OPA 抽屉或患者端底部 Sheet。
- 视觉参考患者小程序 `292:393` 的紧凑表单、输入边框、留白与固定操作区；全屏表单结构参考 `337:2`。业务字段与内容参考 OPA `206:1831`、`207:4278`、`258:5`。
- Header 返回按钮 `1846:19680`；可滚动 viewport `1846:19683`；重构后的表单 `1877:1880`。表单中的选项、单行输入、多行输入共 13 个字段节点，全部直接连接统一 `168:71` / `770:1142` OPA 主件，`rawControlCount=0`。
- 字段覆盖名称、科室、医院职称、单位（医院）、出诊省/市/区、详细地址、每日出诊开始/结束时间、可预约日、配置欢迎语与备注。仅“出诊地址”和“每日出诊时间”显示 `1863:2477` 必填 icon，全页恰有 2 个 required icon；其他实例关闭 `Show Required`。
- 专家头像继续复用 `1660:2293`；优势专病继续复用 `1520:2849` `Mini / Source Tag`，不得把头像、标签或菜单项拆成裸图层，也不得为相似样式另建重复组件。
- 进入：资料卡内部编辑按钮 → `1846:19566`；返回、取消、保存资料均 → `1673:5509`。二维码菜单仍独立进入 `1678:5842`。
- 本次没有修改 OPA 原弹窗 `207:4278`、独立正文 `258:5` 或任何 HTML；实时 Figma 为事实源。

### 8.4 项目目录 Page 的下拉展开状态

- `484:62`「项目目录」Page 上的下拉状态必须且仅分为 3 个顶层 Frame，不混放跨端状态：
  1. `552:62` `下拉框下拉状态｜专家 OPA端`；
  2. `1881:619` `下拉框下拉状态｜患者小程序端`，同步来源为患者端实际展开状态 `937:2744`；
  3. `1881:673` `下拉框下拉状态｜医生小程序端`，覆盖医院职称、省、市、区、开始时间、结束时间、可预约日共 7 类 Select。
- 页面中的真实展开状态需同步到对应端的目录 Frame；目录只保存规范化视觉状态，不复制业务页面或新增虚构结果页。
- 患者端、医生端与专家 OPA 端均直接复用 `770:1142` 的 `State=Open` 和 `770:1151` Option；端差异只由实例宽度与业务文案表达，不再建立 Context 变体。再次强调：`Focus != Open`。

## 9. 原型与 QA 证据

- 6 个消息行均 Navigate → `1671:5200`；返回 `1671:5204` → `1675:5627`。
- 底部导航仍在患者消息 / 我的患者 / 我的之间互跳，实时统计到 14 条有效目标连接。
- 顶部编辑按钮 `I1673:5899;1751:2439` → `1846:19566`；二维码菜单 `1673:5911` → `1678:5842`；关闭 `I1678:5964;1669:2389` → `1673:5509`。
- 账号切换 `1670:5203` 保留跨 Page Prototype URL，目标含 `page-id=1731:918&node-id=1675-5627`。
- 结构断言：5 个核心迁移画板完整；登录页与角色页各 1 份；角色卡为 `1812:2508` 的两个实例且垂直间距 16px；业务 Header 仅 `1671:5203`；消息行主件/实例均为 355.4px；假二维码不存在、真实二维码存在。
- 表单组件断言：`1846:19566` 内 `rawControlCount=0`，`1877:1880` 含 13 个 Field 实例、2 个 required icon；Label 为 12px、控件内辅助字为 14px，二者均以控件左边缘内缩 12px 对齐。Input / Select 主件基准仍为 260×36 / 220×36。
- 下拉状态断言：`484:62` 上恰有 `552:62`、`1881:619`、`1881:673` 三个顶层下拉状态 Frame；医生端 7 类 Select 完整，患者端来源节点 `937:2744` 已登记；Open 状态菜单项均连接 `770:1151`。
- 视觉 QA 已通过实时 `get_design_context` 检查 `1873:2516` 组件样例、`1846:19566` 专家编辑页、`1896:5307` 健康档案、`1675:5627` 患者消息、`1672:5393` 我的患者，以及 `1441:551 / 1881:619 / 1881:673` 三端下拉目录；同时复核 118 个实例的主件连接、尺寸、显隐属性与旧 Mini 节点清理。
- 最终截图：
  - `.codex-qa-expert-corrected/messages.png`；
  - `.codex-qa-expert-corrected/detail.png`；
  - `.codex-qa-expert-corrected/patients.png`；
  - `.codex-qa-expert-corrected/my.png`；
  - `.codex-qa-expert-corrected/qr.png`；
  - `.codex-qa-expert-corrected/tabs-component.png`；
  - 角色卡组件实时截图节点 `1812:2456`；
  - 登录角色页实时截图节点 `1815:1451`。
- 状态台账：`E:\work\AI专家分身New\figma设计画布\.codex-design-system-state-mini-components-20260807.json`。

## 10. 患者小程序健康档案与绿通复诊预约（2026-08-10）

### 10.1 健康档案双 Tab

- 患者小程序 Page：`265:432`。原画板 `1896:5307` 保留节点 ID，重命名为 `02A_健康档案_就医资料`；新增必要状态画板 `1983:5938` `02A2_健康档案_生活方式`，位于 x=2434、y=0。
- 两个状态都直接复用 `1771:2457` `Mini / Top Segmented Tabs` 的 `Items=2` 主件 `1771:2420`，不新增 Tab 家族：
  - 就医资料实例 `1983:5978`，第一项 Active；
  - 生活方式实例 `1983:6065`，第二项 Active；
  - 标签固定为“就医资料 / 生活方式”，两个 Count 均关闭。
- 页面固定结构统一为 Header 108px + Tab Region 60px + Scroll View 465.4px + Footer 64px。Tab 在滚动区外；两个 Scroll View 均为 `VERTICAL`，Footer 不随表单滚动。
- `1896:5307` 仅保留 `1897:5366` 诊断病例 Panel；`1983:5938` 仅保留生活方式 Panel 副本。既有 OPA Input / Select、附件上传行与保存按钮主件连接不变。
- 原型：就医资料 Tab → `1896:5307`；生活方式 Tab → `1983:5938`；均使用 0.2s DISSOLVE、EASE_OUT、重置滚动位置。两个状态的返回继续 → `292:118`。

### 10.2 绿通复诊预约卡三态

- 既有 `1572:2221` 已原位扩展为组件集 `1985:2857` `Mini / Revisit Appointment Card`，原主件 ID 保留为默认变体，唯一业务实例 `1573:4887` 不断链。
- 合法变体恰为 3 个：
  - `1572:2221` `Mode=Awaiting Visit`；
  - `1985:2776` `Mode=Awaiting Confirmation`；
  - `1985:2801` `Mode=Expert Assigned`。
- 状态标签位于 Title Row 右上角，直接复用 `176:395` `OPA / Tag`：待赴约使用 Brand / Small / Soft，待确认使用 Warning / Small / Soft。
- 按钮继续复用 `1480:3182` `Mini / Button`：待确认右侧按钮连接 `1480:3152` Disabled、文案“待专家确认”；专家指定状态连接 `1480:3142` Primary、文案“接受复诊”。禁用态无交互。
- 专家指定变体的安排区标题为“专家指定赴约安排”，使用 Warning Soft 黄色背景、Warning 边框和强调前景；卡片业务状态仍为“待赴约”。
- 样机内 `1573:4887` 为待赴约；样机左侧状态实例：`1987:5866` 待确认（x=-500,y=0），`1987:5921` 专家指定（x=-500,y=322）。

### 10.3 复诊记录表单

- 复诊记录没有新建平行标签/icon 家族。既有 `1498:4304` `Mini / Follow-up History Row / Compact` 已扩展为组件集 `1986:2834`，原 Follow-up 变体及现有实例保留。
- Revisit 行变体：`1986:2794` Attended、`1986:2804` Expired、`1986:2814` Rejected、`1986:2824` Cancelled。行内 Date / Time / Address 均为可编辑文本属性。
- 每行 327.4×64：左列日期 14px 主信息、时间 12px 灰色辅助信息；中列复用 `1570:2221` map-pin / 16px 与地址；右列复用 `176:395` OPA Tag。
- 状态语义：已赴约=Success、已过期=Warning、已拒绝=Danger、已取消=Neutral；状态始终保留文字，不能只靠颜色传达。
- 详情页 `1573:4871` 的 `1573:4886` 下新增 Panel `1987:5813` `复诊记录`；四个实例依次为 `1987:5818 / 1987:5830 / 1987:5842 / 1987:5854`。Main Content 保持垂直滚动，卡片与记录 Panel 间距 16px。
- 同步修正卡片标题为“张主任的绿通复诊预约”。未虚构记录行点击或卡片按钮跳转；详情返回仍使用既有 BACK。

### 10.4 QA 与交付边界

- 结构断言：两个健康档案状态各只有一个完整顶部 Tab 实例；Count 全部关闭；Tab destination 分别为 `1896:5307 / 1983:5938`；Header/Tab/Scroll/Footer 高度总和等于 697.4px。
- 组件断言：预约卡组件集 `1985:2857` 恰有 3 个 Mode；复诊记录组件集 `1986:2834` 恰有 1 个原 Follow-up + 4 个 Revisit 状态；详情页四行均连接对应主件。
- 状态断言：样机卡为“待赴约”；待确认样例按钮 main=`1480:3152`、Label=`待专家确认`；专家指定样例按钮 main=`1480:3142`、Label=`接受复诊`。
- 视觉 QA：实时 `get_design_context` 核对 `1896:5307`、`1983:5938`、`1573:4871`；实时截图核对 `1573:4871`、`1987:5866`、`1987:5921`。Tab、黄色安排区、四状态文字/颜色、日期/时间层级、地址 icon 和滚动可见性均通过。
- 本次只更新实时 Figma 与设计台账；未同步或修改任何 HTML。

## 11. 复诊记录详情四状态（2026-08-11）

- 页面：患者小程序 Page `265:432`。源画板 `1573:4871`《10_绿通复诊预约详情》的「复诊记录」四行作为入口：`1987:5818` / `1987:5830` / `1987:5842` / `1987:5854`。
- 新增四个 393×776 状态详情画板：
  - `2154:6277` `10A_复诊记录详情_已赴约`;
  - `2154:6401` `10B_复诊记录详情_已过期`;
  - `2154:6525` `10C_复诊记录详情_专家关闭`;
  - `2154:6649` `10D_复诊记录详情_已取消`。
- 四态共同结构：复诊状态摘要、「专家基础信息」、「赴约安排」中的赴约地址与时间、底部「再次发起」（次按钮）/「确认」（主按钮）。只有 `2154:6525` 含红色柔和「关闭理由」卡片。
- 复用：专家信息复用 `1667:2395` `Mini / Expert Profile Card`; 状态标签复用 `176:395` `OPA / Tag`; 地址/时间复用 `1570:2221` map-pin 与 `746:4432` clock; 底部操作复用 `1480:3127`/`1480:3122` `Mini / Button`。
- 状态词汇统一：行组件变体 `1986:2814` 更名为 `Type=Revisit, Status=Expert Closed`; 源行 `1987:5842` 显示「专家关闭」，不再使用「已拒绝」。
- 原型：四行分别 `NAVIGATE` 至同状态详情；详情返回和「确认」返回 `1573:4871`; 「再次发起」打开 `1946:5558`《患者小程序｜预约复诊》。
- QA：已截图对照 `1573:4871` 与四个详情状态；结构断言确认每页存在专家信息、地址、赴约安排与双按钮，且「关闭理由」仅出现在专家关闭页。
- 本次未同步 HTML；实时 Figma 为事实源。

## 12. 预约复诊专家近期排班表（2026-08-11）

- 目标画板：患者小程序 Page `265:432` 的 `1946:5558`《患者小程序｜预约复诊》。旧「期望预约时间」区替换为 `1950:5598`「专家近期排班表」。
- 排班范围：开始日期 `2276:6418` = `2026/08/10`，截止日期 `2276:6446` = `2026/09/10`；两者均复用 `770:1142` `OPA / Select` 的 `Kind=Date`、可见 Label 实例。
- 日历：`2276:6473` 为 42 格 2026 年8月日历。参考 OPA 排班时间 `2203:13560` / 排班周表 `2221:13642`：医生有排班日期为深海军蓝 `#07162F`，无排班、跨月或不在预约范围的日期为灰色 `#C9CDD4`；已选 8月20日为圆角青绿 `#13B7B3`，下方有灰色辅助字「已选择：2026年8月20日 · 周四」。
- 意向时间：`2276:6567` 复用 `770:1142` `Kind=Select`，值为「下午」。旁侧独立状态画板 `2278:6426`《患者小程序｜预约复诊｜意向时间下拉展开》含 `2278:6662` 下拉菜单，复用 `770:1151` `OPA / Dropdown Option`，统一提供「上午 / 中午 / 下午 / 晚上」四项，「下午」为 Selected 视觉状态。
- 原型：主页意向时间字段 `2276:6567` `NAVIGATE` 至展开画板 `2278:6426`; 展开中的 Select 与四个 Option 都返回 `1946:5558`。
- QA：已截图核对展开状态，结构断言确认 2 个 Date 实例、42 个日历格、1 个青绿已选格和 4 个时段选项；本次未同步 HTML。

## 13. 生活方式下拉展开状态（2026-08-12）

- 生活方式主页：患者小程序 Page `265:432` 的 `1983:5938`《02A2_健康档案_生活方式》。`1983:5953`“吸烟情况”继续复用 `770:1142` `OPA / Select`，已选值为“不吸烟”；点击 `NAVIGATE` 至展开状态。
- 新增相邻画板 `2339:6414`《02A3_健康档案_生活方式_吸烟情况展开》（`393×715`）：`2339:6428` 使用 `State=Open`，下方 `2339:6523` 复用 `770:1151` `OPA / Dropdown Option`。
- 选项：`2339:6524` 吸烟（Default）、`2339:6526` 不吸烟（Selected）、`2339:6528` 已戒烟（Default）。展开 Select 与三个选项均返回生活方式主页 `1983:5938`。
- 项目目录同步：`484:62`“项目目录”的患者端下拉状态总画板 `1881:619` 新增 `2340:925`“生活方式 · 吸烟情况 · 展开态”；其中 `2340:928` 为 Open Select，`2340:929` 为菜单，保持“不吸烟”选中。
- QA：已截图核对 `2339:6414` 与 `1881:619`；结构断言确认主页面触发、Open 状态、3 个选项及目录展示正确。本次未同步 HTML。


## 14. ????? v1.1 ?????????2026-08-12?

- ???????? v1.1 Page `2471:37726`????????????? `2548:2013`????????`2548:23402`????????`2549:1880`??????
- ????????????????????????????? / List Navigation?????????????????????????? ? ????? ? ?????????
- ?????????? `1985:2857` `Mini / Revisit Appointment Card`??? Mode ? `?????`?`1985:2801`??`?????`?`1985:2776`??`???`?`1572:2221`?????????????
- ?????????????????????????????????????????????? `1660:2285` `Mini / Avatar` ???????? `Doctor#1985:2` ???????????????????????????????????????????????????????????
- QA???????? `2548:2013`?`2548:23402`?`2549:1880`??????????????????????????????????????????????????????? HTML?


## 列表文本与栅格补充（2026-08-18）

- 任何 OPA 列表/数据表面板内部的工具栏、表头内容区、表格主区和分页行使用 20px 左右内边距；页面内容区相对全局壳层仍遵守 16px 外边距。
- 表格/表单业务文本的直接外框采用横向 `FILL` 与 `maxWidth=160px`；文字本身采用固定单行 `textAutoResize=NONE`、`textTruncation=DISABLED`、`maxLines=null`。内容不以省略号替代业务文本，外框与所在表格行高度不得随文字增长。
- 评分图标、状态 Tag、控件与分页项目继续复用既有组件，不受 160px 业务文本外框限制。



## 用户 / 账户详情弹窗层级

1. 详情弹窗的首行必须为头像、名称、性别/年龄等辅助信息；名称为主文本，辅助信息使用灰色。
2. 首行之后严格按重要性纵向组织信息；同类字段归并为一个板块，不将支付、专病、时间等关联信息拆成均权的多张字段卡。
3. 金额等主要信息使用加粗、放大的深色文本；支付方式、交易时间、状态等非主要信息在同板块右侧或右下角以灰色辅助文本呈现。
4. 若存在专病，付费方式标题置于主金额板块下方；专病名称及到期时间采用较大深色文本，支付状态使用灰色辅助文本。
5. 使用既有 OPA 弹窗、按钮、头像与图标组件；遵循内容区栅格、组件和文本规则。
