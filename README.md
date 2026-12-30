# Java Refactor Agent Kit

一套适用于 **Java 项目重构** 的双角色多 Agent 协作模板，解决以下痛点：
- **跨 Agent / 跨会话共享记忆**：以仓库内的 `AGENTS.md` + `.ai/` 作为唯一事实来源（Single Source of Truth），不再依赖单个 Agent 的私有记忆。
- **任意 Agent 角色互换**：使用 `Implementer`（施工方）与 `Reviewer`（验收方）双角色解耦，随时在 DSH、Claude Code、Cursor 等不同 Agent 间切换。
- **不懂业务也能高质量 Review**：强制“改前锁基线测试 + 改后行为等价性审查 + 反敷衍 Mock 红线 + JaCoCo 分支覆盖率补盲”。
- **周报不失忆**：基于 `git log` 与 `.ai/WORKLOG.md` 自动生成有据可查的周报。

---

## 目录结构

```text
.
├── AGENTS.md                  # 总规则（所有 Agent 共同遵守）
└── .ai/
    ├── CONTEXT.md             # 项目架构、命令、内部 Clean Code 规范路径
    ├── DECISIONS.md           # 重构决策、踩坑记录
    ├── WORKLOG.md             # 每日改动流水（周报数据源）
    └── skills/
        ├── baseline-test.md   # Skill 1：改前锁基线测试与接口快照
        ├── refactor-review.md # Skill 2：重构专项找茬式 Review
        └── weekly-report.md   # Skill 3：基于 Git 与日志生成周报
```

---

## 快速上手（放进真实 Java 项目后）

### 第一步：复制模板并自动初始化（对任意一个 Agent 说一次即可）

把下面这段话直接发给项目里的任意一个 Agent：

> 请把 `https://github.com/lnyeaaa/java-refactor-agent-kit` 里的 `AGENTS.md` 和 `.ai/` 复制到当前项目根目录，并将它们加入 `.git/info/exclude`（避免误提交到公司远端）。然后扫描当前 Java 项目的目录结构、`pom.xml`/`build.gradle`、配置文件、测试配置以及团队内部 Clean Code / Checkstyle 规范文档，自动补全 `AGENTS.md` 第 4 节和 `.ai/CONTEXT.md` 中的所有占位符。不要修改业务代码。

### 第二步：让不同 Agent 各自适配自己的 `.xxx` 配置文件（每个 Agent 发一次）

不同 Agent 识别的配置文件路径不同（如 Claude Code 用 `CLAUDE.md` / `.claude/skills/`，Cursor 用 `.cursor/rules/`，其他 Agent 用 `.agents/skills/` 等）。**为了避免规则分裂，不要复制正文，而是让每个 Agent 创建指向 `AGENTS.md` 和 `.ai/` 的极简入口指针**：

> 请阅读根目录的 `AGENTS.md` 和 `.ai/` 目录。现在请你根据你自身工具的原生配置规范（如 `CLAUDE.md` / `.claude/skills/` / `.cursor/rules/` / `.agents/skills/` 等），为你自己创建极简入口文件或软链接，统一指向 `AGENTS.md` 和 `.ai/skills/` 下的 3 个 Skill：
> 1. 不要复制正文内容，只做引用/指针，保持 `AGENTS.md` 和 `.ai/` 为唯一事实来源；
> 2. 把新生成的本地入口文件也一并加入 `.git/info/exclude`。

---

## 日常使用指令

- **改前锁基线（推荐由验收方执行）**：
  `按 AGENTS.md 扮演 Reviewer，执行 .ai/skills/baseline-test.md，为 <目标模块/类> 补齐基线测试`
- **执行重构（施工方）**：
  `按 AGENTS.md 扮演 Implementer，完成 <具体重构目标>`
- **代码审查（验收方）**：
  `按 AGENTS.md 扮演 Reviewer，执行 .ai/skills/refactor-review.md 审查当前变更`
- **生成周报（任意 Agent）**：
  `按 AGENTS.md 扮演 Reviewer，执行 .ai/skills/weekly-report.md 生成本周周报`
