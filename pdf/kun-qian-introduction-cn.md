---
title: "钱坤（Kun Qian）"
subtitle: "个人介绍与代表论文"
author: "Research Scientist, Network Research at Alibaba Cloud"
date: ""
lang: zh-CN
---

# 个人介绍

钱坤目前是阿里云网络研究方向的研究科学家，邮箱为 kunqian.qk@alibaba-inc.com。

他目前负责阿里云 AI 训练与推理集群的网络监控和诊断系统建设，重点关注基础设施监控、自动化修复，以及跨主机、网络和框架层的根因分析。

近期研究方向聚焦于构建稳定、可扩展、高性能的训练与推理系统解决方案。

钱坤于 2020 年获得清华大学博士学位，导师为任丰原教授。

# 研究方向概览

- 大规模 AI 训练与推理系统的稳定性、可观测性和性能优化。
- 云网络、数据中心网络和 RDMA/无损网络的诊断、调度与可扩展性。
- 面向生产系统的跨层监控、故障定位、自动化修复和根因分析。
- 高性能网络协议、云存储网络、GPU/LLM 服务系统和集合通信优化。

# 代表论文

## 2026

**StriaTrace: Efficient Tracing and Diagnosis for Online LLM Inference**  
Haonan Wu, Yanqing Chen, **Kun Qian**, Xue Li, Jingbo Xu, Erci Xu, Ennan Zhai, Wenyuan Yu, Guangtao Xue, Jingren Zhou.  
USENIX Symposium on Operating Systems Design and Implementation (**OSDI '26**).

**EROICA: Online Performance Troubleshooting for Large-scale Model Training**  
Yu Guan, Zhiyu Yin, Haoyu Chen, Sheng Cheng, Chaojie Yang, **Kun Qian**, Tianyin Xu, Pengcheng Zhang, Yang Zhang, Hanyu Zhao, Yong Li, Dennis Cai, Ennan Zhai.  
USENIX Symposium on Networked Systems Design and Implementation (**NSDI '26**).

**ServeGen: Workload Characterization and Generation of Large Language Model Serving in Production**  
Yuxing Xiang, Xue Li, **Kun Qian**, Yan Zhang, Wenyuan Yu, Ennan Zhai, Xin Jin, Jingren Zhou.  
USENIX Symposium on Networked Systems Design and Implementation (**NSDI '26**).

**Come Hell or Still Water: Alleviating Tail Latency in Cloud Block Store**  
Chaolei Hu, **Kun Qian**, Erci Xu, Yifan Shen, Haoran Zhang, Xue Li, Yuesheng Gu, Lingjun Zhu, Fengyuan Ren, Ennan Zhai.  
USENIX Symposium on Networked Systems Design and Implementation (**NSDI '26**).

**Amoeba: Runtime Tensor Parallel Transformation for LLM Inference Services**  
Haoyu Chen, Xue Li, **Kun Qian**（通讯作者）, Yu Guan, Jin Zhao, Xin Wang.  
Design Automation Conference (**DAC '26**).

## 2025

**Aegaeon: Effective GPU Pooling for Concurrent LLM Serving on the Market**  
Yuxing Xiang, Xue Li, **Kun Qian**, Yufan Yang, Diwen Zhu, Wenyuan Yu, Ennan Zhai, Xuanzhe Liu, Xin Jin, Jingren Zhou.  
ACM SIGOPS Symposium on Operating Systems Principles (**SOSP '25**).

**SkeletonHunter: Diagnosing and Localizing Network Failures in Containerized Large Model Training**  
Wei Liu, **Kun Qian**, Zhenhua Li, Tianyin Xu, Yunhao Liu, Weicheng Wang, Yun Zhang, Jiakang Li, Shuhong Zhu, Xue Li, Hongfei Xu, Fei Feng, Ennan Zhai.  
ACM SIGCOMM Conference (**SIGCOMM '25**).

**SyCCL: Exploiting Symmetry for Efficient Collective Communication Scheduling**  
Jiamin Cao, Shangfeng Shi, Jiaqi Gao, Weisen Liu, Yifan Yang, Yichi Xu, Zhilong Zheng, Yu Guan, **Kun Qian**, Ying Liu, Mingwei Xu, Tianshu Wang, Ning Wang, Jianbo Dong, Binzhang Fu, Dennis Cai, Ennan Zhai.  
ACM SIGCOMM Conference (**SIGCOMM '25**).

**Mitigating Scalability Walls of RDMA-based Container Networks**  
Wei Liu, **Kun Qian**, Zhenhua Li, Feng Qian, Tianyin Xu, Yunhao Liu, Yu Guan, Shuhong Zhu, Hongfei Xu, Lanlan Xi, Chao Qin, Ennan Zhai.  
USENIX Symposium on Networked Systems Design and Implementation (**NSDI '25**).

**Evolution of Aegis: Fault Diagnosis for AI Model Training Service in Production**  
Jianbo Dong, **Kun Qian**（共同第一作者）, Pengcheng Zhang, Zhilong Zheng, Liang Chen, Fei Feng, Yichi Xu, Yikai Zhu, Gang Lu, Xue Li, Zhihui Ren, Zhicheng Wang, Bin Luo, Peng Zhang, Yang Liu, Yanqing Chen, Yu Guan, Weicheng Wang, Chaojie Yang, Yang Zhang, Man Yuan, Hanyu Zhao, Yong Li, Zihan Zhao, Shan Li, Xianlong Zeng, Zhiping Yao, Binzhang Fu, Ennan Zhai, Wei Lin, Chao Wang, Dennis Cai.  
USENIX Symposium on Networked Systems Design and Implementation (**NSDI '25**).

**SimAI: Unifying Architecture Design and Performance Tunning for Large-Scale Large Language Model Training with Scalability and Precision**  
Xizheng Wang, Qingxu Li, Yichi Xu, Gang Lu, Dan Li, Li Chen, Heyang Zhou, Linkang Zheng, Sen Zhang, Yikai Zhu, Yang Liu, Pengcheng Zhang, **Kun Qian**, Kunling He, Jiaqi Gao, Ennan Zhai, Dennis Cai, Binzhang Fu.  
USENIX Symposium on Networked Systems Design and Implementation (**NSDI '25**).

## 2024

**Near-Lossless Gradient Compression for Data-Parallel Distributed DNN Training**  
Xue Li, Cheng Guo, **Kun Qian**, Menghao Zhang, Mengyu Yang, Mingwei Xu.  
ACM Symposium on Cloud Computing (**SoCC '24**).

**Demystifying Datapath Accelerator Enhanced Off-path SmartNIC**  
Xuzheng Chen, Jie Zhang, Ting Fu, Yifan Shen, Shu Ma, **Kun Qian**, Lingjun Zhu, Chao Shi, Yin Zhang, Ming Liu, Zeke Wang.  
IEEE International Conference on Network Protocols (**ICNP '24**).

**Alibaba HPN: A Data Center Network for Large Language Model Training**  
**Kun Qian**, Yongqing Xi, Jiamin Cao, Jiaqi Gao, Yichi Xu, Yu Guan, Binzhang Fu, Xuemei Shi, Fangbo Zhu, Rui Miao, Chao Wang, Peng Wang, Pengcheng Zhang, Xianlong Zeng, Eddie Ruan, Zhiping Yao, Ennan Zhai, Dennis Cai.  
ACM SIGCOMM Conference (**SIGCOMM '24**).

**Crux: GPU-Efficient Communication Scheduling for Deep Learning Training**  
Jiamin Cao, Yu Guan, **Kun Qian**, Jiaqi Gao, Wencong Xiao, Jianbo Dong, Binzhang Fu, Dennis Cai, Ennan Zhai.  
ACM SIGCOMM Conference (**SIGCOMM '24**).

**Burstable Cloud Block Storage with Data Processing Units**  
Junyi Shu, **Kun Qian**, Ennan Zhai, Xuanzhe Liu, Xin Jin.  
18th USENIX Symposium on Operating Systems Design and Implementation (**OSDI '24**).

## 2023 及以前

**XRON: A Hybrid Elastic Cloud Overlay Network for Video Conferencing at Planetary Scale**  
Bingyang Wu, **Kun Qian**, Bo Li, Yunfei Ma, Qi Zhang, Zhigang Jiang, Jiayu Zhao, Dennis Cai, Ennan Zhai, Xuanzhe Liu, Xin Jin.  
ACM SIGCOMM Conference (**SIGCOMM '23**). DOI: https://dl.acm.org/doi/10.1145/3603269.3604845

**Predictable vFabric on Informative Data Plane**  
Shuai Wang, Kaihui Gao, **Kun Qian**, Dan Li, Rui Miao, Bo Li, Yu Zhou, Ennan Zhai, Chen Sun, Jiaqi Gao, Dai Zhang, Binzhang Fu, Frank Kelly, Dennis Cai, Hongqiang Harry Liu, Ming Zhang.  
ACM SIGCOMM Conference (**SIGCOMM '22**). DOI: https://dl.acm.org/doi/10.1145/3544216.3544241

**From Luna to Solar: The Evolutions of the Compute-to-storage Networks in Alibaba Cloud**  
Rui Miao, Lingjun Zhu, Shu Ma, **Kun Qian**, Shujun Zhuang, Bo Li, Shuguang Cheng, Jiaqi Gao, Yan Zhuang, Pengcheng Zhang, Rong Liu, Chao Shi, Binzhang Fu, Jiaji Zhu, Jiesheng Wu, Dennis Cai, Hongqiang Harry Liu.  
ACM SIGCOMM Conference (**SIGCOMM '22**). DOI: https://dl.acm.org/doi/abs/10.1145/3544216.3544238

**Re-architecting Congestion Management in Lossless Ethernet**  
Wenxue Cheng, **Kun Qian**, Wanchun Jiang, Tong Zhang, Fengyuan Ren.  
17th USENIX Symposium on Networked Systems Design and Implementation (**NSDI '20**). URL: https://www.usenix.org/conference/nsdi20/presentation/cheng

**Gentle Flow Control: Avoiding Deadlock in Lossless Networks**  
**Kun Qian**, Wenxue Cheng, Tong Zhang, Fengyuan Ren.  
ACM SIGCOMM Conference (**SIGCOMM '19**). DOI: https://dl.acm.org/doi/abs/10.1145/3341302.3342065

**FlexGate: High-performance Heterogeneous Gateway in Data Centers**  
**Kun Qian**, Sai Ma, Mao Miao, Jianyuan Lu, Tong Zhang, Peilong Wang, Chenghao Sun, Fengyuan Ren.  
Asia-Pacific Workshop on Networking (**APNet '19**). DOI: https://dl.acm.org/doi/abs/10.1145/3343180.3343182

**Awakening Power of Physical Layer: High Precision Time Synchronization for Industrial Ethernet**  
**Kun Qian**, Tong Zhang, Fengyuan Ren.  
IEEE Real-Time Systems Symposium (**RTSS '17**). URL: https://ieeexplore.ieee.org/abstract/document/8277288/

**XpressEth: Concise and Efficient Converged Real-time Ethernet**  
**Kun Qian**, Fengyuan Ren, Danfeng Shan, Wenxue Cheng, Bo Wang.  
IEEE/ACM International Symposium on Quality of Service (**IWQoS '17**). URL: https://ieeexplore.ieee.org/document/7969129
