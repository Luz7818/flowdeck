# DEPLOYMENT —— FlowDeck 构建与发布

> 用途:给发布和排障的人与 AI。怎么构建、发布到 npm、怎么确认发布成功、失败怎么回滚都在这里。
> 按需文件:在 `AGENTS.md` 登记索引;本项目无服务器部署,部署 = npm 包发布。

## 构建与发布

> 当前状态(2026-12-17 复核):`npm view @flowdeck/mcp version` 与 `@flowdeck/core` 均返回
> E404,两包尚未上架;下表是首次发布的目标与步骤,实际进度以 `TODO.md` 模块 7 为准。

| 步骤 | 命令 | 预期 |
|---|---|---|
| 构建 | `npm run build` | 三包(core → web → mcp)依次编译,退出码 0 |
| 发布准备 | `node scripts/prepare-publish.mjs` | 全量构建 + 画布拷入 `packages/mcp/web-dist/` + 对齐 `server.json` 版本 + 两包 `npm pack --dry-run` 清单 + 打印检查清单 |
| 发布核心包 | `npm publish -w @flowdeck/core` | registry 出现 @flowdeck/core@0.9.0 |
| 发布 MCP 包 | `npm publish -w @flowdeck/mcp` | registry 出现 @flowdeck/mcp@0.9.0(依赖刚发的 core) |
| 验证 | `npm view @flowdeck/mcp version` | 输出 `0.9.0` |
| 冒烟 | `npx -y @flowdeck/mcp history` | 拉包成功并打开历史查看器(`npx -y @flowdeck/mcp serve` 为 IDE 配置入口) |
| MCP Registry | 在 registry.modelcontextprotocol.io 以 GitHub 方式登记本仓库 | 服务器条目出现,指向刚发布的 npm 包(`server.json` 已就绪,版本随 prepare-publish 对齐) |

发布顺序固定先 core 后 mcp:mcp 的 `dependencies` 声明了 `@flowdeck/core`,顺序反了会发布
一个指向不存在版本的包。

`prepare-publish.mjs` 清单中的「0.9.0 已手动首发」是清单第 2-3 步执行后的前瞻口径;
当前实际发布状态以 `npm view @flowdeck/mcp version` 与 `TODO.md` 模块 7 为准。

CI 发布走 `.github/workflows/publish.yml`(Trusted Publisher / OIDC,仅 `workflow_dispatch`
手动触发,tag 推送不触发):先复跑 `prepare-publish.mjs` + `test:core` + `test:e2e`,全绿后
core → mcp 两步 `npm publish`。首次发布按上表手动路径;配置 Trusted Publisher 后的后续版本
可 dispatch 该工作流(前提:该版本号从未发布过),完整清单见 `node scripts/prepare-publish.mjs`
打印的 checklist。

## 环境与密钥

- npm 账号与登录:`npm whoami` 应输出用户名;未登录先 `npm login`。
- 运行时环境变量(只写名字与作用,发布产物不内置任何真实值):

| 变量 | 作用 |
|---|---|
| `FLOWDECK_PORT` | 画布宿主首选端口,默认 7688,被占用或被系统保留(Windows WinNAT 段,报 EACCES)时自动回退随机端口并在 stderr 告警 |
| `FLOWDECK_NO_OPEN` | 设为 `1` 时不自动打开浏览器 |
| `FLOWDECK_OPEN_MODE` | 设为 `vscode` 时不自动打开浏览器——画布改由 VS Code 系扩展监听 `~/.flowdeck/last-session.json` 握手文件在 IDE 内打开(防双开;握手文件每次建会话都写,与本变量无关) |
| `FLOWDECK_TIMEOUT_MS` | 确认等待超时,默认 600000,设 `0` 禁用;超时按 cancelled 返回 |
| `FLOWDECK_WEB_DIST` | 覆盖画布静态文件目录(调试用) |

## 回滚

- 72 小时内可 `npm unpublish @flowdeck/mcp@<版本>`;超过时限用
  `npm deprecate @flowdeck/mcp@<版本> "<原因>"` 标记废弃并发 patch 版本。
- 版本回退:`git revert <提交>` 后走一遍构建与发布流程出新 patch,不原地重发同号。

## 别动

- `packages/mcp/web-dist/` 是 `prepare-publish.mjs` 的生成物,勿手改、勿手删后忘记重跑脚本
  (它不在 git 里,重跑脚本重建)。
- `@flowdeck/web` 是 private 包,不发布——它的产物经 web-dist 随 mcp 包分发。
