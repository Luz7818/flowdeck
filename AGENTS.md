# AGENTS.md —— FlowDeck 项目协作与代码开发规范(唯一权威入口)

> 用途:给 AI 编码助手与所有开发者。这里是规范入口与索引:目标、原则、流程、模块规则、维护矩阵、
> 阅读清单都在这份文件里。细则一律链接到对应文件,冲突时以细则文件为准并回改本文件。
> 被别的文档引用的事实(测试数、命令、路径)以本文件为准,其他文档只链接不复述。

## 项目目标

- 定位:一个 MCP 服务器 + 浏览器框线图画布。把 AI IDE(Cursor / Claude Code / ZCode / Qoder 等)
  对话中"向使用者确认任务流程/方案"这一步,从纯文本变成可拖拽、可连线的模块化画布;确认结果以
  JSON + Markdown 双份自动流回 agent。形态:npm 包(CLI + MCP 服务)+ 本地 Web 页面。
- 核心功能:
  - `present_plan` MCP 工具:把 agent 的结构化计划渲染为画布,确认后返回线性化计划与摘要
  - 框线图编辑:节点自由拖拽、拉线改执行顺序、拉线加依赖、添加/删除模块、连线改接与删除
  - 零 LLM 手动模式:`flowdeck open` 把 Markdown 计划变成画布;`flowdeck history` 回看确认记录;`flowdeck serve` 启动 MCP 服务器(仓库态入口 `node packages/mcp/bin/flowdeck.js <子命令>`;npm 发布后对应 `npx @flowdeck/mcp <子命令>`,当前尚未上架)
- 技术栈:TypeScript(strict)运行于 Node ≥ 20;MCP SDK `@modelcontextprotocol/sdk` ^1.32;
  画布 React 19 + `@xyflow/react` 12;样式 Tailwind 4(复核:`node -v`、`npm ls @xyflow/react react`)
- 详情:[README.md](README.md)、[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## 开发原则

1. 正确性优先。
2. 可维护性优先。
3. 代码简洁、项目简洁。
4. 小步迭代。
5. 单模块开发。
6. 每个改动必须有明确设计与验收标准。
7. 禁止一次生成整个项目。
8. 禁止跳步开发。

执行口径:先想后写(假设与歧义先挑明);最简优先(不加没要求的功能与抽象);外科手术式改动
(每行改动可追溯到需求);目标驱动(宣称完成前先跑通验证)。零 LLM 依赖是产品底线:画布服务
只做渲染与回传,不得引入任何模型调用或 API key。

## 开发流程

**分析 → 设计 → 实现 → 测试 → 文档更新 → Git提交 → 等待确认**。不得跳过任何阶段。

| 阶段 | 产出物 | 放行标准 |
|---|---|---|
| 分析 | 影响面清单(动哪些文件、影响哪些模块) | 影响面说全,无"顺手改"的暗项 |
| 设计 | 方案说明(思路、数据/接口变化、回退方式) | 验收标准已定义;与更简方案比较过 |
| 实现 | 代码 | 只含设计内改动,无未用导入与死代码 |
| 测试 | 测试结果 | 符合 [docs/TESTING.md](docs/TESTING.md) |
| 文档更新 | 受影响文档 diff | 下方维护矩阵逐项过完 |
| Git提交 | 提交 | 符合 [docs/GIT.md](docs/GIT.md),一批一提交 |
| 等待确认 | —— | 等人确认后才进入下一步 |

未创建 `docs/DEVELOPMENT.md`(单人 + AI 协作,流程以本表为准)。

## 模块开发规则

- 一个智能体一次只开发一个模块;模块完成后才能进入下一模块。
- 如需同时开发,使用多个子智能体,每个子智能体同样一次只开发一个模块。

模块完成标准(全部满足才算完成):

1. 功能完成:达到 [TODO.md](TODO.md) 中该模块的验收标准。
2. 测试通过:符合 [docs/TESTING.md](docs/TESTING.md)。
3. 最简原则:代码和项目架构都保持最简洁,无冗余抽象与重复实现。
4. [TODO.md](TODO.md) 更新:勾选完成项、明确下一项。
5. [HISTORY.md](HISTORY.md) 追加变更记录。
6. 受影响的 docs 更新(按需)。
7. [README.md](README.md) 更新(如有面向使用者的变化)。
8. Commit message 符合 [docs/GIT.md](docs/GIT.md)。

## 文档维护规则

| 事件 | 需更新 |
|---|---|
| 模块完成 | `TODO.md`、`HISTORY.md`、受影响 docs、新增子文件夹的说明 |
| 架构决策(选型、目录/数据模型/接口变更、新依赖、推翻决策) | `docs/ARCHITECTURE.md` + `HISTORY.md` 记录缘由 |
| 命令/入口/参数/目录结构变化 | `README.md` / `docs/GET-START.md` / 对应子目录 README |
| 增删一级或二级目录 | 仓根 `目录说明.md` + 父目录 README 的子目录表 |
| 测试数/依赖/门禁命令/已知坑变化 | 本文件的「当前状态」与「已知坑」 |
| 新对话/新任务开始 | 按下方阅读清单阅读 |

按需规范文件的取舍(2026-10-15 定,推翻时须在 HISTORY.md 记缘由):已创建 `DESIGN.md` 与
`docs/DEPLOYMENT.md`;不创建 `docs/PAGE-STRUCTURE.md`(组件结构并入 ARCHITECTURE,避免两处漂移)、
`docs/DEVELOPMENT.md`、`docs/REGISTRY.md`(无组件分发)、`docs/REFACTORING.md`(暂无重构专项约定)。

## 开发前阅读清单

每个新对话/新任务,按顺序阅读:

1. 本文件(`AGENTS.md`)
2. [TODO.md](TODO.md)
3. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
4. [docs/GET-START.md](docs/GET-START.md)
5. [HISTORY.md](HISTORY.md)(近期变更)
6. 与任务相关的专项规范(`docs/CODE-STYLE.md`、`docs/TESTING.md`、`docs/GIT.md`、`DESIGN.md`、
   `docs/DEPLOYMENT.md`、`docs/ide-setup.md`)

阅读完成后**不要写代码**:先做架构评审,输出——项目理解 / 核心模块 / 模块依赖关系 / 潜在风险 /
建议优化项 / 推荐开发顺序 / 是否发现架构问题——然后等待确认。

## Git 索引

- Git 规范:[docs/GIT.md](docs/GIT.md)(分支提交、必须入库/禁止上传、commit message、一批一提交)
- 工作区文档门禁:提交前跑 `python ../文档标准/check_docs.py flowdeck`(仅本工作区可用:检查器在仓库外的 `文档标准/` 下,退出码 0 才许提交)

## 当前状态

| 项 | 值 | 复核命令 |
|---|---|---|
| 版本 | 0.9.0 | `node -p "require('./packages/mcp/package.json').version"` |
| npm 发布 | 未上架(2026-12-17 复核 `npm view @flowdeck/mcp version` 返回 E404),待账号发布 | `npm view @flowdeck/mcp version` |
| 端到端测试 | 全部断言通过,预期输出含 ALL PASS(37 条) | `npm run test:e2e` |
| core 单测 | 48 用例全绿(node:test,零依赖) | `npm run test:core` |
| 构建 | 三包(core → web → mcp)exit 0 | `npm run build` |
| 动效令牌闸门 | 三断言全绿:var(--dur 消费非 0 / web src transition-all=0 / index.css 裸秒值仅剩 token-exempt 豁免行(批2 归仓) | `npm run check:tokens` |
| CI | GitHub Actions:build + test:core + test:e2e(ubuntu/windows 矩阵)+ token-gate(ubuntu 单跑) | `.github/workflows/ci.yml` |
| 运行时依赖 | 各包 `package.json` 的 `dependencies` | — |
| 存档目录 | `~/.flowdeck/history/`(agent 运行时生成,勿手改) | `ls ~/.flowdeck/history` |

## 已知坑(省下一次的调查时间)

- 受控模式下用 `setEdges` 整表恢复历史快照, xyflow 的增量 diff 会给"端点节点在上一份状态里
  不存在"的边(典型: redo 重新加回模块)留下失效的边内部状态——该连线此后永不渲染, 后续任何
  重推/改 id/清空重建都无法唤醒。因此撤销/重做通过重挂载 `<ReactFlow>`(key=flowEpoch)恢复,
  且重挂载后必须重置测量兜底开关(`measurementFixed`)并轮询重测, 否则全新节点全部未测量、
  连线整体消失。修复验证时注意: 该缺陷的表现是非确定的, 单次通过不代表修复。
- 遮挡/最小化的浏览器窗口停止产出渲染帧,ResizeObserver 与 requestAnimationFrame 全部不触发,
  React Flow 节点因此永远处于未测量状态、连线不渲染——这不是代码回归。FlowView 内置了
  无帧测量兜底(轮询 + `updateNodeInternals` DOM 直读),自动化测试遇"节点在边不在"先检查窗口
  是否被遮挡。同一机理还会卡死 d3-zoom 的时长动画(setCenter/fitView 带 duration 永远停在
  第一帧)——FlowView 挂载时探测 rAF 健康度(`rafHealthy`),不健康时相机移动直接瞬移(duration 0)。
  添加模块走的是另一条兜底:新节点挂载时预置 `measured` 尺寸让 xyflow 视为已测量、立即可见
  (RO 永不触发的后台 webview 上轮询救不回首帧),真实测量随后覆盖。
- 工作区 npm 会拦 esbuild 的 postinstall(`allow-scripts`),首次 `npm install` 后需要
  `npm approve-scripts esbuild && npm rebuild esbuild`,否则 vite 构建报错。
- `packages/mcp/web-dist/` 是发布布局的打包产物,由 `scripts/prepare-publish.mjs` 生成;
  开发态若手动创建它会盖住 `packages/web/dist` 的新构建(解析顺序见
  `packages/mcp/src/canvas-server.ts` 的 `resolveWebDist`),开发时保持该目录不存在。
- Windows WinNAT 会保留大段端口(本机实测 7779–7978),绑定这些端口报 EACCES 而非
  EADDRINUSE;宿主对两者同样回退随机端口并在 stderr 告警。测试与脚本不要假定固定端口
  可用——e2e 从 stderr 的画布 URL 拿真实端口与会话 id。
- Node 对失败 `listen()` 不撤销已注册的 'listening' 回调:同一条 Promise 里"失败后重试
  listen"必须先 `off` 干净旧回调,否则旧回调抢先 resolve 首选端口,URL 指向死端口。
- 自动化环境(IAB)里 `fill()` 不触发 React 受控组件的 onChange、键盘事件不达页面:
  测试请用原生 value setter + `input` 事件,或真实鼠标。这是环境限制,不是产品 bug。
  同理:IAB 的 CUA `double_click` 不产生原生 `dblclick` 事件(两次 click 间隔超阈值),
  部分按键 `keypress` 不达页面——验证双击/键盘交互用 `dispatchEvent` 合成事件直派,
  真实浏览器不受影响。
- e2e 假浏览器只说 WS 协议、不发 HTTP 子资源请求,宿主的 HTTP 行为回归对 e2e 隐形:
  2026-11-02 的 Host/Origin 守卫就曾把「带同源 Origin 的 module 脚本请求」403 掉
  (真实浏览器整页空白、e2e 全绿)。改宿主入口逻辑必须补两类断言:恶意头拒绝 +
  合法真实浏览器头(含同源 Origin)放行,并跑一次真浏览器冒烟(GET-START §2 的
  30 秒路径即可)。
- xyflow 给测量完成的节点写内联 `visibility: visible`,会覆盖任何祖先的继承
  hidden——「隐藏画布」不能依赖外层 visibility(`invisible` 类),遮盖方必须自带
  不透明背景(2026-11-04:历史 overlay 改半透明渐变后画布节点透出,垫不透明底修复)。
- IAB 自动化里 rAF/截图面会随窗口遮挡间歇性失活,动画逐帧验证不可靠;结构化断言
  (类挂载、computed transition、几何)比帧采样稳,视觉确认靠真实窗口人工看。

## 计划确认规范
当你需要在执行多步骤任务前向我确认计划/方案时,必须调用 flowdeck 的 present_plan 工具:
- 把计划拆成模块传入:step(步骤)、group(阶段)、question(需要我决策的问题,给出选项)、
  suggestion(候选方案)、risk(不可逆/高风险操作)、checkpoint(验收标准)、resource(涉及文件)
- 我会在浏览器画布上调整并确认;工具返回的 Markdown 摘要是最终版本,请严格按它执行,
  其中标注"已移除"的步骤不要执行,问题卡的答案视为我的决定
- 如果工具返回 cancelled,改用纯文本方式和我确认
