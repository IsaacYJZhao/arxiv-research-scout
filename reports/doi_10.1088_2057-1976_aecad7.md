# RIM-Former: Radiomics-Integrated Multimodal 2.5D Vision Transformer Framework for Pulmonary Nodule Malignancy-Risk Classification from CT Images

## Paper Information

- **Source:** europepmc
- **Paper ID:** 43148186
- **DOI:** 10.1088/2057-1976/aecad7
- **Venue:** Biomedical physics & engineering express
- **Authors:** Das L, Johnson J, Kumar S, Fransis S, P B J
- **Published:** 2026-12-07
- **Updated:** 2026-12-07
- **Categories:** Lung cancer, Radiomics, Xgboost, Lightgbm, Lidc-idri, Vision Transformer, Multimodal Ensemble
- **Landing URL:** https://doi.org/10.1088/2057-1976/aecad7
- **PDF URL:** Not reported in the available evidence.

## Analysis Information

- **Provider:** deepseek
- **Model:** deepseek-v4-pro
- **Evidence level:** abstract_only
- **Confidence:** medium
- **PDF status:** No full text available; abstract only

## Methodology

本文提出 RIM-Former（Radiomics-Integrated Multimodal Vision Transformer Framework），用于从 CT 图像进行肺结节恶性风险分类。方法采用 2.5D 多切片范式：对每个 3D 肺结节体，在锚定深度 16、24、32、40、48 处生成五张复合图像，输入冻结的医学 Vision Transformer RAD-DINO，将其 768 维 class token 取平均得到全局表示。该表示与 1,218 个手工放射组学特征拼接，形成 1,986 维融合表示，随后输入 XGBoost 与 LightGBM 集成分类器。训练协议采用患者级 Stratified 5-Fold Cross-Validation。可解释性通过 TreeSHAP 特征归因评估。

## Evaluation

在公开 LIDC-IDRI 基准上评估，包含 1,018 个 CT 扫描中的 1,393 个结节。采用患者级 Stratified 5-Fold Cross-Validation。报告 AUC、Accuracy、Sensitivity、Specificity。此外在 LNDb 数据集上进行外部验证，报告 AUC 和 Precision。证据明确说明该方法保留了所有 Score-3 不确定结节，并且采用患者级划分以避免数据泄漏；未提供具体基线模型列表、统计检验或除上述指标外的更详细实验设置。

## Innovation

主要贡献是提出一个将手工放射组学特征与预训练医学 Vision Transformer RAD-DINO 的深度语义嵌入相融合的多模态框架，并在 2.5D 多切片设定下使用 XGBoost 与 LightGBM 集成进行分类。相对于以往删除 Score-3 结节或进行切片级划分的方法，作者强调了保留不确定结节和防止数据泄漏的重要性。证据未明确声称该方法为领域内首创或全面超越以往工作。

## Datasets

- LIDC-IDRI
- LNDb

## Metrics

- AUC
- Accuracy
- Sensitivity
- Specificity
- Precision

## Key Results

- 在 LIDC-IDRI 上得到 AUC 0.9902。
- 在 LIDC-IDRI 上得到 Accuracy 97.11%。
- 在 LIDC-IDRI 上得到 Sensitivity 90.28%。
- 在 LIDC-IDRI 上得到 Specificity 99.37%。
- LIDC-IDRI 包含 1,018 个 CT 扫描中的 1,393 个结节。
- 在 LNDb 外部验证上得到 AUC 0.8971。
- 在 LNDb 外部验证上得到 Precision 97.41%。
- 作者指出结果显示了跨扫描仪泛化能力。
- 采用 TreeSHAP 对多模态集成模型进行特征归因解释。

## Limitations

作者明确提出的局限性在提供的证据中未被报告。基于现有证据可推断的信息缺口包括：未报告 RAD-DINO 的具体预训练与微调细节、未报告除 XGBoost 和 LightGBM 集成外的基线方法、未报告统计检验结果、未报告 LNDb 数据集的结节数量或样本规模、未报告训练过程的超参数、计算成本或失败案例分析。上述属于证据不完整导致的推断性局限，而非作者明确陈述的局限。

## Processing Notes

The PDF could not be fully processed. Analysis used the available arXiv metadata and other recoverable evidence.

- **PDF error:** No downloadable full text is available for this record.
