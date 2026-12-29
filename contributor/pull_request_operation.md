# PR（Pull Request）操作指南
---

## 1. 🛠️ 准备开发环境

如果您希望参与具体项目贡献（如代码、文档等），首先需要准备 CANN 开发环境。请查阅您感兴趣的开源项目中的 `README.md` 文件，了解环境配置的具体要求。

## 2. 📝 了解开发注意事项

### 2.1 项目特定要求

CANN 社区不同的项目可能使用不同的编程语言、开发框架和编译环境。请在贡献前，仔细阅读对应项目的 `README.md` 文件，了解具体的编码规范和开发要求。

本章节提供基础规范供社区开发者参考：

| 类别  | 规范及要求 |
| --- | --- |
| 设计 | [安全设计指南](coding-standards/SecureDesign.md) |
| 编码 | [C++编程规范](coding-standards/C++%20Coding%20standards.md) |
| 编码 | [安全编码规范](coding-standards/SecureCoding.md)  |
| 编码 | [版权与许可证声明规范](copyright-license-declaration.md) |
| 编码 | [片段引用指导](third_party/snippet-reference-guideline.md) |
| 编译 | [安全编译选项](coding-standards/SecureCompile%28C%26C%2B%2B%29.md) |
| 文档 | [文档写作规范](docs/document_writing_specs.md) |

### 2.2 版权声明

在参与项目贡献前，请务必：

1. 仔细阅读项目根目录下的 `LICENSE` 文件，并确保您的所有贡献符合该许可证的要求；
2. 按类型与文件后缀遵守 [版权与许可证声明规范](copyright-license-declaration.md)。

#### 2.2.1 按仓库类型的要求（摘要）

| 仓库类型 | 仓级 LICENSE | 源码文件头 | 许可与版权人 |
|---|---|---|---|
| **发布类** | 必须（默认 CANN 2.0） | **必须**（源码类后缀） | **必须**规范的版权声明与许可 |
| **创新类** | 必须（**不强制** CANN 2.0；可选 Apache-2.0 / MIT / BSD 等 [OSI 批准许可](https://opensource.org/licenses)） | **建议** 源码类后缀声明，格式规范 | 须写清真实版权人与所选许可|
| **文档指南类** | 必须 | **不强制** | 仓级声明即可 |

源码类 / 非源码类后缀清单、构建脚本是否应当声明等细则，以总则为准，此处不重复罗列。

#### 2.2.2 声明模板

**对于 CANN Open Software License Agreement Version 2.0**
> **注意**： 以下模板中的\<yyyy\>、[name of copyright owner]需要更改为首次创建年份和贡献者信息（组织或者个人），

```text
Copyright (c) <yyyy> [name of copyright owner].
This program is free software, you can redistribute it and/or modify it under the terms and conditions of
CANN Open Software License Agreement Version 2.0 (the "License").
Please refer to the License for details. You may not use this file except in compliance with the License.
THIS SOFTWARE IS PROVIDED ON AN "AS IS" BASIS, WITHOUT WARRANTIES OF ANY KIND, EITHER EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR A PARTICULAR PURPOSE.
See LICENSE in the root of the software repository for the full text of the License.
```

**对于 Apache 2.0、MIT 等常见开源协议**

建议从官方渠道获取标准的版权声明头。你可以访问 [Open Source Initiative](https://opensource.org/licenses) 或该许可证的官方网站查询具体要求。
示例：

```text
Copyright (c) <yyyy> [name of copyright owner]
SPDX-License-Identifier: <SPDX-ID>
```

并确保根目录存在完整许可文本。更多示例见 [版权与许可证声明规范 5](copyright-license-declaration.md)。

**对于文档指南类**

按需为 `.md` 等文档逐文件添加版权头；保持仓级 `LICENSE` 正确即可。

#### 2.2.3 注意事项
- 对 `third_party` 上游代码批量替换为 CANN 头 —— **禁止**；应保留原声明并按三方件/片段引用规范处理。

## 3. 🔄 贡献提交流程

![贡献流程图](figures/contri-flow.png)

### 3.1 Fork 仓库
- 将目标仓库 Fork 到您的个人账户
- 克隆个人仓库到本地环境
- 在本地分支进行代码、文档等修改

### 3.2 本地验证
- 参考项目说明文档进行本地构建
- 确保代码符合贡献要求

### 3.3 提交 Pull Request
- 代码验证通过后，提交 PR 到目标项目；
- 参照[社区评论命令](https://gitcode.com/cann/infrastructure/blob/master/docs/robot/robot%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)触发门禁测试
- **遵循 PR 提交规范**：
  - **1 个 PR 解决 1 个问题**：提交前先搜索已有 Issue / PR 避免重复；PR 建议关联 Issue（如 `fixes #<issue号>`），按模板完整填写背景、改动、类型、测试与检查清单，不得留空模板；
  - **标题与提交信息**：建议采用 Conventional Commits 风格 `<type>(<scope>): <简要说明>`（如 `fix(ops-nn): 修复 xxx`）；合入前按仓库默认方式 squash 为单一有效提交；禁止保留无信息量提交；
  - **本地验证**：提交前按仓库 README / AGENTS.md / pre-commit / UT / ST 指引完成验证并在描述中给出结果，不把 CI 当调试工具；
  - **提交数量与 SIG 决策**：不设社区统一 PR 数量上限，是否限制单仓开启中 PR 数量/提交节奏由**各 SIG 内部决策**——先在 SIG 内评估并形成 SIG 决策纪要，再由 SIG 统一到 [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) 提交 issue 申请（附 SIG 决策纪要、仓库范围与拟执行规则），经 PMC / Infrastructure SIG 确认后由仓库管理员落地（示例见 [cann/infrastructure#680](https://gitcode.com/cann/infrastructure/issues/680) 中 AAL SIG 的规则）；
  - **防滥用**：禁止通过脚本 / AI Agent 批量创建重复、空泛或低信息量 Issue / PR，禁止反复触发 CI 占用资源（见[CI 流水线门禁治理规范](ci-pipeline-governance.md)）；
  - **AI 参与声明**：使用 AI 工具 / Agent 辅助编写须按 PR 模板如实披露并遵循 AI 声明合规检查，作者对提交内容负责；
  - **状态标签与处置**：`cann-cla/yes`、`ci-pipeline-passed`、`lgtm`、`approved`、`Accepted` 等标签不可由作者自行添加；重复 / 无效 / 超限 PR 可被直接关闭或 `/reject`，批量滥用按 CI 门禁治理规范限制权限。

> 注意：若涉及多人合作提交，详见下方扩展资源GitCode工作流详细说明5.2章节

### 3.4 代码审查
- **测试未通过**：根据门禁反馈修改代码
- **测试通过**：PR 将分配给 Committer 进行审查，您可以在PR评论区通过`@committer_gitcode_id`提醒 Committer 进行审查，然后及时关注审查意见并进行相应调整。
### 3.5 代码合入
- PR 审查通过后，代码将合入项目主线。

### 3.6 机器人回退 PR 的评审规则
当已合入的变更导致主干门禁持续失败或主干不可用时，可由机器人（cann-robot）发起回退 PR，撤销该变更。回退 PR 同时满足以下条件时，免于 `/lgtm` 和 `/approve` 人工评审，由机器人直接合入：
- 由机器人账号 cann-robot 创建，标题以“Revert”开头并注明被回退的 PR 编号；
- 内容仅包含对已合入提交的回退，不含其它修改（与 `git revert` 的结果一致）；
- 合入后在 PR 上保留"ci-confirm"标签，标明为机器人回退。

统计“已合入 PR 的有效评审覆盖率”时，这类 PR 单独归为“机器人回退”，不计入缺少评审记录的 PR。开发者自行发起的回退 PR（见 [GitCode 工作流详细说明](gitcode-workflow.md) 9.1 节）不属于此类，仍按 3.4 节完成评审后再合入。

### 📚 扩展资源

- [**版权与许可证声明规范**](copyright-license-declaration.md) - 版权与许可证声明总则
- [**GitCode 工作流详细说明**](gitcode-workflow.md) - 完整的代码贡献流程指南
- [**常见问题解答 (FAQs)**](https://gitcode.com/cann/infrastructure/tree/master/docs/FAQ) - 提交 PR 过程中遇到的问题解决方案

---
如您在贡献过程中遇到任何问题，欢迎通过社区渠道（ISSUE、邮件等）寻求帮助！
