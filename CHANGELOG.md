# Changelog

本项目基于 [WASD258-jpg/tsh-auto-brush](https://github.com/WASD258-jpg/tsh-auto-brush) `v2.3.0`（GPL-3.0-only）修改并继续以 `GPL-3.0-only` 协议发布。

## v2.3.2 (2026-12-18)

### 修复（并发、取消与状态一致性）
- **任务生命周期与真正可取消**：引入单调递增 `runId`、`AbortController` 与可取消 `sleep(ms, runId)`，全链路透传至 `loop`、`doOneRound`、`retryUntilAnswer`、`autoAdvance`、`findNextTarget`、`startAutoRun`、填充/提交及核心 `api*`/`httpPost` 请求。点击停止或重启时立即中断挂起的等待与在途 `fetch`/`GM_xmlhttpRequest`，禁止旧任务恢复执行后产生任何副作用；`stopRun(msg, runId)` 拒绝被过期旧任务误调用（`msg === null` 保留原状态提示）。
- **SPA 切章防数据错配**：将 `currentResp` 绑定至课程/章节路由快照 `currentRespKey`（`bizId|contentType|contentId`）。`syncObservedRoute()` 检测到 `contentId` 变化时立即清空旧缓存；`loadCurrentExercise()` 返回后二次核对路由，废弃在途过期响应；`fillByAnswerMap()`、`fillByAI()`、`submitAnswers()`、`retryUntilAnswer()` 与 `doOneRound()` 关键节点均校验路由归属，发现切章立即停止并提示。
- **可观测提交状态机**：新增 `submitAnswersDetailed()` 与 `waitForSubmitOutcome()`，点击 `Submit` 后轮询（最多 8s）区分 `confirmed`、`pending_confirm`、`failed` 与 `unknown`，不再将固定延迟视为成功。弹出二次确认框时立即停止等待用户手动处理；失败或结果未知时返回 `'wait'` 阻止离开未保存页面。`submitAnswers()` 仅在 `confirmed` 时返回 `true`。
- **单轮与连续执行双向互斥**：`#b6-start` 启动前同步检查 `starting || oneBusy`；`#b6-one` 在运行中拒绝启动，单轮执行中再次点击可直接取消当前任务，且 `finally` 仅在 `_activeRunId === runId` 时释放锁。
- **持久化运行状态写入所有权**：`setAutoRun(v, runId)` 在入口拒绝已取消的旧 `runId` 写入，防止 `stopRun()` 后旧任务在异步回调中复活 `tsh_auto_run`。
- **测试**：在 `test/auto-run.test.js` 新增 10 项回归测试（合计 265 项全绿），并调整 `test/issue2-fixes.test.js` 中 `waitForStableRender` 源码正则以兼容 `runId` 参数。

## v2.3.1 (2026-12-18)

### 新增与增强
- **无视目录完成度开关**：主面板新增「无视目录完成度（100% 也进入）」勾选框（默认开启，持久化于 `localStorage`），遍历时不再跳过 `progress = 100` 的目录，仍保留已答对题（`status === 1`）不覆盖。
- **错题未下发答案自动试错**：已作答章节中若存在答错/部分正确（`status = 2/3`）且尚未下发标准答案的客观题，在 `errorNumShow` 有效时自动走 `retryUntilAnswer()` 试错取答案并覆盖提交。
- **起始位置锚点 & SPA 路由感知**：
  - 从阅读器中间章节启动时记录起始 `catalogId` / `contentId`，只向后推进，不再跳回开头（支持父节点 `catalogId` 区间定位与纯 `contentId` 定位）。
  - 通过 Resource Timing（`performance.getEntriesByType('resource')`）捕获页面自身发出的最新 `/question/echo/content/{contentId}/answer`，解决阅读器内点击侧边栏切换章节时地址栏 `contentId` 不变的问题。
- **拖拽题占位试错支持**：新增 `buildDragPlaceholderRecord()`，支持 `matching_onetoonedrag`、`matching_onetomanydrag` 与 `matching_dragfillblank` 的试错占位与标准答案回填，并兼容 `standardAnswer` 字段。
- **权限与存储隔离**：将 `@grant none` 升级为 `GM_getValue`、`GM_setValue`、`GM_xmlhttpRequest` + `@connect *`，AI Key 与 GitHub Token 迁入隔离存储（自动迁移并清理旧 `localStorage`），第三方请求优先走 `GM_xmlhttpRequest` 绕过 CORS。

### 修复
- **隐藏旧章节 DOM 干扰**：新增 `isElementVisible()` 与 `getActivePreviewRoot()`，将 `getExerciseItems()`、`findSubmitButton()`、`findRetryButton()`、`ensureEditableState()` 限定在当前可见预览区内，解决 SPA 保留隐藏/0×0 旧题卡导致操作错页的问题。
- **组合题支持**：新增 `flattenLeafQuestions()` 与 `getQuestionCardPairs()`，修复 `hasUserAnswer()`、`fillByAnswerMap()`、`fillByAI()`、`submitAnswers()`、`retryUntilAnswer()`、`redoList` 与 `wrongNoAns` 对 `combined_basic` / `combined_read_comprehension` 子题的处理；修正跳过提示误把未适配题型统称为语音题的问题。
- **多行判断题（`judge_advanced`）**：新增 `findJudgeRowOptionGroups()` 修复 wrapper 与 `input` 重复计数及多类行容器识别，支持 `T`/`F` 与对象格式答案；修复 `ensureEditableState()` 在查看态（禁用单选 + `Retry` 按钮）下未点 `Retry` 的问题；`retryUntilAnswer()` 在查看态下改为先点 `Retry` 再提交，消除多余的首次服务端报错。
- **多选题（`choice_multiple`）**：新增异步 `applyMultipleAnswer()` 逐项等待 Vue 刷新 `v-model`，修复同步连点时只有最后一项生效的问题；按 `input.checked` / `.ant-checkbox-checked` 差量切换，兼容逗号/空格分隔字符串。
- **填空题与下拉题**：
  - `normalizeFillAnswer()` 对 `/`、`／`、`;`、`；` 备选答案只取第一项，同时保留 URL（含无协议头的 `www.xxx/...`、域名路径）及纯数字分数/日期，并识别纯文本 `"Answers will vary."`。
  - 修复空填空对象数组（`[{"idx":"...","answer":""}]`）被误判为已答、单空按 `|` 拆分及 `<input>` 兜底分支未格式化的问题。
  - 新增 `applyDropdownAnswer()`（等待弹层渲染、仅查可见弹层、去除 `NaN` 静默选第 0 项）。
- **翻页与自动推进**：
  - 自动刷课模式下 `doOneRound()` 不再额外调用 `clickPagination('next')`，消除与 `autoAdvance()` 的来回横跳。
  - `autoAdvance()` 跳过无法停留的跳转目标，对非习题项（`type !== 14`）直接调接口标记完成免整页刷新，`loadCurrentExercise()` 将 `code === 601` 视为无题页。
  - `doOneRound()` 改为显式返回 `'done' | 'wait' | 'stop'`，`loop()` 仅在 `'done'` 时推进；消除试错成功后的重复提交；每轮从最新 `currentResp` 重算叶子题；`autoAdvance()` 报错时正确调用 `stopRun()`；`resumeAutoRun()` 在旧站或跨课程时不强行拉回。
- **UI、网络与沙箱兼容**：
  - 移除 `PointerEvent`/`MouseEvent` 中的 `view: window`（修复油猴沙箱构造异常）；`fillInput()` 改用跨 realm 安全的原型查找。
  - 将 `#b6-reopen` 移出 `#b6-panel`，修复关闭面板后无法重新展开；为 `#b6-start`/`#b6-one`/`#b6-score` 补充重入锁与异常恢复。
  - `htmlToText()` 改用 `DOMParser`（避免 `innerHTML` 触发副作用）；`api()`/`refreshToken()` 补齐非 JSON 401/429 处理与单飞锁；`aiAnswerToValue()` 修复 `Answer: B` 误取 `A` 与中文标点匹配；`aiAsk()` 输出真实 HTTP 状态码；新增 `toSafeId()` 防止超界雪花 ID 精度丢失；`loadCoursePolicy()` 跳过教材路由；`clickPagination('prev')` 补位置兜底。
  - 更新 `expectAnswer()` 在 `status = 0/null` 时回退 `isSubjective()`；修复 `test/harness.js` `matches()` 逗号分组选择器与硬编码目录路径，补充回归测试。
