# 为阅读论文中间的随笔

本文档记录了我在阅读论文过程中产生的一些随笔和思考，旨在帮助自己更好地理解和消化所读内容。

## 目录

- [Machine Learning Based Framework for Fast Resource Estimation of RTL Designs Targeting FPGAs](#machine-learning-based-framework-for-fast-resource-estimation-of-rtl-designs-targeting-fpgas)

## Machine Learning Based Framework for Fast Resource Estimation of RTL Designs Targeting FPGAs

有一种通过多项式来估测FPGA资源使用的方法，但这种方法在面对复杂设计时效果不佳。

划分有两个方向：网表层次的划分和RTL层次的划分。由于网表可以便捷的描述成超图结构，故在此处占用主导地位。而RTL层次的划分则较难实现，如何在RTL层次评估资源是急需解决的问题。

RTL elaboration也叫rtl综合，将行为级的rtl综合为逻辑门组成的网表，FPGA的elaborate中还会做宏模块（RAM DSP等）的inference。synthesis一般说的是逻辑综合，对门级网表进行优化以及最终的工艺映射。

RTL elaboration的时间开销很大，尤其是对于大型设计。本文基于静态 elaboration 的结果。

利用静态 elaboration 的结果，提取特征向量，筛选重要特征，训练机器学习模型来预测资源使用情况。

分三层：
1. 预测DSP、BRAM、CARRY
2. 预测LUT、FF
3. 基于电路知识进行后处理

参考流程图：
```mermaid
flowchart TD
    A[输入: Verilog RTL设计] --> B[静态 elaboration<br>使用Verific工具]
    B --> C[生成解析树数据结构]
    C --> D[初级特征提取<br>提取大量可能相关的特征]
    D --> E{特征筛选}
    
    E --> F[皮尔逊相关性分析]
    F --> G[去除共线性高或<br>与目标无关的特征]
    
    E --> H[基于IC设计经验<br>手动筛选]
    H --> I[针对不同资源类型<br>定制特征子集]
    
    G & I --> J[输出: 46个最终特征]
    J --> K[用于训练<br>三阶段集成学习模型]
```

三层资源估计流程图：
```mermaid
flowchart TD
    A[“输入: 原始特征向量 x”] --> Stage1[“第一阶段: 宏资源估计”]
    
    Stage1 --> B[“估计出 #BRAM, #DSP, #CARRY”]
    
    B --> Stage2[“第二阶段: 基础逻辑资源估计”]
    A --> Stage2
    
    Stage2 --> C[“将Stage1的估计结果<br>作为新特征加入”]
    C --> D[“在新的输入向量上<br>分别训练模型”]
    D --> E[“估计出 #LUT 和 #FF”]
    
    E --> Stage3[“第三阶段: 基于规则的修正”]
    
    Stage3 --> F[“规则1: 所有资源数量<br>修正为非负数”]
    Stage3 --> G[“规则2: 如果无always语句<br>则FF数量设为0”]
    
    F & G --> H[“最终资源估计结果 y”]
```

使用了几种机器学习模型：
| 模型               | 英文全称                     | 特点（论文中提及）                                                                 |
|--------------------|-----------------------------|-----------------------------------------------------------------------------------|
| 线性回归           | Linear Regression (LR)      | 简单快速，作为回归问题的首次尝试。假设特征与目标值之间存在线性关系。                 |
| 随机森林回归       | Random Forest Regression (RFR) | 一种集成方法，通过构建多个决策树并取其平均预测来提高准确性和稳定性。增加树的数量和深度可以提高精度，但会增加模型大小和调整时间。 |
| 支持向量回归       | Support Vector Regression (SVR) | 基于支持向量机，适用于回归问题。其计算复杂度不依赖于输入空间的维度，是本文中最快的非线性模型。 |
| 人工神经网络       | Artificial Neural Network (ANN) | 使用包含输入层、若干隐藏层和输出层的全连接网络。为避免过拟合（因为特征数和样本量相对不大），网络结构较浅。使用ReLU作为激活函数，效果优于Sigmoid或Tanh。 |
| 极限梯度提升       | eXtreme Gradient Boosting (XGB) | 一种高效的梯度提升决策树库。在所有传统模型中，XGB在RAE指标上取得了最佳性能，特别擅长处理大规模设计。 |

最终的结果还是很不错的。
