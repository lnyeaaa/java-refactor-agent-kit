# Skill: 重构前基线测试与端到端锁行为（baseline-test）

## 目标
在修改旧代码之前，把旧代码的真实外部行为用自动化测试锁死，避免因不熟悉历史业务而引入隐性回归。

## 执行步骤
1. **梳理旧代码分支**：通读目标类/接口，列出所有条件分支（`if/else`、`switch`、`try/catch`、空值判断、边界值、魔法数字和历史兼容逻辑）。
2. **编写低 Mock 的基线/集成测试**：
   - 优先编写切片或端到端集成测试（如 `@SpringBootTest` + `MockMvc` / `WebTestClient` + H2 或 Testcontainers）；
   - **严禁 Mock 被测模块自身的内部方法，严禁把核心 Service/DAO 全部 Mock 掉**；
   - 仅允许 Mock 外部第三方不可控接口（支付、短信、外部 HTTP/RPC）。
3. **接口快照断言（如适用）**：针对 HTTP/RPC 接口，覆盖典型成功、边界输入、异常错误码场景，精确断言返回体字段与数据库落库状态。
4. **覆盖率查漏**：运行测试确保 100% 通过，生成 JaCoCo 报告，重点检查 **Branch Coverage（分支覆盖率）**，针对未覆盖的分支补齐用例。
5. **锁定基线**：输出本次覆盖的场景清单，并建议单独提交 commit：`test: add baseline tests for <模块>`。
