# Multi-omics integration identifies a plasma biomarker panel for distinguishing benign and malignant pulmonary nodules with machine learning model development

## Paper Information

- **Source:** europepmc
- **Paper ID:** PPR1384172
- **DOI:** 10.64898/2026.11.27.26368971
- **Venue:** Not reported in the available evidence.
- **Authors:** Mu W, Zhang J, Li X, Bao X, Zhou J, Fan H, Chen Q, Chen B, Zhang L, Li J
- **Published:** 2026-12-01
- **Updated:** 2026-12-01
- **Categories:** 
- **Landing URL:** https://doi.org/10.64898/2026.11.27.26368971
- **PDF URL:** Not reported in the available evidence.

## Analysis Information

- **Provider:** deepseek
- **Model:** deepseek-v4-pro
- **Evidence level:** abstract_only
- **Confidence:** low
- **PDF status:** No full text available; abstract only

## Methodology

该研究整合血浆蛋白质组学和代谢组学差异分析、孟德尔随机化、外部转录组验证及机器学习建模。具体流程为：基于 89 例确诊肺结节患者的血液样本，先进行蛋白质组学和代谢组学差异分析，筛选差异表达蛋白（p < 0.05，FC > 2 或 FC < 0.5）和差异表达代谢物（p < 0.05，VIP > 1）。随后结合公开 GWAS 数据与孟德尔随机化方法，将遗传学支持的候选分子与差异蛋白/代谢物取交集。进一步利用 GeneCards 数据库检索候选代谢物相关基因并与候选蛋白取交集，获得候选分子。然后通过两个独立 GEO 转录组数据集进行外部验证。研究还通过 KEGG 通路富集、Pearson 相关分析和蛋白-蛋白互作网络探索候选标志物的潜在生物学机制。最后，将候选标志物输入六种机器学习算法（包括随机森林、XGBoost、决策树等）构建肺结节诊断模型，并在 Z-score 标准化后评估模型性能。

## Evaluation

研究基于 89 例确诊肺结节患者的血液样本。差异分析、孟德尔随机化、GeneCards 交集分析后，识别出候选标志物，并使用两个独立 GEO 转录组数据集进行外部验证，其中明确提到 GSE135304 外周血数据集。在该外部验证中，CPB2 在良性肺结节中的表达略高于恶性肺结节（P = 0.003，AUC = 0.575）。机器学习模型采用训练集和验证集评估，报告了 AUC。具体训练/验证集划分方式、样本量分配、是否使用交叉验证、除 AUC 外的其他指标、统计检验细节及基线对比方法在提供的证据中均未报告。

## Innovation

该研究的主要贡献在于提出一种多组学整合策略：将血浆蛋白质组学与代谢组学差异分析、孟德尔随机化和机器学习建模相结合，用于筛选同时具备遗传学支持和差异表达证据的肺结节良恶性鉴别候选血液标志物，并构建相应预测模型。该整合流程旨在提高候选标志物筛选的可靠性，并提供用于肺结节精确诊断的潜在血液标志物。

## Datasets

- NLST
- GeneCards
- GSE135304
- GWAS 公开数据

## Metrics

- p 值
- FC
- VIP
- AUC
- Pearson 相关系数

## Key Results

- 共鉴定出四种血浆蛋白（CPB2、KLK11、SERPIND1、BTD）和一种代谢物（ADMA，NG,NG-dimethyl-L-arginine）可用于区分良性和恶性肺结节。
- 功能注释提示候选分子主要参与补体和凝血级联、氨基酸代谢及一氧化氮通路等生物学过程。
- PPI 网络显示 CPB2 和 SERPIND1 聚集在同一功能模块中，参与补体激活或凝血调控。
- 基因交集分析将 CPB2 确定为核心候选分子。
- 外部验证结果显示，在外周血数据集 GSE135304 中，CPB2 在良性肺结节中的表达略高于恶性肺结节（P = 0.003，AUC = 0.575）。
- 基于候选标志物构建的机器学习模型均表现良好，其中 logistic regression 最优，验证集 AUC 为 0.995，训练集 AUC 为 1.000；随机森林、XGBoost、SVM 等模型的验证集 AUC 均大于 0.98。

## Limitations

作者在提供的摘要证据中未明确陈述研究局限性。从现有证据可推断但不应视为作者自述的局限包括：外部转录组验证中 CPB2 的 AUC 仅为 0.575，区分能力有限；样本量为 89 例，是否足以支持多模型稳健评估未报告；训练/验证集划分方式、数据是否独立、模型是否存在过拟合风险，以及所报道的接近 1.0/1.000 的高 AUC 是否经过独立外部验证，均无法从现有证据判断。

## Processing Notes

The PDF could not be fully processed. Analysis used the available arXiv metadata and other recoverable evidence.

- **PDF error:** No downloadable full text is available for this record.
