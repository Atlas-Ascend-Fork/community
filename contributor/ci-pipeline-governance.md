# CI 流水线门禁治理规范

本规范定义 CANN 社区仓库 CI 流水线（GitCode Action 门禁）触发使用的治理措施，由 PMC 依据《[项目管理委员会治理章程](../governance/pmc-governance.md)》制定，Infrastructure SIG 负责实施与维护。

---

## 1. 适用范围

适用于 `cann` 组织下所有启用统一 PR 门禁流水线（评论 `/compile` 触发）的仓库。

## 2. 门禁触发权限

### 2.1 默认权限模型

| 角色 | 触发权限 |
| --- | --- |
| PR 作者本人 | ✅ 可触发自己的 PR |
| 仓库 push 及以上权限成员 | ✅ 可触发任意 PR |
| 可信角色（生态维护者等） | ✅ 可触发（角色名含"维护者"） |
| read 权限用户 | ❌ 不可触发（非 PR 作者） |

### 2.2 触发者限制名单（CI_TRIGGER_BLOCKLIST）

当开发者**累计提交 PR 触发了过多 CI 资源，影响正常开发者使用**时，PMC 可对其采取限制门禁触发权限的治理措施。

**实施方式**：

- 仓库管理员在该仓配置流水线变量 `CI_TRIGGER_BLOCKLIST`（逗号分隔用户名列表，大小写不敏感）；
- 被限制者评论 `/compile` 时，流水线在 PreBuild 阶段即终止，并收到如下提示：

> ⛔ CI 门禁触发权限受限
>
> **xxx** 您好：由于您累计提交 PR 触发了过多 CI 资源，影响了正常开发者的 CI 使用，现已限制您的门禁触发权限。
>
> - 如有验证需要：可联系社区 committer 代为触发；
> - 如需解除限制：请在 [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) 提交 issue 说明情况与后续使用计划，经 [PMC](../CANN/PMC/README.md) 沟通评估后解除。

**限制边界**：

1. **仅限制触发者本人**：判定只针对触发者（actor），与 PR 作者无关。其他开发者（含社区 committer）仍可正常触发被限制者的 PR，流水线与门禁标签流转不受任何影响；
2. **不影响门禁终态**：被拒绝的触发不创建失败分析报告、不改动 PR 的 `ci-pipeline-*` 标签，门禁保留最近一次合法触发的终态；
3. **平台自动触发不受限**：cann-robot 等机器人账号的自动重触发不在限制范围内。

### 2.3 解除限制流程

1. 被限制者在 [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) 提交 issue，说明：
   - 触发行为的背景与原因；
   - 对 CI 资源使用情况的自查；
   - 后续规范使用的改进措施（如批量验证走夜间低峰、失败分支先本地自测再上 CI 等）；
2. PMC 评估（必要时 Infrastructure SIG 提供触发统计数据佐证）；
3. 评估通过后，仓库管理员将该用户名从 `CI_TRIGGER_BLOCKLIST` 移除，立即生效。

## 3. 触发使用规范（所有开发者）

为保障 CI 资源公平使用，全体开发者应遵守：

1. **同一分支失败根因未解决前，不重复触发**——先阅读机器人发布的《流水线失败分析报告》定位根因；
2. **连续失败超过 3 次的分支，先完成本地自测**再上 CI 验证；
3. **批量回归验证提前报备**——如需对多个分支做批量验证，请在 [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) 提交 issue 报备，并安排在夜间低峰执行；
4. **不利用 PR 作者豁免反复触发**自己的 PR 占用并发额度（各仓并发上限默认 15）。

## 4. 治理措施升级路径

对违反使用规范的行为，按以下路径渐进处理：

| 阶段 | 措施 | 实施方 |
| --- | --- | --- |
| 提示 | 机器人失败分析报告中给出根因与处置建议 | 自动 |
| 警示 | Infrastructure SIG 通过站内私信/评论发出警示（含监测数据） | Infrastructure SIG |
| 限制 | 配置 `CI_TRIGGER_BLOCKLIST` 限制触发权限（本规范 2.2 节） | 仓库管理员（PMC 决策） |
| 解除 | 按本规范 2.3 节流程评估解除 | PMC |

## 5. 相关文档

- [PMC 治理章程](../governance/pmc-governance.md)
- [PR 操作指南](pull_request_operation.md)
- 门禁技术实现：`cann/.gitcode` 仓 `actions/pre-pipeline`（含限制名单机制与权限校验）
- 相关 issue：[cann/infrastructure#534](https://gitcode.com/cann/infrastructure/issues/534)（权限拒绝不翻转门禁标签）
