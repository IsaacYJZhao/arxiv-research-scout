# Assessment of Interobserver Variability in Lung Gross Tumor Volume Segmentation on Deep Learning-Improved Sparse-View CT

## Paper Information

- **Source:** europepmc
- **Paper ID:** 43161545
- **DOI:** 10.1007/s10278-026-02575-x
- **Venue:** Journal of imaging informatics in medicine
- **Authors:** Adib Y, Bouyhamarane A, Driouch M, Youssoufi MA, Mesradi MR, Drissi LB
- **Published:** 2026-12-09
- **Updated:** 2026-12-09
- **Categories:** Lung cancer, computed tomography, Staple, Dose Reduction, Inter-observer Variability, Gross Tumor Volume, Generative Adversarial Network
- **Landing URL:** https://doi.org/10.1007/s10278-026-02575-x
- **PDF URL:** Not reported in the available evidence.

## Analysis Information

- **Provider:** deepseek
- **Model:** deepseek-v4-pro
- **Evidence level:** abstract_only
- **Confidence:** low
- **PDF status:** No full text available; abstract only

## Methodology

本研究从 TCIA 数据库收集 95 例患者的 CT 数据，并模拟生成对应的稀疏视角 CT（SVCT）图像。作者开发了一种生成对抗网络（GAN）模型，用于改善 SVCT 的图像质量。随后邀请来自 2 个机构的 5 名医学物理师，分别在完整视角 CT（FVCT）和经深度学习改善后的 SVCT 图像上独立勾画肺癌结节大体肿瘤体积（GTV）。评估时，首先将改善后的 SVCT 分割结果与 FVCT 分割结果用 Dice 相似系数（DSC）、Hausdorff 距离（HD）和平均表面距离（MSD）进行比较；然后与 STAPLE 共识分割结果比较，以评估同一 CT 图像集上的勾画一致性。原文未报告 GAN 的具体网络结构、训练策略、预处理或推理设置。

## Evaluation

使用来自 TCIA 数据库的 95 例患者 CT 数据，通过模拟生成 SVCT，并由来自 2 个机构的 5 名医学物理师进行独立 GTV 勾画。文中报告了分割体积和 Feret 直径的均值，以及改善后 SVCT 与原始 FVCT 相比的 DSC、HD、MSD；同时使用 STAPLE 共识分割评估观察者间一致性。原文未报告训练集、验证集、测试集划分、交叉验证设置、基线模型或除 STAPLE 以外的对比方法。

## Innovation

本研究的主要贡献是将生成对抗网络用于改善稀疏视角 CT 的图像质量，并系统评估深度学习改善后的 SVCT 图像在肺癌 GTV 分割中的观察者间变异性，以判断其在临床上进一步应用的可行性。证据没有明确声称该方法为首创或达到最先进水平。

## Datasets

- TCIA database

## Metrics

- Dice similarity coefficient (DSC)
- Hausdorff distance (HD)
- mean surface distance (MSD)
- segmented volume
- Feret diameter

## Key Results

- 在所有参与的物理师和患者中，平均分割体积为 21.633 cm3，平均 Feret 直径为 43.126 mm，二者均在改善后的 16 视角 CT 上观察到。
- 与原始 FVCT 相比，改善后 SVCT 的 DSC、HD 和 MSD 分别降至/达到 0.843、7.711 mm 和 1.165 mm。
- STAPLE 共识分割体积获得了更高且更一致的指标值，表明观察者间变异性较低。
- 总体而言，基于深度学习的 SVCT 质量改善对肺结节 GTV 分割影响较小，显示出超越剂量降低之外的临床益处。

## Limitations

作者明确陈述的局限性：无。基于现有证据无法确定的内容包括：未报告 GAN 模型的具体架构、训练细节、模拟 SVCT 的视角数量范围及其生成方式、统计检验方法、置信区间或显著性水平；未报告样本划分方式，也未说明 DSC 等指标降低到 0.843、7.711 mm、1.165 mm 的具体比较对象是何种视角 SVCT，因此部分定量结果的可解释性有限。

## Processing Notes

The PDF could not be fully processed. Analysis used the available arXiv metadata and other recoverable evidence.

- **PDF error:** No downloadable full text is available for this record.
