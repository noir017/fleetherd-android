# TODO

- [ ] **改正注入脚本的 DOM 选择器**（P2）：`WebBridgeScript.kt` 里的选择器有不少已经对不上 web UI：
  - `#files-win`、`#git-win`、`#skills-win` 在 web UI 里从来没有过。
  - `#chat-head` 也不存在，web UI 里是 `#chat-header`。
  - `#app.sb-open` / `.sched-open` 现在只剩残留 CSS，页面脚本已经不再设置。
  - `#bar` 仍然存在，保留。

  做法：由网关页面实现 `window.__fleetherdBack` 并上报主题色（主仓库补实现和文档），壳不再猜 DOM。出处：2026-12-12 项目盘点
- [ ] **真机验证返回键和状态栏**（P2）：`WebBridgeScript.kt:142` 把任何 `[aria-expanded="true"]` 都当作打开着的菜单，而 web UI 话题组展开时折叠行的这个属性就是 true（主仓库 `features/topics/row-render.ts:123`）。这样返回键可能被吞掉，只发出一个 Escape。同时确认两件事：抽屉和面板能不能靠 popstate 关掉，状态栏配色对不对。出处：2026-12-12 项目盘点
- [ ] **推送通知**（P2）：按 README Roadmap Phase 3 接入 UnifiedPush 或 FCM，点通知打开 `/?t=<topic>`。网关这边已经支持 `?t=`（主仓库 `client/main.ts:2351`）。出处：README.md:53-55
- [ ] **关闭自动备份**（P2）：`AndroidManifest.xml:10` 的 `allowBackup="true"` 改成 false，或者用备份规则排除 WebView 数据（里面有登录 cookie）。出处：2026-12-12 项目盘点
- [ ] **还要不要全局允许明文**（P2，需你定）：`network_security_config.xml:4` 全局放开了明文流量，`:3` 的注释说明这是有意给局域网实例留的。这个配置是静态的，没法只对用户后来添加的 http 实例放开，所以只能整体决定保留还是关掉。出处：2026-12-12 项目盘点
