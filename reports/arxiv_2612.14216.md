# 3D Convolutional Neural Network Fusion Model for Lung Nodule Detection

## Paper Information

- **Source:** arxiv
- **Paper ID:** 2612.14216v1
- **DOI:** Not reported in the available evidence.
- **Venue:** Not reported in the available evidence.
- **Authors:** Yejin Chen, Wenxiu Shi, Peng Zhang, Wanshu Zhang, Zhihui Cao, Songzeng Fan
- **Published:** 2026-12-09T02:52:44Z
- **Updated:** 2026-12-09T02:52:44Z
- **Categories:** cs.CV
- **Landing URL:** http://arxiv.org/abs/2612.14216v1
- **PDF URL:** https://arxiv.org/pdf/2612.14216v1

## Analysis Information

- **Provider:** deepseek
- **Model:** deepseek-v4-pro
- **Evidence level:** full_text
- **Confidence:** medium
- **PDF status:** Available

## Methodology

作者提出了一种基于三维卷积神经网络的肺结节检测融合模型。整体流程包括：1) 数据预处理：首先通过阈值分割（像素值小于-600HU）、基于尺寸和偏心率的区域筛选、凸包和膨胀操作提取肺部区域，并将非肺区域像素置0；随后将CT图像重采样到统一体素间距[0.7mm, 0.7mm, 1.25mm]；将像素值裁剪到[-1200, 600]；对每个图像进行标准化（减去均值并除以标准差）；最后从以结节坐标为中心的156*156*96立方体中随机裁剪出128*128*64立方体。2) 结节检测：采用特征金字塔网络（FPN）作为骨干，并行使用四种目标检测器，包括Retina Net（一阶段检测器，使用focal loss解决类别不平衡）、Faster R-CNN+（两阶段检测器，使用RoIAlign替代RoIPooling）、Mask R-CNN（Faster R-CNN的扩展，加入全卷积网络进行语义分割）和Retina U-Net（融合U-Net和RetinaNet的两阶段检测器）。3) 模型融合：提出Group Prediction-box Suppression (GPS)方法，对多个模型的预测框按照IoU阈值进行聚类，计算加权平均坐标Oc和加权置信度分数Os；权重W由IoU、框面积a和以预测框为中心的正态分布密度系数p共同决定；并使用先验知识（集成视图数、测试时增强、块重叠数）对未向聚类贡献至少一个框的视图所对应的Os进行降权。训练中使用了Batch Normalization和Xavier uniform卷积核权重初始化。此外，作者提到采用多尺度训练和测试策略。

## Evaluation

实验在公开的LUNA16挑战赛数据集上进行验证。性能采用Free-Response Receiver Operating Characteristic (FROC)分析评估，敏感度定义为检测到的真阳性数除以结节数，FROC曲线以敏感度作为每扫描平均假阳性数（FPs/scan）的函数，平均FROC得分为7个假阳性率（1/8, 1/4, 1/2, 1, 2, 4, 8 FPs/scan）下敏感度的平均值。实验采用迭代10折交叉验证策略。所提出的融合方法在未使用假阳性结节减少阶段的情况下达到FROC得分0.9513，作者称这已达到LUNA16排行榜第一名（0.951，该结果使用了假阳性减少）的水平。融合方法在每扫描5个假阳性时达到90%的检测敏感度，在每扫描8个假阳性时达到97%的检测敏感度。实验在四块NVIDIA GTX 1080Ti GPU上进行，网络训练平均耗时24小时，深度学习训练和评估环境基于PyTorch 0.4.1。证据中未报告具体的训练/验证/测试划分细节、训练样本数量、结节数量、优化器、学习率、训练轮数、损失函数的具体数值设置，也未提供与具体基线方法之间的系统性定量对比结果或统计检验。

## Innovation

主要创新包括：1) 提出一种将四种先进目标检测器（Retina Net、Faster R-CNN+、Mask R-CNN、Retina U-Net）并行组合用于肺结节检测的融合模型框架；2) 提出Group Prediction-box Suppression (GPS)方法，用于整合多个模型的预测框。GPS受加权框聚类（WBC）启发，不同于常用的非极大值抑制（NMS），它通过加权平均坐标和加权置信度分数来合并聚类中的框，并利用关于某个位置期望预测数量的先验知识对缺失贡献的视图进行降权。证据中报告GPS在多个3D CNN目标检测器结果融合中比NMS表现更好。

## Datasets

- LUNA16
- LIDC-IDRI

## Metrics

- FROC score
- sensitivity
- false positives per scan (FPs/scan)

## Key Results

- 所提出的融合模型在LUNA16数据集上达到FROC得分0.9513，且未使用假阳性结节减少阶段。
- 该FROC得分0.9513超过了LUNA16挑战赛排行榜上已发表的最好结果。
- 在每扫描5个假阳性时达到约90%的检测敏感度，在每扫描8个假阳性时达到约97%的检测敏感度。
- 网络训练在四块NVIDIA GTX 1080Ti GPU上平均耗时24小时。

## Limitations

作者明确指出的局限性/未来方向：当前方法尚未加入假阳性减少模块，作者认为加入假阳性减少模块有望进一步提高性能；另一个未来方向是在位置检测之后进行肺结节良恶性诊断，以帮助临床医生。基于证据不完整而推断出的局限包括：证据中未报告与具体基线方法（如单独的Retina Net、Faster R-CNN+、Mask R-CNN、Retina U-Net）的系统性定量对比结果，也未提供GPS与NMS之间的具体数值比较；未说明训练样本量、患者/扫描数量、结节数量以及交叉验证的具体划分方式；未报告统计显著性检验结果。
