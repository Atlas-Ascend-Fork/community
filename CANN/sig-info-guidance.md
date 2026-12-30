

# CANN社区SIG组权限管理方案

## 介绍
CANN社区SIG成员和仓库管理需要规范管理。

CANN社区基于**community代码仓库**，实现CANN社区的**项目、SIG、仓库、成员及其权限的统一管理**。

## 关键角色配置
角色|	字段|	权限范围|
|------|----------|----------|
|审批者（Committer）|	committers |	代码合并权限（可覆盖到文件级）|
|分支守护者|	branch_keeper|	特定分支版本管理（打keeper_approved标签）|


## sig-info.yaml文件指导说明

###  sig-info.yaml 文件格式

每个SIG在community仓库下`CANN/sigs`目录下都可以配置1个sig-info.yaml，sig-info.yaml 文件为yaml格式承载，主要包含如下一层基本元素：
| 字段 | 类型 |层级| 说明 |
|--|--|--|--|
| name | 字符串 |一层| SIG组名称 |
| description |  字符串 |一层| SIG组描述信息 |
| mailing_list | 字符串 |一层| SIG组讨论邮件列表地址 |
| meeting_whiteboard_url |  字符串 |一层| SIG例会纪要URL |
| committers| 列表 | 一层|SIG组对应的committer名单 |
| repositories| 列表 |一层| SIG组所管辖的代码仓库信息 |

其中 repositories 字段会说明SIG组所管理的组的信息，repositories列表中的每一条记录可包含如下元素：
| 字段 | 类型 |层级| 说明 |
|--|--|--|--|
| repo| 列表|二层 | 仓库组，可以是一个仓库，也可以是一组仓库 ，可选|
| committers| 列表 |二层 | 仓库组对应的committer名单 ，可选|
| contributors | 列表 |二层 | 仓库组对应的contributor名单 ，可选|
| branch_configs | 列表 |二层| 分支列表, 可选 |
| entry_configs | 列表 |二层 | 仓库下的目录或文件配置 ，可选|

上述branch_configs 列表中的每一条记录可包含如下元素：
| 字段 | 类型 | 层级|说明 |
|--|--|--|--|
| branch | 列表 |三层| 分支列表, 可选 |
| committers| 列表 |三层| 仓库对应分支下的committer名单, 可选 |
| branch_keeper| 列表 |三层| 仓库对应分支下的branch_keeper名单, 可选 |
| entry_configs | 列表 |三层 | 仓库对应分支下的目录或文件配置 ，可选|

上述entry_configs 列表中的每一条记录可包含如下元素：
| 字段 | 类型 | 层级|说明 |
|--|--|--|--|
| path | 列表 |-| 目录、文件列表或者通配符路径, 可选 |
| committers| 列表 |-| 目录或者文件列表下的committer名单, 可选 |

> 注意：`entry_configs` 中 `path` 的配置规则如下：
> - **路径格式**：需使用相对仓库根目录的路径，以 `/` 分隔且区分大小写，不要以 `/` 开头或结尾（配置目录会自动包含其下所有子目录和文件）。
> - **通配符语法**：支持 `*`（匹配单段路径中的任意字符，含目录名或文件名，不跨 `/`）和 `**`（跨级匹配多级路径，如 `"ops/math/**"` 可匹配该目录下直属文件及各级子目录文件；注意以 `**/` 开头时至少间隔一级目录，不匹配仓库根目录下的第一级目录）。如需匹配整个仓库或分支下的所有文件，统一建议使用 `"**"`（仓库级 `entry_configs` 中写 `"*"` 仅匹配仓库根目录直属文件，不跨子目录；兜底场景优先使用仓库/分支级的 `committers` 字段）。通配符路径建议使用双引号（以 `*` 开头时必须加引号，否则会导致解析 sig-info 失败）。
> - **匹配优先级与覆盖关系**：匹配优先级为：通配符路径 > 分支级精确路径（深层目录优先） > 仓库级精确路径（深层目录优先）。多条通配符同时匹配时，按完整匹配路径（分支级含分支名前缀）去掉 `*` 后的长度优先匹配更具体的规则，长度相同时命中结果不确定，建议避免配置相互重叠的通配符路径。同一仓库下重复配置相同 `path` 或相同 `branch` 时，后写会覆盖先写；`entry_configs` 中 `committers` 为空时该条目不生效，将回退至上层/默认权限。
> - **注意覆盖风险**：通配符路径优先级高于分支级/仓库级精确路径。若在仓库级 `entry_configs` 中配置 `"**"` 等宽泛通配符，会覆盖分支级 `entry_configs` 中的精确路径配置；如需按分支细化目录权限，请勿在仓库级使用宽泛通配符，改为在分支级配置或使用 `committers` 字段兜底。

上述committers、branch_keeper、contributors的每一条个人信息记录包含如下元素：
| 字段 | 类型 | 层级|说明 |
|--|--|--|--|
| gitcode_id | 字符串 |-| gitcode ID, 必填 |
| name | 字符串 |-| 姓名(或者网名), 可选 |
| email| 字符串 |-|  个人邮箱地址, 可选 |

> 注意：
> - `maintainer` 自动拥有所属 SIG 层的 `committer` 权限，无需重复配置。
> - **受控目录（`entry_configs`）的 `/approve` 与 `/lgtm` 权限说明**：
>   - 未命中 `entry_configs` 的文件：目标分支级 / 仓库级 / SIG 级 `committers` 以及 SIG `maintainers` 均拥有 `/approve` 和 `/lgtm` 权限。
>   - 命中 `entry_configs` 的文件：**仅命中的 `entry_configs` 中配置的 `committers` 拥有 `/approve` 权限**；SIG `maintainers`、SIG/仓库/分支级 `committers` 以及该文件所有**精确父目录**（不含通配符）的 `committers` 仍自动拥有 `/lgtm` 权限（不继承 `/approve`）。
> - **社区统一权限覆盖**：若目标分支或变更路径命中 `CANN/sigs/shared_config.yaml`（其中分支精确匹配优先于目录匹配），将以统一配置为准，直接替换对应模块的 `/approve` 审批名单（原 `/lgtm` 权限保留，统一配置中的 `committers` 同步获得 `/lgtm` 权限；若统一配置中 `committers` 为空，则对应分支或路径无人可 `/approve`）。

### 下面介绍在以下几种场景sig-info.yaml应该怎么配置
#### 1.只有sig组的committers，sig组下各仓库不单独设置committers，branch_keeper配置是可选的
```yaml
name: ops-basic                          #SIG组名称
description: This is a sample sig.       #SIG组描述信息
mailing_list: ops-basic@cann.osinfra.cn  #SIG组讨论邮件列表地址
meeting_whiteboard_url: https://etherpad-cann.meeting.osinfra.cn/p/sig-ops-basic  #SIG例会纪要URL
committers:                           #SIG组所有committer名单 （ccc和ddd拥有ops-basic sig组下所有仓库的committer权限）
- gitcode_id: ccc
- gitcode_id: ddd
repositories:                         #repositories 字段会说明SIG组所管理的仓库组的信息
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-AAA
  branch_configs:
  - branch:
    - master
    branch_keeper:                    #branch_keeper指仓库某个分支的版本经理角色，此角色有权限对PR评论/merge，打上keeper_approved标签
    - gitcode_id: eee
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-BBB
  branch_configs:
  - branch:
    - master
    branch_keeper:                    #branch_keeper指仓库某个分支的版本经理角色，此角色有权限对PR评论/merge，打上keeper_approved标签
    - gitcode_id: fff
```

#### 2.针对sig组各仓库单独设置committers
```yaml
name: ops-basic                          #SIG组名称
description: This is a sample sig.       #SIG组描述信息
mailing_list: ops-basic@cann.osinfra.cn  #SIG组讨论邮件列表地址
meeting_whiteboard_url: https://etherpad-cann.meeting.osinfra.cn/p/sig-ops-basic  #SIG例会纪要URL
committers:                           #SIG组所有committer名单 （ccc和ddd拥有ops-basic sig组下所有仓库的committer权限）
- gitcode_id: ccc
- gitcode_id: ddd
repositories:                         #repositories 字段会说明SIG组所管理的仓库组的信息
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-AAA
  - CANN/ops-basic-BBB
  committers:                         #仓库组对应的committer名单 ，可选字段 （ggg和hhh拥有ops-basic-AAA、ops-basic-BBB仓库的committer权限）
  - gitcode_id: ggg
  - gitcode_id: hhh
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-CCC
  - CANN/ops-basic-DDD
  committers:                         #仓库组对应的committer名单 ，可选字段 （kkk和lll拥有ops-basic-CCC、ops-basic-DDD仓库的committer权限）
  - gitcode_id: kkk
  - gitcode_id: lll
```

#### 3.针对sig组各仓库单独设置committers，并且针对仓库所有分支设置某个目录或者文件的committers
```yaml
name: ops-basic                          #SIG组名称
description: This is a sample sig.       #SIG组描述信息
mailing_list: ops-basic@cann.osinfra.cn  #SIG组讨论邮件列表地址
meeting_whiteboard_url: https://etherpad-cann.meeting.osinfra.cn/p/sig-ops-basic  #SIG例会纪要URL
committers:                           #SIG组所有committer名单
- gitcode_id: ccc
- gitcode_id: ddd
repositories:                         #repositories 字段会说明SIG组所管理的仓库组的信息
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-AAA
  - CANN/ops-basic-BBB
  committers:                         #仓库组对应的committer名单 ，可选字段 （ggg和hhh拥有ops-basic-AAA、ops-basic-BBB仓库下除了cmake/figures目录和siginfo.yaml文件的committer权限）
  - gitcode_id: ggg
  - gitcode_id: hhh
  entry_configs:                      #(repo)entry_configs字段会说明仓库组所管理的entry组的信息
  - path:                             #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
    - cmake/figures
    - siginfo.yaml
    - "*/*/op_graph/*_proto.h"        #支持"*"（单段路径）和"**"（跨级路径）通配符，通配符路径建议使用双引号（以"*"开头时必须加引号，否则会导致解析sig-info失败）
    - "*/*/op_api/*.h"
    - "ops/math/**"                   #匹配ops/math目录下直属文件及各级子目录文件
    - "**/op_kernel/**"               #"**"支持跨级匹配，以"**/"开头时至少间隔一级目录（不匹配仓库根目录下的op_kernel，仅匹配更深层级的同名目录）
    committers:                       #entry组对应的committer名单 ，可选字段 （yyy和zzz拥有ops-basic-AAA、ops-basic-BBB仓库下cmake/figures目录、siginfo.yaml文件、*/*/op_graph/*_proto.h、*/*/op_api/*.h、ops/math/**和**/op_kernel/**的committer权限）
    - gitcode_id: yyy
    - gitcode_id: zzz
  - path:                             #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
    - debug/validate
    - setup.py
    committers:                        #entry组对应的committer名单 ，可选字段 （uio和asd拥有ops-basic-AAA、ops-basic-BBB仓库下debug/validate目录和setup.py文件的committer权限）
    - gitcode_id: uio
    - gitcode_id: asd
```

#### 4.针对sig组各仓库单独设置committers，并且针对仓库某些分支设置committers
```yaml
name: ops-basic                          #SIG组名称
description: This is a sample sig.       #SIG组描述信息
mailing_list: ops-basic@cann.osinfra.cn  #SIG组讨论邮件列表地址
meeting_whiteboard_url: https://etherpad-cann.meeting.osinfra.cn/p/sig-ops-basic  #SIG例会纪要URL
committers:                           #SIG组所有committer名单
- gitcode_id: ccc
- gitcode_id: ddd
repositories:                         #repositories 字段会说明SIG组所管理的仓库组的信息
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-AAA
  - CANN/ops-basic-BBB
  committers:                         #仓库组对应的committer名单 ，可选字段 （ggg和hhh拥有ops-basic-AAA、ops-basic-BBB仓库的committer权限）
  - gitcode_id: ggg
  - gitcode_id: hhh
  branch_configs:                     #branch_configs 字段会说明仓库组所管理的分支组的信息
  - branch:                           #分支组，可以是一个分支，也可以是一组分支，可选字段
    - master
    - br_release
    committers:                       #分支组对应的committer名单 ，可选字段 （kkk和lll拥有ops-basic-AAA、ops-basic-BBB仓库master、br_release分支的committer权限）
    - gitcode_id: kkk
    - gitcode_id: lll
    branch_keeper:                    #分支组对应的branch_keeper名单 ，可选字段
    - gitcode_id: ooo
  - branch:                           #分支组，可以是一个分支，也可以是一组分支，可选字段
    - develop
    - feature
    committers:                       #分支组对应的committer名单 ，可选字段 （zzz和xxx拥有ops-basic-AAA、ops-basic-BBB仓库develop、feature分支的committer权限）
    - gitcode_id: zzz
    - gitcode_id: xxx
    branch_keeper:                    #分支组对应的branch_keeper名单 ，可选字段
    - gitcode_id: qqq
```

#### 5.针对sig组各仓库单独设置committers，仓库某些分支设置committers，并且在这些分支下设置某个目录或者文件的committers
```yaml
name: ops-basic                          #SIG组名称
description: This is a sample sig.       #SIG组描述信息
mailing_list: ops-basic@cann.osinfra.cn  #SIG组讨论邮件列表地址
meeting_whiteboard_url: https://etherpad-cann.meeting.osinfra.cn/p/sig-ops-basic  #SIG例会纪要URL
committers:                           #SIG组所有committer名单
- gitcode_id: ccc
- gitcode_id: ddd
repositories:                         #repositories 字段会说明SIG组所管理的仓库组的信息
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-AAA
  - CANN/ops-basic-BBB
  committers:                         #仓库组对应的committer名单 ，可选字段
  - gitcode_id: ggg
  - gitcode_id: hhh
  branch_configs:                     #branch_configs 字段会说明仓库组所管理的分支组的信息
  - branch:                           #分支组，可以是一个分支，也可以是一组分支，可选字段
    - master
    - br_release
    committers:                       #分支组对应的committer名单 ，可选字段
    - gitcode_id: kkk
    - gitcode_id: LLL
    branch_keeper:                    #分支组对应的branch_keeper名单 ，可选字段
    - gitcode_id: ooo
    entry_configs:                    #(branch)entry_configs字段会说明分支组所管理的entry组的信息
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - cmake/figures
      - siginfo.yaml
      committers:                     #entry组对应的committer名单 ，可选字段 （qqq和rrr拥有ops-basic-AAA、ops-basic-BBB仓库master和br_release分支下cmake/figures目录和siginfo.yaml文件的committer权限）
      - gitcode_id: qqq
      - gitcode_id: rrr
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - debug/validate
      - setup.py
      committers:                     #entry组对应的committer名单 ，可选字段 （uuu和vvv拥有ops-basic-AAA、ops-basic-BBB仓库master和br_release分支下cmake/figures目录和siginfo.yaml文件的committer权限）
      - gitcode_id: uuu
      - gitcode_id: vvv
  - branch:                           #分支组，可以是一个分支，也可以是一组分支，可选字段
    - develop
    - feature
    committers:                       #分支组对应的committer名单 ，可选字段
    - gitcode_id: kkk
    - gitcode_id: LLL
    branch_keeper:                    #分支组对应的branch_keeper名单 ，可选字段
    - gitcode_id: ooo
    entry_configs:                    #(branch)entry_configs字段会说明分支组所管理的entry组的信息
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - cmake/figures
      - siginfo.yaml
      committers:                     #entry组对应的committer名单 ，可选字段 （qqq和rrr拥有ops-basic-AAA、ops-basic-BBB仓库develop和feature分支下cmake/figures目录和siginfo.yaml文件的committer权限）
      - gitcode_id: qqq
      - gitcode_id: rrr
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - debug/validate
      - setup.py
      committers:                     #entry组对应的committer名单 ，可选字段 （uuu和vvv拥有ops-basic-AAA、ops-basic-BBB仓库develop和feature分支下cmake/figures目录和siginfo.yaml文件的committer权限）
      - gitcode_id: uuu
      - gitcode_id: vvv
```
### sig-info.yaml 完整样例：
```yaml
name: ops-basic                          #SIG组名称
description: This is a sample sig.       #SIG组描述信息
mailing_list: ops-basic@cann.osinfra.cn  #SIG组讨论邮件列表地址
meeting_whiteboard_url: https://etherpad-cann.meeting.osinfra.cn/p/sig-ops-basic  #SIG例会纪要URL
committers:                            #SIG组所有committer名单
- gitcode_id: ccc
- gitcode_id: ddd
repositories:                         #repositories 字段会说明SIG组所管理的仓库组的信息
- repo:                               #仓库组，可以是一个仓库，也可以是一组仓库 ，可选字段
  - CANN/ops-basic-AAA
  - CANN/ops-basic-BBB
  committers:                          #仓库组对应的committer名单 ，可选字段
  - gitcode_id: ggg
  - gitcode_id: hhh
  entry_configs:                      #(repo)entry_configs字段会说明仓库组所管理的entry组的信息
  - path:                             #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
    - cmake/figures
    - cmake/utils
    committers:                        #entry组对应的committer名单 ，可选字段
    - gitcode_id: yyy
    - gitcode_id: zzz
  - path:
    - siginfo.yaml
    - cmake/utils/setup.py
    committers:
    - gitcode_id: uio
    - gitcode_id: asd
  branch_configs:                     #branch_configs 字段会说明仓库组所管理的分支组的信息
  - branch:                           #分支组，可以是一个分支，也可以是一组分支，可选字段
    - master
    - br_release
    committers:                        #分支组对应的committer名单 ，可选字段
    - gitcode_id: kkk
    - gitcode_id: LLL
    branch_keeper:                    #分支组对应的branch_keeper名单 ，可选字段
    - gitcode_id: ooo
    - gitcode_id: ppp
    entry_configs:                    #(branch)entry_configs字段会说明分支组所管理的entry组的信息
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - cmake/figures
      - cmake/utils
      committers:                      #entry组对应的committer名单 ，可选字段
      - gitcode_id: qqq
      - gitcode_id: rrr
    - path:
      - siginfo.yaml
      - cmake/utils/setup.py
      committers:
      - gitcode_id: uuu
      - gitcode_id: vvv
  - branch:                           #分支组，可以是一个分支，也可以是一组分支，可选字段
    - develop
    - feature
    committers:                       #分支组对应的committer名单 ，可选字段
    - gitcode_id: kkk
    - gitcode_id: LLL
    branch_keeper:                    #分支组对应的branch_keeper名单 ，可选字段
    - gitcode_id: ooo
    entry_configs:                    #(branch)entry_configs字段会说明分支组所管理的entry组的信息
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - cmake/figures
      - siginfo.yaml
      committers:                     #entry组对应的committer名单 ，可选字段 （qqq和rrr拥有ops-basic-AAA、ops-basic-BBB仓库develop和feature分支下cmake/figures目录和siginfo.yaml文件的committer权限）
      - gitcode_id: qqq
      - gitcode_id: rrr
    - path:                           #entry组，可以是一个目录或者完整的文件路径或者某类文件的通配符路径，也可以是一组目录或者完整的文件路径或者某类文件的通配符路径，可选字段
      - debug/validate
      - setup.py
      committers:                     #entry组对应的committer名单 ，可选字段 （uuu和vvv拥有ops-basic-AAA、ops-basic-BBB仓库develop和feature分支下cmake/figures目录和siginfo.yaml文件的committer权限）
      - gitcode_id: uuu
      - gitcode_id: vvv
```
