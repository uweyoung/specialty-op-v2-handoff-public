# 本目录 OP Web 设计系统（规范同步入口）
> 同步时间：2026-10-26。来源：E:/work/慢病共管系统-OPG、OPH、OPD/DESIGN_SYSTEM.md 与 E:/work 父级规则。
> 最新补充：先修三类 OPH 左侧导航；同时盘查全 file 表单，源 OP Web 表头下拉 icon / 内容 Auto Layout / 去除多余“高级筛选”等，以本地 .design-system/op-web/contracts/contract-v11-human-oph-sidebar-web-forms-20261026.md 为当前范围。
> 本文件以下保留来源项目说明；其中相对 systems/、output/、.coordination/ 证据路径仍指来源项目，不表示这些大证据包已复制或目标已验收。关键规范/当前接口已镜像到 .design-system/op-web/contracts 和 interfaces。全局规则快照同目录 GLOBAL_*，canonical 父级规则仍优先。
> 新 v10 精确5文字角色接口独立定义PASS，不是全部组件/消费者字体PASS。历史14px接口原值保留，当前标签/辅助/占位12px，实际输入/业务正文>=16px。同期本地业务 HTML/代码未修改。

# 慢病共管五端共享 Design System（v5）

## OPH 级别标签与权限标签

- **级别标签**表示医生级别或机构类别，使用固定三级配色。同级共用文字色与底色，不按人名、机构名或表格行换色。
  - 金色：市级医生、市级医院。
  - 蓝色：乡镇医生、社区全科医生、乡镇卫生院、社区卫生中心。
  - 绿色：村级/家庭医生、村卫生室、社区卫生站。
- **权限标签**表示本院账号权限，不表示医生级别。仅展示权限标签时，医院负责人用金色、管理员用蓝色、普通医生用绿色，分别绑定 `OPH / 权限标签` 对应样式。
- **姓名右侧只展示一种标签**，不得同时拼接级别与权限。需要在同一表单或列表展示两类信息时，权限放入独立字段或列；级别保留上述配色，该表全部权限标签统一使用 `OPH / 权限标签 / 同表灰色`（底色 `#F2F3F5`、文字 `#4E5969`）。例如医生列表中姓名旁显示市级医生，账户权限列灰色显示三种权限。
- 标签文字统一 12px，沿用 `OPA / Tag` 实例。Figma 标签规范及样例（设计链接需单独授权）。

## 最新字体覆盖：Web 标签/辅助字12px、正文最小16px（2026-10-26）
- 人类最新要求适用于本file全部设计系统、组件族/变体/嵌套实例与各业务Page交付消费者：标签与辅助字类统一12px；正文最小16px，标题/姓名/指标保持既有更高层级。旧“源控件11/14px”“Field占位14px”等Web例外不得豁免。
- 按语义分类，不按旧字号猜角色；实际业务值、表格正文、输入内容、导航与主要操作正文不能降为辅助12px。Tag/状态标签、辅助说明/计数/标注使用12px。源快照与历史归档只读留原值以说明差异，不冒称已符合新交付规则。
- 逐主件/变体/真实实例盘查 TextStyle 与字号覆盖，先列消费者再迁移，保留文字/字重/图标/业务属性/ID/完整原型；不全量resetOverrides、不直接修改只读源。宽窄/长文本/裁切与当前独立QA后才计完成。
- 本轮已将规则写入全局 `E:/work/AGENTS.md`、`E:/work/DESIGN_SYSTEM.md` 并更新既有全局盘查定时规则；全file尚未按此新字体规则逐项改完，继续由原owner与既有停止门推进，不将旧源忠实复刻PASS当作新字级PASS。当前三张OPD身份卡角色Tag会定向从14改12，并做本轮增量复验。

## 最新 v9 覆盖：底部身份卡与跨 Page OP Web 标准（2026-10-26）
- 人类新要求：侧栏身份卡底色/底纹参考 `〔Figma 文件标识未公开〕 / 12346:80783`，身份卡固定在左侧最下方；具体合同 `.coordination/opd-migration/contract-v9-shared-web-card-bottom-20261026.md` 覆盖下文旧位置描述。
- OPD主件 `620:12404` 子序 Brand→可滚动 Navigation→底部 Identity；底卡四边12。三机构卡仍保留，市级浅暖金底精确匹配源 `#FBF4E3`，蓝/绿机构语义保留，三卡原生底纹来自源 `12346:80784`（本地 `696:407/408/409`）。只取指定卡片表面，不把源小程序布局套到Web。
- 其它业务Page也以源 OP Web `10716:80534` 的同类页面/组件/变量/字体/栅格/布局和还原质量为标准，采用相同合并底部身份卡视觉；保留各端业务导航、身份、字段、权限及数据，不机械复制OPD功能或伪造医生身份。DS Page负责归档共享规范。全局顶栏仍无搜索。
- 本轮直接写仅OPD共享资产与消费者；其它Page通过既有「全局盘查与opd」定时任务及原owner逐当前版本推进，不能因为规则已更新就宣称其它Page已改完或沿用旧壳PASS。保留所有既有停止门和已验未变正文，当前证据见 `output/opd-card-bottom-20261026/`。

## 最新 OPD v8 重构合同（2026-10-26，人类新要求优先）
- 目标文件仍为 `〔Figma 文件标识未公开〕`，OPD Page `180:3041`；源 `〔Figma 文件标识未公开〕` 的 OP 系统 Web Page `10716:80534` 保持只读。最新人类确认“以本轮重构为准，我会暂停其它任务”；旧协调任务也已确认停止 OPD 写入与回放。
- **全文件六 Page 的全局 Header/Topbar 不再放全局搜索。** 内容区列表/会话查询保留。不得按旧 Header 配方恢复全局 Search。
- OPD 新导航为源 Web 的 9 个一级、15 个二级、18 个真实落点；保留独有 **转诊接诊**，不再展示旧“权限管理中心”一级入口。源“账户与营销管理→团队账号管理中心”当前提供角色/权限详情，而非凭空账号表。
- 当前事实入口 `output/opd-refactor-20261026/route-registry-v8.json`，最终结构快照 `final-readback.json`。原 41 根 ID 保留，补 9 根后共 50 根；旧第四“企业健康管理员”首页隐藏保留，49 根可见。不能将 50 根均计为导航路由。
- 三类首页：`184:31862` 三明市第一医院（橙）、`184:34191` xx卫生社（蓝）、`184:34369` xx社区卫生所（绿）。三页共用相同源首页正文（4 KPI、5 快捷、双图表），仅身份卡的机构、角色与颜色不同；其它具体页只使用三明市第一医院身份。
- 侧栏主件 `620:12404`；合并账号/机构卡组件集 `618:10432`（三主件 `618:10387`、`618:10402`、`618:10417`）。首行为真实摄影头像＋18 Bold 姓名与下行角色 Tag；再下两行为科室、医院灰字且带图标。没有第二个底部账号块。旧侧栏隐藏归档，不从旧层恢复“所属机构/账号”双块。
- 新 DS 板 `618:10326` 在独立空白区；七个源导航图标逐 SVG 复用、单一直接 Union/Fill-only/Scale，使用真实 `lockAspectRatio()` 方法。其源 ID 对照在 `identity-receipt.json`；不要将方法当布尔属性赋值。源 clone 不等于 linked-library import。
- 首页源 KPI/快捷主件 `632:405`、`632:417`，图表主件 `635:407`、`635:455`；图表为原生可编辑图层，不是整页截图。趋势点值由源点位及 0–240 刻度映射，原始证据在本轮目录，不冒称读取了服务端真实指标。快捷入口有窄宽 Auto Layout wrap；表格以真实控件、原始业务值与滚动容器适配。
- 新缺失页面的原文/字段/记录来源与边界见 `source-content/checkpoint.json`、`feature-pages/manifest.json`。档案源 `10716:84684` 是详情，不能说源已有档案列表；绿通列表源为 `10716:92824`，不能误用 `92660` 详情。源知识表实际可读 10 行而总计写 12，保持总计、按当页 10 行校正 footer，不造另外两行；交易按真实今天/昨天/日期值倒序，不造新金额与时间。
- 头像：医生沿用已核 Unsplash 128px/7192bytes；本轮女性患者摄影素材为 128×128/10049bytes，来源与两个 IMAGE 填充定位见 `female-avatar-provenance.json`，不代表真实患者，不作商用授权声明。
- 验证范围必须如实分开：本轮新壳层、导航、三首页、新默认页面与原型跳转有当前证据；原有业务正文和旧状态保留，不把历史 body-stage PASS 或此轮壳层 PASS 冒称全部源页面逐像素、全旧态或全 DS 完成。最终独立增量 QA `shell-final-qa-report.json` 为限定范围 PASS：六 Page 441 个 Header 候选（429 可见）全局搜索为 0；18 导航落点有效；首页 1600×1000 / 1280×900 已检查且测试恢复，原 41 body ID 和原型 payload 保留。旧正文不声称逐字不变，具体差异与边界见报告。本轮新DS与新正文另完成同值TextStyle/间距圆角token归一，7个必要文字角色补充、2154项token绑定，0.001px以上几何差为0，回执 `dsBindingReceipt.json`/`contentBindingReceipt.json`，不修改旧实例覆盖；旧 v5/v6 记录只作历史，不再以旧 12 一级/21 路由矩阵作为当前 OPD 导航事实。

## 范围与事实源
- 同一 Figma 文件 `〔Figma 文件标识未公开〕`，独立 DS Page `28:64`；业务为 OPG、三个 OPH、OPD。各 Page 保持唯一写者。
- 当前合同：`.coordination/opd-migration/contract-v5.md`；OPD 业务补充为 `contract-opd-v6.md`。新建范围限一级、二级导航；旧状态不删除。最新交付审计的文字和质量检查覆盖全部已有状态。
- Web参考：`〔Figma 文件标识未公开〕` 的 Page `10716:80534`，知识库 `10716:81096`、分身管理 `10954:120752`；组件 Page `164:107`。C端 `12211:61644` 不作Web布局依据。
- 参考 Figma 与源 HTML 只读。字体替换 Noto Sans SC、真实摄影头像是用户已批准要求。

## 实际组件接口与状态
唯一当前入口：`systems/design-system/web-v5-interface.json`。源组件未发布，真实跨文件 import 探针失败；当前为保留原生层级、参数、属性与实际图标依赖的 **source-clone**，不是 linked-library import。
- 原生源包：`web-v5-source/source-package.json`（165节点、32变量）；源节点/key、本地ID、属性、变量和样式映射在接口及 `web-v5-source-clone-map.json`。
- 一级/二级导航共6态，actual/default依赖子集已独立通过：`web-v5-navigation-qa.md`。数量1/2/3/4已齐，2/3/4增量与真实内部槽消费独立通过 `web-v5-quantity-qa.md`，原1态ID不变；源preferred icon keys保留为元数据，不能声称所有图标已可本地swap。
- PC Search两态、TextButton九态、TableAction三态、Pagination四态及其SearchButton/图标依赖已独立阶段PASS，见 `web-v5-controls-qa.md`；只证明PC/default依赖子集，不代表整页通过。
- UnderlineTab源两态已独立阶段PASS，HUG/AUTO、真实active底边3px和变量/字体见 `web-v5-tabs-qa.md`，来源 `web-v5-source/tabs-package.json`。
- 新增Field原生源包334节点：Input 16态含Textarea、Select仅4态（不含Date）、Checkbox两态与5个实际依赖已独立阶段通过 `web-v5-fields-qa.json`（3191C189…C31E2）。接口 `web-v5-fields-interface.json`；全入口536映射。原生BOOL量化差及源raw字体均保留披露，不代表全DS完成。
- 源陈旧swap默认ID `172:56`、`749:571` 已不存在，实际left图标依赖保留且fallback已声明；TableAction默认不显示图标。业务操作必须用语义正确的本地图标显式替换。
- `migration-v4-interface.json` 是CC兼容层，保留既有主件ID及实例覆盖，不是源复制接口。未核验或未迁移的旧控件不冒称v5完成。

## Web布局契约
Root横向AutoLayout；Sidebar248，品牌区高72（mark36 + 产品名 + 机构说明分层，长名自适应，不绝对重叠）；Main纵向FILL。
Header64，源水平内边距20/gap16；主内容四边16，纵向12/横向16。面板圆角8，常规控件圆角6/高36。
2026-10-26 direct human 新要求覆盖旧Header Search配方：本目标file所有顶部全局导航不放全局搜索框，不能为追求源Input复用而重新加入；内容区业务搜索/筛选继续保留，共享DS的Input/Search主件与接口不删除。各Page的Header按此新需求版本化核验，未变且已验的body内容保留历史PASS，不冒称当前Header已通过。OPD侧栏身份卡/导航重构仅属其新写者范围，不自动套到OPG或其它OPH。当前外部搜索移除receipt仅列1:2/1:3/1:4共338个Header，不含OPG0:1；不据此宣称OPG已改、已无搜索或全部348已由本任务验证。
列表必须有统计、右上搜索与操作、真实表头/记录、右下分页：toolbar60、表头42、多行行高至少64、分页行52。不得裁切丢失业务文本。表格列宽与剩余内容区由AutoLayout管理。
源原值与产品合同有差异时需声明：源按钮部分高35、Search内框r8、部分文字16/22；主件保留源结构原值，业务实例可按合同定向规范化至高36/r6，不能伪称源原本就是合同值。
Source Search Group仅复制PC两态，Set恢复源HORIZONTAL/HUG/gap16，收合宽736；不伪称含Mobile原族1488。
分页Next使用真实源水平镜像矩阵，不用旋转近似。

## 字体、颜色、样式
主要业务正文/表格16px及以上；辅助及Field占位14px、图表刻度12px。主标题22/30 Bold，分区18/26 Medium，正文16/24；源导航保留16/21.6及匹配的真实文字样式。
浅青主操作底+深字，品牌前景#087F7B；禁止浅青上白字。Source-clone变量34保留实时observed原值及真实别名于独立source collection；原CC兼容canonical116变量仍在v4三集合。两层明确区分，不宣称全部旧Page已迁移。新Field源label12/helper11或12/placeholder14真实保留；业务实例须按合同14/16显式适配或用真实属性隐藏辅助文本，不伪称源全为14。
v4声明色与源漂移的记录保留在reference-v4-evidence.json；不得静默改写源值或将差异隐去。先设置fontName，再绑定textStyleId。不得全量resetOverrides导致业务文本、图标或状态丢失。

## 内容、权限与资产
交付界面不保留非交付措辞。未连接的服务显示未连接/未提交/未读取，不能声称已发短信、下发权限、发布医疗内容或轮换密钥。保留授权范围、脱敏、医疗安全和未取得服务结果的边界。
一个OPH只有一种医生机构标签：村医/家医、乡/镇医、市医、企业健康管理员。OPD源的四种RBAC身份与这些机构标签不是同一维度；不混用，不提供跨机构混合标签切换。
摄影头像主件28:277，128×128/7192bytes，Unsplash导入来源及哈希见avatar-provenance.json；不代表真实医生/患者，不作商用授权声明。图标优先复用本地合适组件；新增仅按项目iconfont来源归档。

## 放置与验收
业务画布按导航归组，小组并排pack，每行最多4完整画板，超出换行；组间320、画板间160，按实际所有深度可视边界校验，不覆盖旧层。DS Page按组件组织，不按完整界面4列处理。
OPG坐标整理126根（42完整+84保留反馈）已独立通过；该结果不代表旧页面内部Web布局通过。文字批次后需再次核查可见范围和覆盖。
市级OPH当前配方 `v5-native-chrome-referral-v3` 已独立通过58:13168单试点，SHA A256BEEA…E8155；旧C43及旧配方仅历史保留。允许当前已验证组件家族小批复用，不代表整Page。OPG57:77已独立阶段通过 `web-v5-sample-independent-qa.json`（C239DD7F…2E981），保留原冻结manifest与双宽图，注册审核、居民列表、医生列表另3根已独立阶段通过首批QA（0D569927…6004C），医患绑定、内容审核、敏感词与合规另3根通过第二批独立QA（1C1317DD…728952，19/19），家庭包关系管理另1根通过第三批独立QA（85510C61…FF825，19/19），用户看板代表屏另1根通过第四批独立QA（5A9A6B66…83092，19业务+4图标依赖检查），累计9/25；其余16导航及17个既有非导航完整状态需各自适配和验收。OPD工作台184:31862消费样板通过不等于DS全库或所有路由通过。mainID正确不等于几何保真，需实查padding/radius/fills/gap/trigger；不全量resetOverrides。6个Button icon意图1:1但实际20×19的后续缩放比例受只读API限制，仍是明确行为缺口，不因试点PASS消失。只有当前版本结构、截图、实例内容、伸缩和独立复核均通过才报告整体完成。



## 全 DS 收敛与当前局部适配（2026-10-25）
全库现状及待办入口 `systems/design-system/full-ds-remaining-checklist-20261025.json`：13根、28组件族、268主件、212变量、34文字样式。已验12个原生源族/536映射不代表全库完成；16个旧族97变体、其它独立主件、变量语义与消费者绑定、43处无样式文字分类仍须逐项核验。0 Paint/Grid Style不视为必须新增数量。
当前OPG三个Switch实例131:1574/1576/1578仅加与源相同的Panel效果样式，原State、几何、完整原型及两个共享主件未改；当前消费者独立QA通过，不冒称SourceSwitch全族/Off运行态通过。只读发现的源导航数量族为1–4；5/6仍是独立业务扩展依赖，未创建、未冒充真实源变体。六Button未来缩放比例限制继续开放。

### 变量只读核验与精确待办（2026-10-25）
当前212变量/5集合结构、各本地模式值、类型、别名存在与类型/循环、WEB语法检查通过；冻结源34个Light值一致。另实时读取两个源远端变量，发现本地249:33041 fill/2与249:33042 Light/gray/gray-2的picker scopes比源更宽，须在实际绑定/消费者审计后仅修scope元数据；本次变量写入0。详见 `current-variables-structural-qa-20261025.json` 与 `current-variable-scope-drift-20261025.json`。此结论不是全部变量角色/绑定、源Dark模式或全DS验收。84个compact反馈只排除导航计数，最终旧状态质量不豁免。

### 用户看板图表与趋势图标的限定验收（2026-10-25）
用户看板10:2当前587节点版本通过：原5KPI/15完整原型、125peer不变；5机构原值421/1342/503/251/330合2847保留，仅Figma纠正源柱高与轴线的定量矛盾，统一0–1400线性映射，原刻度值不改。正常趋势2×14点、7稀疏日期、area/marker保留；响应式SCALE产生10处raw浮点差异已列明，不宣称字节原样。29SVG文字双宽单行，环94.8%用Noto Bold20。
DS新增Down447:8966/Up447:8969来自已归档Iconfont43240/id33385430，Up是明确180°方向派生，16px主件及实际5个12pxKPI消费者通过独立验收；源许可未声明，不称商用授权或全图标库/全DS通过。新board447:8959与旧13根全深覆盖0；旧13根仅BBox核验，不冒称其全子树canonical全等。接口及证据见trend-arrow-components-summary.json及trend-arrow-components-current-qa.json，原12Source族/536映射未变。
SourceInfoToast已完成限定只读查证：组件页104sets/真实Web名称及有界null-main/已添加Arco库Toast搜索未找到匹配Info；真实Toast4723:1810仅Neutral/Success/Warning/Danger，Neutral4723:1798是灰圆点，无i/info或iconSwap。其它源Page/未添加库/任意standalone未穷尽，不宣称全文件绝无Info。未创建本地SourceInfo main/API，旧69:5981/167:17500不冒称Source；City169:36435仍依赖pending，该历史缺口已由下文经用户确认的真实Neutral单态与独立接口门接续；并未创造Info，由原写者版本化接入。

### 已验 Neutral 单态补充接口（2026-10-25）
用户已确认用真实Neutral承载“已返回登录入口；服务端会话状态尚未验证。”。独立19/19通过后发布 `systems/design-system/web-v5-toast-neutral-interface-v1.json`（readyForConsumer=true），主件481:345/set481:346，真实TEXT属性 `反馈文本#481:0`、Tone仅Neutral，无Info/i/iconSwap。源4723:1798默认320×48/r10/p12,14/g10/8px灰点保留；源真shadow .12/offset6/r16，不用旧Panelshadow。默认/440长文/320窄版/HUG为320×48/440×48/320×64/326×48，长句和句号完整。只增1源变量481:338→249:33029、Medium14/20文字和Toast效果两个精确角色样式；旧14根1378全深节点、旧212变量/34文字样式/原Panelshadow保持。
源其余3Tone未导入验收，Info缺口原发现范围仍如实保留。base12族/536映射文件不改，额外已验入口由 `web-v5-supplements.json` 登记，后续复用查补充映射避免重复造变量。City169:36435已由原唯一写者版本化接入真实Neutral实例502:12880，原169:36490隐藏保留；其单消费者增量通过独立13/13核验（`navigation-v5-169-36435-neutral-v2-independent-qa-v1.json`，B5A4BB4A…827F2）。此消费者门不证明其它结果态、其它Tone或真实服务端会话行为。City另4条既有Error消息只登记真实Source Danger必要单态依赖，尚无已验本地接口，不以Neutral或Success替代，不阻塞无此依赖的导航及旧态质量。

### 已验 Danger 必要单态补充接口（2026-10-26）
上述“其余3Tone/尚无接口”为Neutral发布时的历史边界。当前仅新增必要Danger单态，独立22/22通过（`web-v5-toast-danger-independent-qa.json`，81FC7036…17DD3），正式接口 `web-v5-toast-danger-interface-v1.json`（0CDDFE90…FFB79），main563:352/set563:353、TEXT `反馈文本#563:0`，Tone仅Danger。源4723:1807/1809当前真实两节点、没有图标，不套Neutral灰点：320×48/r10/p10,18/g10、Medium14/AUTO、红色20%底/描边及0.2描边宽；专用红shadow alpha.16/dy6/r16/spread-6/behindfalse，绝非Neutral或Panel效果。四原错误句、160×54窄版与176×48 HUG实例完整；后两项为明确布局适配，raw main不变。
仅加1文字角色样式和1效果样式，复用红800变量249:33034，旧15根1408节点、旧213变量/35文字样式/2效果逐项哈希不变，独立全深覆盖0及实际PNG通过。只证明此单态与6示例，不计市级4个消费者或全DS通过，Success/Warning、既有质量及六Button比例行为缺口继续开放。OPG内容/服务batch5当前基线校验不符已停止，未写入、未计通过，累计仍9/25；不重新设基线覆盖当前内容。
