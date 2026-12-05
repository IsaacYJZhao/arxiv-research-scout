# Public Lung Cancer CT Datasets for Artificial Intelligence: Mapping Dataset Reuse and Fit-for-Claim Structural Appraisal

## Paper Information

- **Source:** europepmc
- **Paper ID:** 43113965
- **DOI:** 10.1007/s10278-026-02510-0
- **Venue:** Journal of imaging informatics in medicine
- **Authors:** Marangoni K, Evangelista R, López MAG
- **Published:** 2026-11-30
- **Updated:** 2026-11-30
- **Categories:** Artificial intelligence, Lung cancer, computed tomography, Machine Learning, Imaging Informatics, Public Datasets
- **Landing URL:** https://doi.org/10.1007/s10278-026-02510-0
- **PDF URL:** Not reported in the available evidence.

## Analysis Information

- **Provider:** deepseek
- **Model:** deepseek-v4-pro
- **Evidence level:** abstract_only
- **Confidence:** medium
- **PDF status:** No full text available; abstract only

## Methodology

该研究提出了一种结构化的证据映射综述（structured evidence-mapping review）方法，将两种分析策略相结合：一是对公共肺 CT 数据集的使用情况进行描述性映射，二是对选定的锚定数据集（anchor datasets）进行定性结构评估。具体流程包括：检索 PubMed、Scopus 和 Web of Science 中 2014 年至 2026 年发表的、使用公共肺 CT 数据集的英文原创研究文章；同时查询主要数据集和挑战赛存储库，以确认文档、访问条件、版本控制和存储库背景。后续处理步骤包括按 DOI、PMID 和规范化标题进行去重，并排除非原创出版物以及缺乏明确实验性数据集使用文献证据的记录。最终对五个人工选定的锚定数据集进行了结构评估，评估维度涉及队列设计、元数据完整性、标签来源与不确定性、结局关联、人口统计学文档化以及评估就绪度。论文未报告该方法涉及的具体软件工具、人工筛选标准细节或结构评估量表等进一步信息。

## Evaluation

该研究以系统综述形式进行评估，未进行模型训练或预测性能实验。检索共识别 1598 条记录，去重后剩余 830 条，其中 679 条被纳入符合证据资格的分析集（evidence-eligible analytic set）。论文从分析集中识别了最常被使用的资源，包括 LIDC-IDRI、LUNA16、NLST、TCIA 肺 CT 集合、NSCLC-Radiomics/Lung1、NSCLC-Radiogenomics/Lung3 和 RIDER-LUNG-CT。随后对五个锚定数据集进行定性结构评估。论文未提供各数据集的单独使用次数、研究质量评分、纳入研究的具体数量分布或其他统计检验结果。

## Innovation

该研究的核心贡献在于将描述性映射公共肺 CT 数据集的实际使用与对锚定数据集的定性结构评估结合，以分析数据集结构对下游 AI 模型临床声明适用性的约束。作者强调公共肺 CT 数据集虽然被广泛复用并提高了方法学可比性，但其底层证据结构、标签确定性、结局关联和人口统计学可审计性存在差异，因此 AI 声明应受到数据集证据结构的约束。论文未声称提出了新的模型架构或算法。

## Datasets

- LIDC-IDRI
- LUNA16
- NLST
- TCIA lung CT collections
- NSCLC-Radiomics/Lung1
- NSCLC-Radiogenomics/Lung3
- RIDER-LUNG-CT

## Metrics

- Not reported in the available evidence.

## Key Results

- 检索共识别 1598 条记录，去重后剩余 830 条，其中 679 条被纳入符合证据资格的分析集。
- 最常被识别的资源为 LIDC-IDRI、LUNA16、NLST、TCIA 肺 CT 集合、NSCLC-Radiomics/Lung1、NSCLC-Radiogenomics/Lung3 和 RIDER-LUNG-CT。
- 五个锚定数据集均未能同时提供全面的采集元数据、保留不确定性的标签、包含阴性随访的结局关联、人口统计学可审计性以及评估就绪度。
- 作者认为公共肺 CT 数据集对 AI 研究是必要的，但不等同、不可互换。
- AI 声明应受到所用数据集的证据结构约束，特别是在筛查、预后、公平性、鲁棒性和临床部署等场景中。

## Limitations

作者未在所提供的摘要证据中明确报告该综述的方法学局限性。根据现有证据仅可推断如下信息缺口：未报告各数据集的定量使用频次、锚定数据集的选择标准、结构评估的具体操作定义或计分方式、以及证据合格性判定的质量控制程序。这些属于证据不完整造成的限制，不应被视为作者明确陈述的局限性。

## Processing Notes

The PDF could not be fully processed. Analysis used the available arXiv metadata and other recoverable evidence.

- **PDF error:** No downloadable full text is available for this record.
