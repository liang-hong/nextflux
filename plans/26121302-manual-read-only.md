# Nextflux 只手动标已读：现状与改造方案

一句话结论：打开条目自动已读是 4 处硬编码、没有开关；现加默认 true 的 `markAsReadOnOpen`，4 处调用收敛到一个入口，并在「设置 → 通用 → 文章列表」分组末尾提供开关，关掉后就只剩 `m` 键/按钮手动标记。**已实现并实测**。

## 现状（改造前，代码核实）

| 项 | 现状 | 位置 |
|---|---|---|
| 点卡片打开即已读 | 无条件调用 `handleMarkStatus` | `src/components/ArticleList/components/ArticleCard.jsx:91` |
| 快捷键 j/k 打开即已读 | 无条件 | `src/hooks/useHotkeys.js:61` |
| 阅读器 上/下一篇 | 无条件 | `src/components/ArticleView/components/ActionButtons.jsx:38` |
| 搜索结果打开 | 无条件 | `src/components/Search/SearchModal.jsx:96` |
| 直接访问 /article/:id 或刷新 | 不会标记已读 | `ArticleView.jsx` 无状态写入 |
| 手动标记入口 | `m` 键、状态按钮、右键菜单、全部已读 | `src/handlers/articleHandlers.js` |
| 滚动已读 | 已有开关 `markAsReadOnScroll`，默认 false | `src/domain/preferences/settingsDefaults.js` |
| 设置持久化 | `persistentAtom("settings")`，只存 defaults 中的 key，缺失取默认 | `src/stores/settingsStore.js` |
| 备份校验 | 布尔走 typeof，枚举/数值走 choices/ranges 白名单 | `src/domain/preferences/settingsBackup.js` |

## 改动（已落地）

1. `settingsDefaults.js` 加 `markAsReadOnOpen: true`。
2. `src/handlers/articleHandlers.js` 加统一入口 `markOpenedArticleAsRead(article)`：`status === "read"` 或开关关闭时直接 return，否则走 `handleMarkStatus`。
3. 4 个调用点（卡片、`j`/`k`、上/下一篇、搜索结果）改为调用该入口，删掉各自重复的 `if (status !== "read")`。
4. `src/components/Settings/General.jsx`：`ItemWrapper`「文章列表」分组末尾、紧跟「滚动时标记为已读」加 `SwitchItem`（`settingName="markAsReadOnOpen"`，红色 `CircleCheck` 图标），数据流 `SwitchItem → updateSettings → settingsState → useStore`。
5. 四份 locale 加 `settings.general.markAsReadOnOpen` / `...Description`（zh：打开文章时标记为已读 / 关闭后仅在手动点已读时改变状态）。

不受影响：`m` 键、状态按钮、右键菜单、全部已读、滚动已读、直接 URL 访问。

## 取舍

| 点 | 说明 |
|---|---|
| 默认值 | true 保持今天的行为；想开箱即「只手动已读」就把默认值改 false |
| DB 迁移 | 无：纯设置项 + 调用点收敛，不动 schema 与查询 |
| 兼容性 | 新 key 缺失时 decode 取默认；backup 布尔按 typeof 校验，无需改白名单，旧备份可导入 |

## 验收结果

- `npm run lint`：通过（exit 0）。
- `npm test`：119 个测试，118 通过，1 失败——`test/services/feedBackup.test.js` 因本机 Node 缺 `node:module` 的 `registerHooks` 导出而在 import 阶段失败，`git stash` 后在未改动代码上同样失败，与本次无关。
- `npm run build`：通过（exit 0）；`dist` 已重建，`:8081` 首页主包由 `index-Cc26IdY9.js` 变为 `index-2kPMsjMS.js`，其中 `markAsReadOnOpen` 命中 2 处，`sw.js` revision 已更新。
- 浏览器实测（`:8081` 新构建）：开关出现在「设置 → 通用 → 文章列表」末尾，默认开启。
- 关闭后实测：打开文章不再自动标记已读；手动点击状态按钮、`m` 快捷键、右键菜单、全部已读四种方式标记已读均有效。
- 暂未测试：滚动已读（`markAsReadOnScroll` 默认关闭）与直接访问 `/article/:id`，两者使用频率很低。

## 部署

| 操作 | 说明 |
|---|---|
| 构建 | 改完源码需 `cd /home/ub20tg/nextflux && npm run build` |
| 生效 | `serve` 每次请求读磁盘，无需重启；无 `Restart=` 触发也可 |
| 客户端 | 普通刷新即可；PWA 需关闭所有窗口重开两次，或 DevTools → Application → Service Workers → Unregister |
| 回滚 | 旧产物在 `/home/ub20tg/dsh-workspace/backup/nextflux-dist-26121302` |
| 备份 dist | `dist` 在 `.gitignore`，重建不产生提交 |
