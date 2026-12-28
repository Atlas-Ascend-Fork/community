# OS for CANN SIG

## 概述

OS for CANN SIG（`os-for-cann`）是 CANN 社区面向多操作系统适配与集成的特别兴趣小组，联合操作系统社区与厂商，以开放共建的方式推动 CANN 与操作系统生态协同发展，促进 CANN 生态向通用、易用、可扩展的方向持续演进。

本 SIG 以「操作系统 × CANN 及配套驱动 × 推理引擎」的组合为单位开展兼容性验证与协同优化，面向标准服务器版、同源衍生形态、不可变操作系统与裁剪操作系统四类形态，推进 CANN 及配套驱动（Ascend HDK）在 openEuler、Ubuntu 等操作系统发行版中的原生集成、适配验证与持续维护，沉淀配套矩阵、形态配置、适配基线与测试用例等公共资产。

## 工作目标（Goals）

- **推进操作系统原生集成与规范建设**：面向多种操作系统开展 CANN 的适配、集成与维护，以 openEuler、Ubuntu 等操作系统发行版为首批落地实践，联合社区成员推进 CANN 在发行版中的原生集成，发布支持的产品型号及兼容性清单，形成可复用的适配流程及打包、升级、回滚等规范；
- **构建多操作系统伙伴共同参与的协作机制**：欢迎各操作系统社区及厂商参与，共同开展技术方案设计、适配开发、测试验证与持续维护，推动相关成果与规范共建共享；
- **提供面向不同场景的组合方案**：围绕「操作系统 × CANN 及配套驱动 × 推理引擎」开展兼容性验证与协同优化，提供适用于不同业务场景的多样化组合方案；
- **维护统一的多操作系统配套矩阵与适配基线**：按「半月更新验证、季度认证、事件驱动」的节奏跟踪版本演进，保证组合状态可查、可审计；
- **维护 SIG 相关仓库、成员信息、会议入口与邮件列表等社区协作资源**。

## 工作愿景（Vision）

面向多操作系统场景，建设开放、易用、可复用的 CANN 适配与集成生态；使能操作系统社区、发行版厂商与开发者基于 CANN 及其配套驱动完成适配验证、认证登记与持续维护，填补通用 AI 算力栈与操作系统发行版之间的衔接空白，降低多操作系统场景下的部署与维护成本。

## 职责与范围

本 SIG 的适配方法由适配对象、适配维度与适配流程三个要素构成。

### 适配对象：四类形态

| 形态 | 典型对象 | 基线落地方式 | 认证单位 |
| :-- | :-- | :-- | :-- |
| 标准服务器版 | openEuler 24.03 LTS SP4、22.03 LTS SP4 等官方 LTS | 运行时安装驱动与 CANN 软件包 | 操作系统 SP 与内核范围 |
| 同源衍生形态 | openEuler 云计算版、嵌入式版、边缘版 | 继承上游基线，补充差异清单 | 上游组合加差异项 |
| 不可变操作系统 | KubeOS | 在构建期将驱动与 CANN 集成进镜像 | 操作系统镜像版本 |
| 裁剪操作系统 | 边缘推理设备、专用一体机 | 基线清单加裁剪工具生成最小根文件系统 | 裁剪产物与基线版本 |

### 适配维度：四个层次

| 层级 | 内容 | 对操作系统的要求 | 适配动作 |
| :-- | :-- | :-- | :-- |
| L1 内核与驱动层 | Ascend HDK 内核模块、固件 | 内核 ABI、内核头文件、设备节点 | 声明内核兼容范围（kernel_range），执行多内核编译验证与模块加载测试 |
| L2 系统层 | glibc、Python、systemd、SELinux | 版本基线、安全策略、系统参数 | 输出依赖清单，完成安全策略、udev 与 sysctl 基线 |
| L3 容器层 | CANN 镜像、device plugin | 容器运行时、设备直通 | 适配镜像基底，明确挂载清单与 K8s device plugin 配置 |
| L4 工具层 | npu-smi、hccn_tool、dcmi | 包管理与权限 | 确定安装方式，配置用户组（HwHiAiUser），保证诊断工具可用 |

### 适配流程：五个步骤

1. **环境与配套确认**：依据《CANN 版本配套说明书》与配套矩阵，确认目标组合存在且状态可用；
2. **基线落地**：按形态选择落地方式——标准服务器版运行时装包；不可变操作系统构建期集成；裁剪操作系统经基线清单加裁剪工具生成；同源衍生形态继承上游基线并补充差异；
3. **用例验证**：执行 smoke、compute、collective、training、regression 五类用例；
4. **认证登记**：验证通过后登记矩阵（状态置 `certified`），提交形态配置与基线；
5. **回流与维护**：经双 issue 呼应同步结果，按半月更新验证与季度认证批次滚动维护。

### 规划目录结构

| 子目录 | 职责范围 |
| :-- | :-- |
| `os/<操作系统>/matrix.yaml` | 该操作系统的配套记录，含 CANN、驱动、内核范围、形态、来源字段 |
| `os/<操作系统>/profiles/` | 该操作系统各形态的配置，记录构建参数、驱动集成方式、挂载与内核要求 |
| `os/<操作系统>/baseline.yaml` | 该操作系统相对通用基线的覆盖项 |
| `os/<操作系统>/notes/` | 差异说明、已知问题与认证记录 |
| `baselines/common/` | 通用适配基线，作为裁剪工具与镜像构建的直接输入 |
| `tests/` | 开源测试用例：smoke、compute、collective、training、regression |
| `ci/` | 流水线模板与结果上报格式 |
| `matrix/` | 汇总矩阵（持续集成生成）与 schema |
| `docs/` | 分层适配、各形态适配、裁剪指南、issue 模板说明 |
| `issues/` | 双 issue 模板：操作系统侧报告模板与 CANN 侧跟踪模板 |

**矩阵分散编辑、集中汇总**：各操作系统目录下的矩阵文件为编辑入口；顶层汇总矩阵由持续集成生成，仅用于查询与渲染。

## 协作边界

- 本 SIG 只做 CANN 与操作系统的适配与集成，**不将第三方操作系统代码引入 CANN 仓库**；
- 驱动与固件二进制不入仓，仓库仅提供官方获取入口与 SHA256 校验值，由使用方自行获取；
- 底层算子、驱动、编译、运行时等能力依托 CANN 社区现有项目与相关 SIG；
- 操作系统侧的适配与缺陷由其社区维护者负责，CANN 侧测试用例与持续集成按双方分工承担；
- 社区协作采用双 issue 呼应机制：CANN 侧跟踪 issue 与操作系统社区缺陷 issue 双向链接、状态对账，矩阵记录作为数据落点。

## 成员

### Maintainer 列表

- 王磊 [@ut002958](https://gitcode.com/ut002958), *[wangleic@uniontech.com](mailto:wangleic@uniontech.com)*
- 赵家麒 [@zxstty](https://gitcode.com/zxstty), *[zhaojiaqi18@huawei.com](mailto:zhaojiaqi18@huawei.com)*
- 万冬东 [@wandongdong](https://gitcode.com/wandongdong), *[wandongdong1@huawei.com](mailto:wandongdong1@huawei.com)*
- 江朝君 [@jcj314](https://gitcode.com/jcj314), *[jiangchaojun42@huawei.com](mailto:jiangchaojun42@huawei.com)*

### Committer 列表

- 徐宇琦 [@yuqixu](https://gitcode.com/yuqixu), *[xuyuqi8@huawei.com](mailto:xuyuqi8@huawei.com)*
- 孟昭慧 [@meng_zhaohui](https://gitcode.com/meng_zhaohui), *[mengzhaohui3@huawei.com](mailto:mengzhaohui3@huawei.com)*
- 鄢明 [@zqw_yanming](https://gitcode.com/zqw_yanming), *[yanming8@huawei.com](mailto:yanming8@huawei.com)*
- 任紫东 [@deepin1](https://gitcode.com/deepin1), *[renzidong@uniontech.com](mailto:renzidong@uniontech.com)*
- 相元红 [@xiangyuanhong08](https://gitcode.com/xiangyuanhong08), *[xiangyuanhong@uniontech.com](mailto:xiangyuanhong@uniontech.com)*
- 季宗耀 [@orangeji11](https://gitcode.com/orangeji11), *[jizongyao@uniontech.com](mailto:jizongyao@uniontech.com)*
- 田利军 [@ljtian](https://gitcode.com/ljtian), *[tianlijun@uniontech.com](mailto:tianlijun@uniontech.com)*
- 王周飞 [@wangzhoufei](https://gitcode.com/wangzhoufei), *[wangzhoufei@uniontech.com](mailto:wangzhoufei@uniontech.com)*

## 仓库清单

- 统一代码仓：[os-for-cann](https://gitcode.com/cann/os-for-cann)。

## 社区运作

### 会议组织

- 会议白板：[OS for CANN SIG 会议白板](https://etherpad-cann.meeting.osinfra.cn/p/sig-os-for-cann)
- 公开会议频率：北京时间，每两周一次线上例会，具体时间以会议白板通知为准
- [CANN 社区会议平台](https://meeting.osinfra.cn/cann/)

### 邮件列表

- 计划邮件列表：[os-for-cann@cann.osinfra.cn](mailto:os-for-cann@cann.osinfra.cn)

邮件列表申请完成后，将在本页面补充正式订阅说明。

## 贡献指南

欢迎操作系统社区、发行版厂商、高校、科研机构和个人开发者参与 OS for CANN SIG 共建。

社区成员可以通过以下方式参与：

- 在相关仓库提交 Issue，反馈适配问题、需求或改进建议；
- 提交 Pull Request，贡献配套矩阵、形态配置、适配基线、测试用例和文档；
- 参与 SIG 例会，讨论适配方案、验证计划与项目进展；
- 贡献多操作系统适配经验、认证记录与技术文档；
- 参与操作系统社区 issue 的双向跟踪与状态对账。

## 未来规划

OS for CANN SIG 以 openEuler、Ubuntu 等操作系统发行版为首批落地实践，按「半月更新验证、季度认证、事件驱动」的节奏推进适配工作。

### 首批适配落地

- 完成统一代码仓 `os-for-cann` 的目录框架与配套矩阵 schema 建设；
- 完成 openEuler 标准服务器版的适配基线、形态配置与认证登记；
- 启动 Ubuntu 等操作系统的适配评估与基线梳理。

### 多形态扩展

- 开展同源衍生形态（云计算版、嵌入式版、边缘版）的差异清单与增量验证；
- 开展不可变操作系统（KubeOS）镜像级适配与可回滚性验证；
- 开展裁剪操作系统的基线清单与裁剪工具对接。

### 协作机制建设

- 建立与操作系统社区的双 issue 呼应机制与状态对账流程；
- 建立半月更新验证与季度认证批次的例行节奏；
- 定期向 TSC 汇报 SIG 建设进展。

## License

SIG 仓库采用 Apache License 2.0 开源
