# Skill: 基于仓库事实生成周报（weekly-report）

## 目标
彻底避免跨会话/跨 Agent 记忆缺失，严格基于 Git 提交记录和共享工作日志生成准确、有业务价值的周报。

## 执行步骤
1. **拉取客观代码事实**：执行命令获取近 7 天实际变更：
   ```bash
   git log --since="7 days ago" --stat --no-merges
   ```
2. **读取共享记忆**：阅读 `.ai/WORKLOG.md` 和 `.ai/DECISIONS.md` 中近 7 天的记录。
3. **交叉核对**：以 `git log` 为事实底线，用 `WORKLOG.md` 和 `DECISIONS.md` 补全业务背景、重构原因和风险决策；如果发现有 commit 未记录在 `WORKLOG.md`，结合 commit message 和 diff 摘要补齐。
4. **输出结构化周报**：
   - **本周完成**：按模块/主题归类，写清楚“解决了什么问题/带来了什么改进”，不要只堆砌文件名；
   - **质量保障与关键决策**：本周补齐的基线测试/E2E 验证、解决的高危风险与架构决策；
   - **遗留风险与下周计划**：来自 `WORKLOG.md` 的待办项与下阶段重构目标。
