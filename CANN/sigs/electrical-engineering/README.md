# Electrical Engineering SIG（电力行业开源兴趣小组）
## 概述
Electrical Engineering SIG（简称 ee）是面向电力行业开展开源算子库建设的兴趣小组。国家人工智能应用中试基地（能源领域电力方向）与华为公司携手电力企业、科研院所和设备厂商等各方，汇聚面向电力应用场景的开源算子，推动算子共建共享，为电力行业智能化转型和人工智能产业发展提供支撑。

## 组建单位

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="logos/中试基地.png" alt="国家人工智能应用中试基地（能源领域电力方向）" width="180" /><br/>
      <sub>国家人工智能应用中试基地（能源领域电力方向）</sub>
    </td>
    <td align="center" width="50%">
      <img src="logos/unit-03-huawei.svg" alt="华为技术有限公司" width="170" /><br/>
      <sub>华为技术有限公司</sub>
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="logos/华南理工大学.png" alt="华南理工大学" width="135" /><br/>
      <sub>华南理工大学</sub>
    </td>
    <td align="center" width="33%">
      <img src="logos/unit-02-csg.svg" alt="中国南方电网有限责任公司" width="135" /><br/>
      <sub>中国南方电网有限责任公司</sub>
    </td>
    <td align="center" width="34%">
      <img src="logos/unit-05-tiankuan.png" alt="杭州天宽科技有限公司" width="110" /><br/>
      <sub>杭州天宽科技有限公司</sub>
    </td>
  </tr>
</table>

## 工作目标（Goals）
汇聚、开发和共享电力业务中的共性开源算子，建立统一的开发、测试和贡献规范，建设可复用、可验证、可持续维护的电力行业开源算子库。
## 工作愿景（Vision）
推动电力企业、科研院所、设备厂商和人工智能企业共建共享，让算子能够跨项目、跨场景复用，降低人工智能在电力行业的开发与应用成本，服务电力行业智能化转型和人工智能产业发展。
## 目标场景（Target Scenarios）
面向新能源出力与用电负荷预测、电力设备巡检与故障诊断、电网运行分析与调度优化等电力人工智能典型场景，提供数据处理、时序分析、图像识别和优化计算等共性算子。

## 成员
### Maintainer列表
- 梁寿愚 [@jason2025](https://gitcode.com/jason2025), lsynd@126.com
- 陆璐 [@Lulu_scut](https://gitcode.com/Lulu_scut), lul@scut.edu.cn
- 吴伟豪 [@wiooo_](https://gitcode.com/wiooo_), wuweihao@hzzhonggang.net
- 张玉橙 [@Splendid2025](https://gitcode.com/Splendid2025), zhangyucheng23@huawei.com
- 田野 [@tianye525](https://gitcode.com/tianye525), tianye25@huawei.com
### Committer列表
- 余涛 [@yutao_scut](https://gitcode.com/yutao_scut), 113754550@qq.com
- 刘迪 [@weixin_34344963](https://gitcode.com/weixin_34344963), kfliudi@mail.tsinghua.edu.cn
- 江豪 [@yhyyyl](https://gitcode.com/yhyyyl), jiangh0804@qq.com
- 陈昀 [@edconeone](https://gitcode.com/edconeone), edconeone@163.com
- 朱栋贤 [@Thomas_Zhu](https://atomgit.com/Thomas_Zhu), zhudongxian@huawei.com
- 余文星 [@yuwenxing9698](https://gitcode.com/yuwenxing9698), yuwenxing3@huawei.com

## 社区运作
### 会议组织
- 公开的会议时间：北京时间，一月一次例会，单周(每月第一、第三周，节假日)跳过，周五下午14:00-14:30
- [议题申报](https://etherpad-cann.meeting.osinfra.cn/p/Electrical-Engineering)
- [会议地址](https://meeting.osinfra.cn/cann)
### 会议纪要
- [会议纪要](https://etherpad-cann.meeting.osinfra.cn/p/Electrical-Engineering)
## SIG订阅
- [邮件订阅](https://mailweb.cann.osinfra.cn/mailman3/lists/ee.cann.osinfra.cn/)
## 仓库清单

| 负责仓库（专项开发） | CANN开源社区链接 | 数量 |
| --- | --- | --- |
| elec-ops-inspection | [gitcode.com/cann/elec-ops-inspection](https://gitcode.com/cann/elec-ops-inspection) | 81 |
| elec-ops-prediction | [gitcode.com/cann/elec-ops-prediction](https://gitcode.com/cann/elec-ops-prediction) | 1 |
| elec-ops-simulation | [gitcode.com/cann/elec-ops-simulation](https://gitcode.com/cann/elec-ops-simulation) | 1 |

| 依赖仓库（算子底座） | CANN开源社区链接 | 数量 |
| --- | --- | --- |
| ops-nn | [gitcode.com/cann/ops-nn](https://gitcode.com/cann/ops-nn/blob/master/docs/zh/op_list.md) | 428 |
| ops-math | [gitcode.com/cann/ops-math](https://gitcode.com/cann/ops-math/blob/master/docs/zh/op_list.md) | 300 |
| ops-transformer | [gitcode.com/cann/ops-transformer](https://gitcode.com/cann/ops-transformer/blob/master/docs/zh/op_list.md) | 130 |
| ops-cv | [gitcode.com/cann/ops-cv](https://gitcode.com/cann/ops-cv/blob/master/docs/zh/op_list.md) | 52 |
| HCCL | [gitcode.com/cann/hccl](https://gitcode.com/cann/hccl) | 42 |
| 支持TensorFlow | [hiascend.com/…/operatorlist_00097.html](https://www.hiascend.com/document/detail/zh/canncommercial/900/API/aolapi/operatorlist_00097.html) | 250 |
| 支持Caffe | [hiascend.com/…/operatorlist_00099.html](https://www.hiascend.com/document/detail/zh/canncommercial/900/API/aolapi/operatorlist_00099.html) | 75 |
| 支持ONNX | [hiascend.com/…/atlasoxol_09_0174.html](https://www.hiascend.com/document/detail/zh/canncommercial/900/API/aolapi/atlasoxol_09_0174.html) | 160 |

| 总计算子数 | 1520 |
| --- | --- |
