# Telecom SIG

## 概述

Telecom SIG 是在 CANN 社区下成立的首个面向电信运营商领域的算子库特别兴趣小组，由电信运营商集团及子公司、合作伙伴的算法与工程团队共同参与。

本 SIG 面向电信行业自研大模型与算法项目的昇腾适配需求，统一归集各类定制算子，组织社区化的开发、自测、评审与代码合入，形成可追溯、可复用的电信领域算子资产。

## 愿景与使命

### 愿景

建设昇腾生态中电信行业算子的核心策源地，让电信行业的各类算法在昇腾 NPU 上开箱即用、高效落地。

### 使命

攻克电信自研算子分散建设、重复适配的难题，通过社区共建共享沉淀高质量领域算子，降低电信算法向昇腾 NPU 迁移及持续演进的技术门槛。

## 工作目标

- 收敛分散在各项目与子公司仓库中的自研算子，建立统一的代码入口、开发模板与测试基线，改变缺乏统一沉淀通道的现状；
- 建立规范的算子自测、评审与质量看护机制，保障入库算子的功能精度与工程质量；
- 围绕通用业务、自研大模型、时序流量、信号处理、语音语义和网络运维等方向补齐电信领域专有算子，完善 CANN 行业算子生态；
- 作为 CANN 承接电信运营商体系算子的统一聚合层，归集并孵化旗下各类领域算子，与现有通用算子库及相关 SIG 互补协同、避免重复建设。

## 职责与范围

Telecom SIG 规划通过领域算子仓统一承载电信运营商体系的自研定制算子，并按业务场景持续扩展。

### 核心仓库

| 仓库 | 职责范围 |
| --- | --- |
| `telecom-ops-llm` | 承载电信运营商体系大模型与算法在昇腾 NPU 上使能所需的相关算子，覆盖大模型适配调优等方向 |

## 协作边界

- 本 SIG 聚焦电信运营商领域自研算法与模型在昇腾 NPU 上的算子开发、自测、评审、质量看护与社区沉淀；
- 底层算子、驱动、编译、运行时及基础系统能力依托 CANN 社区现有项目和相关 SIG；
- 本 SIG 与 CANN 社区现有通用算子库及其他领域 SIG 协同建设，侧重电信运营商领域定制算子，互补而非重复建设。

## 成员

### Maintainer 列表

- 高翔 [@gaoxiangkevin](https://gitcode.com/gaoxiangkevin), *gaox15@chinatelecom.cn*
- 方菲菲 [@qq_38727803](https://gitcode.com/qq_38727803), *fangff2@chinatelecom.cn*
- 杨现 [@yangxianpkyou](https://gitcode.com/yangxianpkyou), *yangxian@chinatelecom.cn*
- 林健树 [@linjianshu](https://gitcode.com/linjianshu), *linjs9@chinatelecom.cn*
- 韩佩聪 [@ai_hanpc](https://gitcode.com/ai_hanpc), *hanpc@chinatelecom.cn*
- 袁都佳 [@dodo10](https://gitcode.com/dodo10), *yuandujia1@huawei.com*

### Committer 列表

- 陈文望 [@weixin_43861914](https://gitcode.com/weixin_43861914), *chenww23@chinatelecom.cn*
- 周易衡 [@ZzhouY1](https://gitcode.com/ZzhouY1), *zhouyh84@chinatelecom.cn*
- 焦子昂 [@gcw_dssarZCO](https://gitcode.com/gcw_dssarZCO), *jiaozang@chinatelecom.cn*
- 王言麟 [@Aurorasadadad](https://gitcode.com/Aurorasadadad), *wangyl1111@chinatelecom.cn*
- 宰金乾 [@zaijq00](https://gitcode.com/zaijq00), *zaijq@chinatelecom.cn*
- 廖博文 [@l1271653627](https://gitcode.com/l1271653627), *liaobw@chinatelecom.cn*
- 黄义翔 [@huangyx83](https://gitcode.com/huangyx83), *huangyx83@chinatelecom.cn*
- 简晟 [@jianc59399](https://gitcode.com/jianc59399), *jianc@chinatelecom.cn*
- 甘健良 [@g_infra](https://gitcode.com/g_infra), *ganjl@chinatelecom.cn*
- 林奕康 [@yikangLin](https://gitcode.com/yikangLin), *linyk12@chinatelecom.cn*
- 任佳伟 [@gcw_MTfP8kBW](https://gitcode.com/gcw_MTfP8kBW), *renjw3@chinatelecom.cn*

## 社区运作

### 会议组织

- 公开会议频率：北京时间，月度例会，每月最后一周周四下午 15:00~16:00；
- [CANN 社区会议平台](https://meeting.osinfra.cn/cann/)
- 会议规范：会前一天截止申报议题，会后三天内归档会议纪要。

例会主要跟踪以下内容：

- SIG 仓库建设与技术路线；
- 算子开发、模型迁移、适配和合入进展；
- Issue 和 Pull Request 处理情况；
- 电信场景算子测试基线和评测规范建设；
- 社区贡献者及成员增补；
- 与 CANN 社区其他 SIG 的协同事项。

## 贡献指南

欢迎电信运营商集团及子公司、合作伙伴以及个人开发者参与 Telecom SIG 共建。

社区成员可以通过以下方式参与：

- 在相关仓库提交 Issue，反馈问题、需求或改进建议；
- 提交 Pull Request，贡献算子代码、文档和测试用例；
- 参与 SIG 技术讨论，共同完善算子规范、评审标准和项目规划；
- 贡献电信业务场景算子需求、测试基线和验证案例。

## 未来规划

### 第一阶段：基础搭建（0–3 月）

- 收集现有自研算法算子；
- 搭建开发模板与测试基线。

### 第二阶段：场景补齐与框架对接（3–6 月）

- 推进多场景算子补齐开发；
- 完成与主流框架的对接。

### 第三阶段：持续开发与集成（6–12 月）

- 推进自研算子持续开发与社区集成。

## License

SIG 所属仓库原则上采用 Apache License 2.0。所引用的上游模型、数据集及第三方组件遵循其各自许可证，并在对应仓库的 LICENSE 或 NOTICE 文件中进行说明。
