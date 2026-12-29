# cannbot-corpus 仓开源测试报告

## 1. 概述

本报告为 cannbot-corpus 仓开源测试报告。测试覆盖仓库内基础语料采集工程（`basic_corpus`）与算子合成工程（`synthetic_corpus`）两大核心模块的单元测试（UT）、离线工作流系统测试（ST）、原生 NeMo Gym 与 `bubblewrap` 沙箱运行时测试、安全与可靠性验证以及文档与开源合规校验，已纳入范围的特性测试覆盖率为 100%。

本仓定位于昇腾 CANN 生态大模型训练语料生产与算子数据合成工程框架，承载语料采集脚本、算子合成工作流、质量审计与标准化训练数据导出代码，不承载大规模训练语料本体或模型权重。

### 新增特性清单

| 序号 | 特性名称 | 特性描述 |
| --- | --- | --- |
| 1 | 昇腾官方文档采集 | 基于 ETag 校验、HTTP Range 断点续传、目录原子替换与崩溃回滚拉取官方文档并统计 Token |
| 2 | CANN 开源代码仓采集 | 基于 GitCode API 拉取组织仓清单，支持增量 clone/pull、仓库表维护与分仓 Token 统计 |
| 3 | Issue-PR 关联语料采集 | SQLite 增量配对与去重、PR 讨论串与 hunk 上下文组装、Unified Diff 解析与 JSONL 批量导出 |
| 4 | 四阶段采集流水线编排 | 集成环境准备、多源采集、Token 统计表渲染与数据仓自动提交/PR 发布 |
| 5 | 算子合成 DAG 工作流引擎 | 支持 `script`/`llm`/`agent` 节点编排、并行分支、`foreach` 展开、冻结源码与断点恢复 |
| 6 | 三大 AscendC 合成任务 | 覆盖 `trajectory_910c`（轨迹采集）、`refinement_910c`（Debug/Optimization 改进）与 `trajectory_kernel_relay`（多角色接力） |
| 7 | 受控沙箱与证据归档导出 | 集成 NVIDIA NeMo Gym 与 `bubblewrap` 沙箱隔离、原始证据归档校验、长轨迹切分与训练 JSONL 导出 |

### 测试活动

本次测试活动包括：全仓 Python 单元测试（UT）、跨模块离线端到端系统测试（ST）、原生 NeMo Gym 与 `bubblewrap` 沙箱隔离运行时测试、安全与可靠性专项验证、Python/OS 兼容性验证以及文档与开源合规门禁检查。

## 2. 版本测试信息

**硬件和版本要求**

| 项 | 说明 |
| --- | --- |
| 硬件平台 | ARM64（aarch64）服务器，HiSilicon CPU（4 Sockets × 80 Cores，320 vCPUs），内存 2.0 TiB，Ascend 910 NPU（`npu-smi 25.5.1`） |
| 宿主机操作系统 | Huawei Cloud EulerOS 2.0（aarch64），Linux Kernel `5.10.0` |
| 验证容器与 CANN 版本 | Ubuntu 22.04.5 LTS（aarch64）容器，`Ascend-cann-toolkit 9.2.0`（宿主机 `Ascend-cann-toolkit 8.5.1`） |
| 运行时与沙箱组件 | Python `3.13.14`（同时覆盖 Python `3.11.3` 离线控制端验证）、`bubblewrap 0.11.1`、`nemo_gym 0.7.0rc0` |
| 测试框架与核心依赖 | `pytest 9.2.0`、`pluggy 1.7.0`、`pydantic 2.13.4`、`PyYAML 6.0.2`、`httpx 0.28.1`、`jsonschema 4.25.1`、`requests 2.32.5`、`openpyxl 3.1.5` |
| 被测包与基线 | `cannbot-corpus 0.1.0`（含 `npu-data-pipeline 0.3.0` / `npu-data-gym 0.3.0`），`master`（`daab17a`）+ PR #7 |
| 测试日期 | 2026-12-15 |

测试源码仓：https://gitcode.com/cann/cannbot-corpus

## 3. 测试结论

cannbot-corpus 完成开源测试，在 Ascend ARM64 Linux + CANN 9.2.0 容器环境中全量执行 **28 个测试文件、171 条自动化测试用例**（UT 148 条 + ST 23 条，含原生 Gym 与 `bubblewrap` 沙箱运行时用例），**171 条全部通过，0 失败、0 跳过，通过率 100%**（总耗时 `50.78 s`）；CI 静态检查、开源成分分析（SCA）与防投毒扫描全部通过。整体质量良好，满足社区开源出口质量标准。**建议开源发布。**

| 评估维度 | 评估结果 |
| --- | --- |
| 自动化测试用例总数 | 171 条（UT 148 条 + ST 23 条，覆盖 28 个测试文件） |
| 测试执行通过率 | 100%（171 通过 / 0 失败 / 0 跳过） |
| 沙箱隔离一致性校验 | 通过（`prepare_bwrap.py` 实测 `sandbox_conformance: true`） |
| 门禁与合规检查 | 通过（`PreBuild`、`Antipoison`、`CodeCheck`、`CodeCheck_style`、`CodeCheck_precommit`、`SCA` 全绿） |
| 测试结论 | 通过 |

## 4. 特性质量评估

| 序号 | 特性 | 测试结论 | UT | 离线 ST | 运行时 ST | DFX / 合规 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 昇腾官方文档采集 | 通过 | Pass | Pass | — | Pass |
| 2 | CANN 开源代码仓采集 | 通过 | Pass | Pass | — | Pass |
| 3 | Issue-PR 关联语料采集 | 通过 | Pass | Pass | — | Pass |
| 4 | 四阶段采集流水线编排 | 通过 | Pass | Pass | — | Pass |
| 5 | 算子合成 DAG 工作流引擎 | 通过 | Pass | Pass | Pass | Pass |
| 6 | 三大 AscendC 合成任务 | 通过 | Pass | Pass | Pass | Pass |
| 7 | 受控沙箱与证据归档导出 | 通过 | Pass | Pass | Pass | Pass |

## 5. 测试用例与结果

### 5.1 单元测试（UT，148 用例）

| 序号 | 测试套件 | 覆盖文件与测试内容 | 用例数 | 通过 | 跳过 | 失败 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 1 | `tests/ut/basic_corpus/`（API 与配置） | `test_api_client.py`、`test_config.py`：Token 轮换、分页参数、401/404/429/5xx 异常分级与退避重试、环境变量与路径加载 | 27 | 27 | 0 | 0 |
| 2 | `tests/ut/basic_corpus/`（文档与代码仓采集） | `test_collect_documents.py`、`test_collect_code.py`：崩溃回滚、目录原子替换、HTTP Range 断点续传、Tar 解压、仓库表迁移与 Token 汇总 | 21 | 21 | 0 | 0 |
| 3 | `tests/ut/basic_corpus/`（Issue-PR 采集与解析） | `test_issue_pr_db.py`、`test_assemble.py`、`test_discussions.py`、`test_local_git.py`、`test_parser.py`：SQLite 去重与 429 补查、批次清理、评论线程与 hunk 锚点、MR 引用与 Unified Diff 解析 | 63 | 63 | 0 | 0 |
| 4 | `tests/ut/basic_corpus/`（统计与编排） | `test_stats.py`、`test_runner.py`：扩展名与无扩展名白名单匹配、编码回退、多线程扫描、统计表渲染、状态流转与自动 PR 判定 | 32 | 32 | 0 | 0 |
| 5 | `tests/ut/synthetic_corpus/`（算子合成组件） | `test_evaluation_report.py`、`test_refinement_910c.py`、`test_training_processing.py`：评测报告证据分离与 RL Broker 重试、Debug/Optimization 策略隔离与单轮投影、长轨迹安全切分与 loss mask | 5 | 5 | 0 | 0 |

### 5.2 离线系统测试（ST，16 用例）

| 序号 | 测试套件 | 覆盖文件与测试内容 | 用例数 | 通过 | 跳过 | 失败 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 6 | `tests/st/basic_corpus/`（端到端采集流水线） | `test_pipeline_e2e.py`：文档解压→原子替换→Token 扫描落盘闭环；Issue-PR 入库→批次导出→统计表渲染→`step_mark_processed` 状态切换闭环 | 2 | 2 | 0 | 0 |
| 7 | `tests/st/synthetic_corpus/`（公共框架与鉴权） | `test_pipeline.py`、`test_shared_task_workflows.py`、`test_archive.py`、`test_agent_tools.py`、`test_llm_execution.py`、`test_cannbot_auth.py`：DAG 并行/重试/恢复、不可变发布保护、证据归档复用、工具依赖隔离、LLM 多样本采样与网关凭据交换 | 8 | 8 | 0 | 0 |
| 8 | `tests/st/synthetic_corpus/`（三大任务工作流） | `test_trajectory.py`、`test_refinement_debug_pipeline.py`、`test_relay.py`：轨迹评测失败恢复与晚到回执保护、Debug 契约可移植性与题包发布、Kernel Relay 交接持久化与多轮优化恢复 | 6 | 6 | 0 | 0 |

### 5.3 原生运行时系统测试（ST runtime，7 用例）

| 序号 | 测试用例 | 测试内容 | 用例数 | 通过 | 跳过 | 失败 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 9 | `test_native_gym.py` | NeMo Gym Chat 后端工具往返与输出上限、原生环境领域报告保留、在线任务准备与资源会话 Cookie/清理 | 4 | 4 | 0 | 0 |
| 10 | `test_native_claude.py` | Claude 会话路由同激活重放、拒绝宿主机回退与关闭保护 | 1 | 1 | 0 | 0 |
| 11 | `test_relay_runtime.py` | Kernel Relay 多角色工作区隔离、验收与私有历史关闭 | 1 | 1 | 0 | 0 |
| 12 | `test_smoke_harness_bwrap.py` | 真实 `bubblewrap` 沙箱与原生 Gym/Harness 单样本完整采集、归档与回放验证（配合 `prepare_bwrap.py` 隔离校验） | 1 | 1 | 0 | 0 |

## 6. DFX 专项质量评估

### 6.1 安全测试

| 序号 | 安全测试项 | 测试内容 | 结果 |
| --- | --- | --- | --- |
| 1 | 沙箱隔离一致性 | `prepare_bwrap.py` 实测输入只读、工作区可写、宿主机私有路径及 `/proc/1/root` 不可见、默认阻断外网且仅放行白名单本地转发端口（`sandbox_conformance: true`） | PASS |
| 2 | 凭据与敏感信息保护 | `test_cannbot_auth.py` 验证文件凭据不写入 `runtime.json` 且仅对模型服务注入；全仓无硬编码 Token/密钥及个人路径 | PASS |
| 3 | 开源安全与静态合规扫描 | CI `Antipoison`、`CodeCheck`、`CodeCheck_style`、`CodeCheck_precommit`、`SCA` 门禁 0 风险；中英文 `SECURITY.md` 与 `OAT.xml` 配置完整 | PASS |

### 6.2 可靠性测试

| 序号 | 可靠性测试项 | 测试内容 | 结果 |
| --- | --- | --- | --- |
| 1 | 文档采集崩溃恢复 | 断点续传、临时目录原子替换及中断后 `.old` 目录自动回滚（`test_collect_documents.py`） | PASS |
| 2 | Issue-PR 幂等与续跑 | SQLite 唯一约束去重、429 跳过记录补查及组装中断后 `clean_stale` 清理残留批次（`test_issue_pr_db.py`、`test_assemble.py`） | PASS |
| 3 | 工作流恢复与不可变发布 | 节点重试/断点续跑、证据归档重复复用、已发布产物不可篡改保护及晚到失败回执容错（`test_pipeline.py`、`test_archive.py`、`test_trajectory.py`、`test_relay.py`） | PASS |

### 6.3 性能测试

不涉及。本仓为语料采集与算子数据合成工程框架，不交付模型推理引擎或算子库本体，不涉及算子/模型吞吐与时延性能测试。

### 6.4 兼容性测试

| 序号 | 兼容性测试项 | 测试内容 | 结果 |
| --- | --- | --- | --- |
| 1 | Python 版本兼容性 | Python `3.11.3`（控制端离线 UT/ST 164/164 通过）与 Python `3.13.14`（容器内全量 UT/ST/runtime 171/171 通过），满足 `Python >= 3.11` 与 Gym `3.13.14+` 声明 | PASS |
| 2 | 系统与架构兼容性 | ARM64 Linux（Huawei Cloud EulerOS 2.0 宿主机 + Ubuntu 22.04.5 LTS / CANN 9.2.0 容器）全量通过；离线控制端用例在 macOS（Darwin）同步验证通过 | PASS |
| 3 | 多入口测试兼容性 | 仓库根目录 `pytest -m "not runtime"`、`pytest -m ut`、`pytest -m "st and not runtime"` 及 `synthetic_corpus/` 子目录 `pytest -m "component or workflow"` 全部通过 | PASS |

### 6.5 文档与合规测试

| 序号 | 文档测试项 | 测试内容 | 结果 |
| --- | --- | --- | --- |
| 1 | 开源最小必要文件 | `LICENSE`（CANN 2.0）、中英文 `README`、`CONTRIBUTING.md`、中英文 `SECURITY`、`DISCLAIMER.md`、`OAT.xml`、`.gitignore`、`pyproject.toml`、`requirements.txt` 齐全且配置可解析 | PASS |
| 2 | 链接有效性 | 扫描全仓 155 处 Markdown 相对路径链接，0 处断链 | PASS |

## 7. 测试执行评估

| 测试活动 | 测试结论 | 用例数 | 用例通过率 |
| --- | --- | ---: | ---: |
| 单元测试（`tests/ut/basic_corpus/`） | PASS | 143 | 100% |
| 单元测试（`tests/ut/synthetic_corpus/`） | PASS | 5 | 100% |
| 离线系统测试（`tests/st/basic_corpus/`） | PASS | 2 | 100% |
| 离线系统测试（`tests/st/synthetic_corpus/` workflow） | PASS | 14 | 100% |
| 原生运行时系统测试（`tests/st/synthetic_corpus/` runtime） | PASS | 7 | 100% |
| 安全测试（沙箱隔离 / 凭据保护 / CI 安全扫描） | PASS | 3 | 100% |
| 可靠性测试（断点续传 / 幂等续跑 / 不可变发布） | PASS | 3 | 100% |
| 兼容性测试（Python / OS 架构 / 多入口） | PASS | 3 | 100% |
| 文档与开源合规测试（必要文件 / 链接校验） | PASS | 2 | 100% |

## 8. 遗留问题和关键风险

不涉及。

### 8.1 遗留问题统计

不涉及。

### 8.2 遗留问题列表

不涉及。
