---
id: 'insights-from-filing-compliance-to-lifecycle-evidence-governance-the-regulatory-rationale'
title:
  zh: '从“申报合规”到“全生命周期证据治理”：MDCG 2026-7对Eudamed技术文档评估报告与PSUR评价的深层规制逻辑'
  en: 'From Filing Compliance to Lifecycle Evidence Governance: The Regulatory Rationale of MDCG 2026-7 for Eudamed Technical Documentation Assessment Reports and PSUR Evaluation'
type: 'insight'
subcategory: 'eu-mdr-updates'
category: 'insights/eu-mdr-updates'
status: 'active'
published_date: '2026-11-26'
source_url: 'https://health.ec.europa.eu/latest-updates/new-guidance-document-mdcg-2026-7-technical-documentation-assessment-report-and-psur-evaluation-2026-11-26_en'
source_format: 'auto-generated'
translation: 'machine'
contributor: 'RASAAS'
auto_generated: true
news_item_id: 'eu_mdr_20261129_mdcg_2026_7_guidance_on_technical_documentation_assessment_r'
excerpt:
  zh: '## 一、政策背景与出台意义  2026年11月26日，欧盟委员会医疗器械协调组（MDCG）发布MDCG 2026-7《Eudamed技术文档评估报告与PSUR评价指南》。该指南并非在《医疗器械法规》（EU）2017/745（MDR）之外新设法定实体，而是在MDR第52条、第56条、第86条、第92条以及Annex IX、Annex X、Annex XI等符合性评估和上市后监督要求的基础上，对两个'
  en: '## 1. Policy Background & Significance  On 26 November 2026, the Medical Device Coordination Group (MDCG) of the European Commission published MDCG 2026-7, “Guidance on Technical Documentation Assessm'
---

## 1. Policy Background & Significance

On 26 November 2026, the Medical Device Coordination Group (MDCG) of the European Commission published MDCG 2026-7, “Guidance on Technical Documentation Assessment Report and PSUR Evaluation for Eudamed.” The guidance does not create new legal entities outside Regulation (EU) 2017/745 (MDR). Rather, it builds upon Articles 52, 56, 86 and 92 MDR and Annexes IX, X and XI, and provides a unified data structure, content template and Eudamed interoperability rules for two activities that rely heavily on professional judgment and document quality: the Technical Documentation Assessment Report (TDAR) and the evaluation of Periodic Safety Update Reports (PSURs).

From a regulatory perspective, the publication of this guidance has three significant contextual dimensions.

**First, technical documentation assessment reports have long lacked a data standard for Eudamed.** Article 52 MDR requires notified bodies to assess the technical documentation of class IIa, IIb and III devices and to form conclusions under Annex IX, Annex X or Annex XI. In practice, TDARs prepared by notified bodies vary significantly in format, depth, terminology, risk expression and conclusions. Although the MDR and MDCG have published numerous guidance documents on clinical evaluation, risk management and general safety and performance requirements, the TDAR itself has not been subject to a unified data model suitable for Eudamed. As a result, Member State competent authorities find it difficult to systematically compare and review technical documentation assessment outcomes when carrying out market surveillance under Articles 93 and 94 MDR. MDCG 2026-7 therefore transforms the TDAR from an internal “private document” of a notified body into a traceable, exchangeable and analysable “regulatory data product” within Eudamed.

**Second, the standardisation of PSUR evaluation has been insufficient, limiting post-market surveillance effectiveness.** Article 86(3) MDR requires manufacturers of class III or implantable devices to submit PSURs through Eudamed to the notified body involved in the conformity assessment, and requires the notified body to review the report and enter its evaluation into Eudamed together with details of the action taken. In current practice, PSUR evaluations are often free text. Notified bodies do not consistently express whether the benefit-risk ratio remains acceptable, whether new safety signals have emerged, whether certificates should be varied or restricted, or whether labelling or PMCF plans should be updated. Manufacturers do not receive structured, actionable feedback, and competent authorities cannot easily aggregate signals at EU level. MDCG 2026-7 upgrades PSUR evaluation into a regulatory action with fixed fields, controlled vocabularies and clear conclusion codes, thereby supporting genuine risk monitoring and early signal detection.

**Third, Eudamed is evolving from a registration system into a regulatory decision-making infrastructure.** Article 92 MDR establishes Eudamed, whose functions go far beyond static registration. It includes modules on economic operator registration, UDI/device registration, notified bodies and certificates, clinical investigations, vigilance and market surveillance. The publication of MDCG 2026-7 indicates that the EU now requires conformity assessment evidence and ongoing post-market evaluation evidence to be integrated into Eudamed, creating a complete evidence chain from initial technical documentation assessment to subsequent PSUR evaluation. For manufacturers, notified bodies and competent authorities, mere “document compliance” is no longer sufficient under the MDR. They must establish Eudamed data governance capabilities that are synchronised, mapped and auditable.

## 2. Core Changes Analysis

### 2.1 The Technical Documentation Assessment Report becomes structured and uniquely linked to Eudamed data objects

MDCG 2026-7 requires notified bodies to use a harmonised template when preparing TDARs and to map the report content to relevant Eudamed data structures. A TDAR should cover at least the following information modules:

- **Device identification information**: Basic UDI-DI, UDI-DI, device name, device family or group, risk class, notified body identification code and certificate scope;
- **Legal and technical basis of the assessment**: the applicable conformity assessment route, such as Annex IX, Annex X or Annex XI; applicable common specifications; adopted or applied harmonised standards and versions;
- **GSPR compliance matrix**: item-by-item or group-by-group conclusions for each general safety and performance requirement in Annex I MDR, such as compliant, not applicable, partially compliant or deviation, linked to the corresponding evidence in the technical documentation;
- **Core technical documentation review conclusions**: risk management (EN ISO 14971), performance and safety, biocompatibility, electrical safety, software life cycle, sterilisation and packaging, labelling and instructions for use, UDI carrier, clinical evaluation and clinical evidence, and PMCF plan;
- **Non-conformities and corrective and preventive actions**: the nature and severity of non-conformities, the notified body decision, manufacturer response, closure status and verification evidence;
- **Final conclusion**: conformity with relevant requirements, conditions, limitations, recommended certificate validity and any follow-up surveillance measures.

The guidance further requires that a TDAR in Eudamed be uniquely linked to the registered device, Basic UDI-DI and notified body certificate, avoiding duplicate or ad hoc coding. Notified bodies should follow Eudamed data dictionaries, code lists, version control and audit trail rules. This makes the TDAR useful not only for certification, but also for subsequent market surveillance, certificate variation reviews and enforcement cooperation by Member State competent authorities.

### 2.2 PSUR evaluation is upgraded from free text to a structured regulatory decision tool

MDCG 2026-7 sets out explicit requirements for how PSUR evaluations under Article 86 MDR should be recorded. Notified bodies should break down the evaluation content into machine-readable fields, including at least:

- the manufacturer PSUR submission date, reporting period, device identification information and risk class;
- cumulative data during the reporting period: complaints, serious incidents, trend reports, corrective actions, field safety corrective actions (FSCAs), literature updates, PMCF/PMS data analysis;
- benefit-risk evaluation: whether the device benefit-risk ratio remains acceptable, whether new risks or changes in frequency or severity have been identified;
- labelling and IFU adequacy: whether updates to labelling, instructions for use or safety information are needed;
- clinical evidence and PMCF adequacy: whether existing clinical evidence remains sufficient, and whether the PMCF plan needs revision;
- certificate and conformity impact: whether the certificate should be varied, suspended, restricted or withdrawn, or whether additional conformity assessment should be initiated;
- actions and timeframes: a list of follow-up actions, responsible parties, time limits, and notification obligations toward the manufacturer and competent authorities.

The guidance stresses that PSUR evaluation is not simply “accepted” or “rejected”. It should generate structured conclusion codes, such as continued conformity, conditional continued conformity, further action required, or possible impact on certificate. Once entered into Eudamed, the evaluation information should form a versioned closed loop with the manufacturer’s submitted PSUR, enabling regulators to trace the complete history of post-market safety evaluation.

### 2.3 Eudamed data flow and interoperability requirements are further strengthened

MDCG 2026-7 introduces a “single source of data” principle. When notified bodies enter TDARs and PSUR evaluations into Eudamed, they must refer to Basic UDI-DIs, UDI-DIs, certificate numbers and economic operator SRNs already registered in Eudamed, and must not use external coding systems. Dates, statuses, conclusion codes and device classifications should use uniform controlled vocabularies. Any corrections, version updates and supplementary records must maintain a complete audit trail.

Regarding language and data access, Eudamed structured fields use English as the working language, but Member State language versions may be submitted as attachments. Data access should respect the transparency and confidentiality balance in Articles 92 and 109 MDR. Manufacturers submitting PSURs should see only the status related to their products and certificates, while competent authorities may access broader structured information for market surveillance purposes. This design protects commercially confidential information while ensuring that regulatory data remain aggregable and exchangeable.

### 2.4 Notified body internal processes and competence requirements are substantively strengthened

MDCG 2026-7 translates harmonised reporting formats into procedural obligations within notified body quality systems. Notified bodies should update internal procedures to ensure that:

- reviewers have qualifications matching the device classification, technical area and clinical risk, and that independent clinical experts are involved where necessary;
- class III and implantable devices are subject to double review or an independent clinical evaluation mechanism for both TDARs and PSUR evaluations;
- TDAR approval undergoes internal technical review so that all GSPR mappings and conclusions remain traceable;
- PSUR evaluation timelines are defined in agreements with manufacturers and are consistent with Article 86 MDR and certificate surveillance obligations;
- where post-market safety signals indicate possible non-compliance with MDR requirements, the notified body can promptly trigger reassessment and feed the evaluation result back into Eudamed.

If these internal requirements are not adequately implemented, they may constitute non-conformities during joint assessments of notified bodies, re-assessments by designating authorities, or Commission oversight.

### 2.5 Manufacturer obligations are front-loaded, making PSURs and technical documentation “Eudamed-ready”

Although the TDAR is issued by the notified body, MDCG 2026-7 imposes a substantive “evidence as data” requirement on manufacturers. Manufacturers should ensure that technical documentation is clearly structured, that evidence is retrievable, and that GSPR mapping can be verified, so that notified bodies can efficiently enter assessment conclusions into Eudamed. For PSURs, manufacturers should:

- maintain consistency among device registration, UDI, certificate linkage and PSUR submission cycles in Eudamed;
- use PSUR templates aligned with notified body evaluation fields, including traceable data tables for complaints, serious incidents, FSCAs, PMS data analysis and PMCF updates;
- provide a clear benefit-risk conclusion and supporting evidence for class III or implantable devices, avoiding evaluation delays or rejection due to insufficient data;
- annotate previous risks, unresolved issues and proposed actions in the PSUR so that notified bodies can form structured conclusions in Eudamed.

### 2.6 Coordinated application with other MDCG guidance and technical standards

MDCG 2026-7 is not a stand-alone document. Notified bodies and manufacturers should apply it together with MDR Annex II technical documentation, Annex III PMS technical documentation, Annex XIV clinical evaluation and PMCF requirements, Article 61 MDR clinical evaluation, Article 83 PMS, Article 86 PSUR, Articles 87 to 89 vigilance requirements, and relevant MDCG guidance on clinical evaluation, PMCF and Eudamed data exchange. Standards such as EN ISO 13485, EN ISO 14971 and ISO 14155 may serve as the basis for internal quality requirements supporting structured reporting. The value of this guidance is to converge dispersed MDR and standards requirements into data-level operations that are executable and verifiable within Eudamed.

## 3. Impact Analysis

### 3.1 Impact on manufacturers

The first major change for manufacturers is that document preparation logic shifts from “satisfying an audit” to “satisfying data exchange.” Because TDAR and PSUR evaluation fields are structured, any vague, missing or untraceable information in technical documentation or PSURs may be flagged and returned by notified bodies in a structured manner. In the short term, companies will need to invest resources in reorganising Eudamed master data such as Basic UDI-DI, UDI-DI, certificate numbers and SRNs, and in upgrading PSUR templates into traceable data-table structures. SMEs may face greater resource pressure and a longer learning curve for Eudamed operations.

In the long term, however, standardisation and structure will reduce differences in judgment among notified bodies, reduce certification delays caused by unclear format or expression, and help manufacturers identify risk signals in their own post-market data earlier. For companies with multiple device families and certificate portfolios, structured PSUR evaluation feedback in Eudamed can become the basis for cross-product risk governance.

### 3.2 Impact on notified bodies

Notified bodies must upgrade their IT systems, internal templates, reviewer training and quality records. Structured TDAR and PSUR evaluations will increase the upfront workload of document review, especially in completing GSPR mapping and benefit-risk evaluation fields. Reviewers will need more time and clinical specialist support. Notified bodies may also face tension between commercial confidentiality and transparency: over-disclosing technical information may create confidentiality risks under Article 109 MDR, while under-disclosing may fail to meet competent authority market surveillance needs.

Nevertheless, standardisation supports consistency among notified bodies and reduces regulatory scrutiny caused by uneven evaluation quality. Structured Eudamed data can also improve notified body efficiency in certificate surveillance, vigilance investigations and inter-institutional cooperation. For notified bodies, the most urgent task is to embed MDCG 2026-7 into their Annex VII quality systems, rather than treating it merely as a document format change.

### 3.3 Impact on the industry

At industry level, MDCG 2026-7 increases the transparency, comparability and predictability of the MDR evidence ecosystem. Standardised fields and conclusion codes enable companies to understand notified body decision logic more clearly, and enable investors and business partners to evaluate the robustness of certificates more easily. At the same time, over-structuring may encourage “tick-box compliance,” where notified bodies and manufacturers focus too heavily on filling fields and overlook case-by-case professional judgment. Industry should guard against reducing TDAR and PSUR evaluation to mere data-entry tasks.

In addition, Eudamed data governance will gradually become a core element of corporate quality systems and RA/QA capabilities, rather than a purely IT task. Companies should integrate Eudamed master data, technical documentation structure, PSUR templates and notified body feedback into design change, CAPA and management review processes.

### 3.4 Impact on patients and users

Patient safety is the most important beneficiary of this guidance. Structured PSUR evaluation allows cumulative risk signals, FSCAs, complaints and clinical evidence changes to enter regulatory scrutiny earlier and more systematically, helping competent authorities and notified bodies identify potential safety risks and, where necessary, take restriction, recall or certificate variation measures. The mapping of TDARs to GSPRs and clinical evidence also strengthens the verifiability of certificate content, giving patients and clinical users more consistent safety and performance information.

For healthcare professionals, updated labelling and IFUs, transparent benefit-risk conclusions and continuous post-market data monitoring support more informed clinical decisions. The data closed loop created in Eudamed can also support signal aggregation and resource coordination at EU public health level.

## 4. Compliance Recommendations

**1. Conduct a gap analysis and impact assessment.** Manufacturers should obtain the official text of MDCG 2026-7 and compare it with existing technical documentation, PSUR templates, notified body report formats and Eudamed data mapping. Priority should be given to checking whether the GSPR matrix is sufficiently detailed, whether clinical evidence can be directly referenced, and whether the PSUR aligns with Eudamed evaluation fields.

**2. Establish Eudamed data governance.** Companies should establish a cross-functional RA/IT/QA team, clarify responsibilities for master data such as Basic UDI-DI, UDI-DI, SRN, certificate numbers and device registration, and set up change control processes for Eudamed data. Information registered in Eudamed must remain consistent with technical documentation, labelling, certificates and PSURs to avoid data mismatches that prevent notified bodies from submitting evaluations.

**3. Upgrade PSUR templates and the PMS data chain.** Design PSUR templates in reverse from notified body evaluation fields, ensuring that complaints, serious incidents, FSCAs, literature updates and PMCF/PMS data are traceable, and provide a clear benefit-risk conclusion and action recommendations in the PSUR. Every key statement should have a single source-of-data record.

**4. Engage early with the notified body.** Before technical documentation assessment, confirm with the notified body the TDAR fields, GSPR mapping format and clinical evidence presentation. For class III or implantable device PSURs, discuss evaluation priorities and timing expectations before formal submission. Consider entering into quality agreements that clarify Eudamed data submission and evaluation timelines.

**5. Strengthen internal training and competence.** Regulatory affairs, clinical, post-market, complaint handling and design control teams should understand the impact of MDCG 2026-7 on PSUR data inputs, benefit-risk evaluation and Eudamed workflows. Notified body reviewers and clinical specialists should also receive training on structured evaluation, controlled vocabularies and Eudamed data entry.

**6. Integrate the new requirements into the quality system.** Include TDAR and PSUR evaluation requirements in supplier management, design change, PMS, CAPA and management review. Companies should continuously monitor the PSUR evaluation conclusions published by notified bodies in Eudamed, analyse their impact on certificates, design changes and subsequent PMS plans, and close out any resulting actions through CAPA.

**7. Validate submissions in the Eudamed test environment.** Where a test environment is available, validate PSUR submission, data field mapping, version updates and error handling before formal submission. Retain submission confirmations and audit trails as evidence of compliance.

**8. Monitor Eudamed module activation and notified body implementation dates.** After publication of MDCG 2026-7, companies should continue to monitor Commission communications on Eudamed functional completeness and mandatory module use dates, and should also follow notified body internal implementation notices to avoid delays in certificate surveillance due to unclear transitional arrangements.

## 5. Timeline & Key Dates

- **26 November 2026**: MDCG 2026-7 is published.
- **After publication**: The guidance itself generally does not introduce new transitional periods. Relevant parties should start gap analysis and Eudamed data preparation as soon as possible. Notified bodies may set internal implementation dates and inform their clients.
- **Key MDR transitional deadlines**: Under Regulation (EU) 2023/607, legacy devices remain subject to staged MDR certification deadlines. PSUR requirements already apply to legacy devices. Companies should verify their specific obligations under Article 120(3) MDR and ensure that all applicable devices have PSUR plans, even if their certificates remain under the MDD or AIMDD.
- **Mandatory Eudamed use**: The mandatory use date for Eudamed modules will be based on a European Commission notice under Article 123(3)(d) MDR confirming that Eudamed is fully functional. Relevant parties should complete the structured preparations required by MDCG 2026-7 before that date.
