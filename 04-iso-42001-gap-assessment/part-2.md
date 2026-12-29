# ISO/IEC 42001 Gap Assessment: LendLens at Fernhill Credit (Part 2 of 2)

This continues the assessment from [Part 1](README.md). Part 1 covered Annex A groups A.2 to A.5. This part covers A.6 to A.10 (24 controls), then combines the results and sets priorities.

The ratings are the same: Met, Partly met, Gap. Fernhill's current state is invented for this project.

One point matters across this whole part. LendLens was built by a vendor, ModelWorks. Fernhill did not develop the model, but it still has to show that it knows how the model was built, tested and documented. Many of the gaps below come from that.

## A.6 AI system life cycle

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.6.1.2 Objectives for responsible development | The organization sets goals for building AI responsibly | Model development standards exist for credit models. They do not set goals for fairness, explainability or human oversight | Partly met | Add responsible AI goals to the standards and require vendors to meet them |
| A.6.1.3 Processes for responsible design and development | A defined process guides design and development | Fernhill relies on ModelWorks's own development process and has not reviewed it | Partly met | Ask ModelWorks for evidence of its development process and write the expected steps into the contract |
| A.6.2.2 Requirements and specification | AI system requirements are defined up front | Business requirements were set at purchase: approve, decline or refer, and accuracy targets. Fairness and explanation requirements were not specified | Partly met | Add fairness, explainability, logging and oversight requirements to the specification |
| A.6.2.3 Documentation of design and development | Design choices are documented | ModelWorks provided a short summary only. Fernhill has no record of the model type, input features or known limits | Gap | Request a full model document from ModelWorks and store it with the model record |
| A.6.2.4 Verification and validation | The system is tested before use | The model risk team validated accuracy and stability before launch. Fairness and explanation quality were not tested | Partly met | Add fairness tests, explanation checks and edge case testing to the validation plan |
| A.6.2.5 Deployment | Deployment is planned and approved | Change management requires a go live sign off. The AI Governance Committee decides whether to launch, launch with conditions or stop | Met | Keep decision records with the model file |
| A.6.2.6 Operation and monitoring | The system is monitored while running | A monthly dashboard tracks approval rates. There is no drift monitoring, no fairness monitoring and no alert thresholds | Partly met | Add drift and fairness measures with thresholds, and name who acts when a threshold is crossed |
| A.6.2.7 Technical documentation | Technical documentation is kept up to date for those who need it | Fernhill holds none. It depends on ModelWorks, which has not committed to providing it | Gap | Require technical documentation from ModelWorks, kept current with each model version |
| A.6.2.8 Event logs | The system records events needed for review | Each decision logs the score, the recommendation and the reviewer outcome with a time stamp. The model version is not recorded | Partly met | Add model version and input data reference to each log entry. Keep logs for the credit record retention period |

## A.7 Data for AI systems

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.7.2 Data for development and enhancement | Rules cover what data may be used to build or tune the system | A data management policy exists. It does not say what data may be used to train, tune or test AI | Partly met | Add AI data use rules to the data management policy |
| A.7.3 Acquisition of data | The way data is obtained is recorded and justified | Application data is collected with privacy notices. Credit bureau data is licensed. Where ModelWorks got its training data is not known | Partly met | Ask ModelWorks to disclose data sources and confirm it had the right to use them |
| A.7.4 Quality of data | Data quality is defined and checked | Application fields are validated. Errors and missing values in bureau data are not measured against their effect on scores | Partly met | Measure input quality for LendLens and set limits that trigger a review |
| A.7.5 Data provenance | The origin and history of data is tracked | Fernhill tracks where its own application data comes from. Training data origin and changes are not tracked at all | Gap | Require provenance records for training data in the ModelWorks contract |
| A.7.6 Data preparation | Data preparation steps are defined and recorded | ModelWorks prepares the data. Fernhill does not know the steps or how missing values and outliers are handled | Gap | Request the data preparation steps and review them for bias risk |

## A.8 Information for interested parties

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.8.2 System documentation and information for users | Users get the information they need to use the system properly | Underwriters have a screen guide. US applicants receive decline notices with the main reasons. Explanations for EU applicants are not yet complete | Partly met | Write a reviewer guide covering limits and when to override. Extend explanations for Irish and German applicants |
| A.8.3 External reporting | A way exists to report to authorities and others outside | A process exists for regulator complaint reporting. Nothing covers AI specific reporting, such as a serious incident involving a high-risk system | Gap | Define what must be reported externally for AI, to whom and by when |
| A.8.4 Communication of incidents | Incidents are communicated to those affected | The incident plan covers security and privacy events and customer notice. It has no definition of an AI incident, such as biased outcomes or a model failure | Partly met | Add AI incident types and notice steps to the incident plan |
| A.8.5 Information for interested parties | Required information is provided to those with an interest | The website privacy notice does not say that AI is used in lending decisions | Gap | Publish a plain statement that explains the use of AI, human review and how to ask for a review |

## A.9 Use of AI systems

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.9.2 Processes for responsible use | Rules guide how the system is used | Underwriters follow a procedure for reviewing declines. There are no rules on overriding a score or on when not to rely on it | Partly met | Write override and escalation rules and require a recorded reason for each override |
| A.9.3 Objectives for responsible use | Goals are set for responsible use | None defined | Gap | Set goals such as consistent human review, no use outside scope and timely explanations. Measure them |
| A.9.4 Intended use | The system is used only as intended | The intended use is documented in the use case and intake form: personal loans from 2,000 to 35,000. The scoring service rejects other product types | Met | Review the scope whenever Fernhill changes its products |

## A.10 Third party and customer relationships

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.10.2 Allocating responsibilities | Responsibilities are divided clearly with partners | The contract sets uptime duties. It does not say who is the provider and who is the deployer under the EU AI Act, or who fixes bias findings | Partly met | Add a clause that sets roles, duties for fixes, audit rights and notice of model changes |
| A.10.3 Suppliers | Suppliers are assessed and managed | ModelWorks passed security and financial due diligence. It has had no AI specific assessment | Partly met | Add an AI section to supplier due diligence. Confirm EU applicant data stays in the EU region. Review ModelWorks yearly |
| A.10.4 Customers | Customer needs and expectations are considered | Applicants get a decline notice and may ask for a review. Their feedback is not collected or analysed | Partly met | Track review requests and complaints by reason and use them to improve the model and the notice |

## Combined results (all 38 controls)

| Annex A group | Controls | Met | Partly met | Gap |
|---------------|----------|-----|------------|-----|
| A.2 Policies | 3 | 0 | 2 | 1 |
| A.3 Internal organization | 2 | 0 | 1 | 1 |
| A.4 Resources | 5 | 1 | 3 | 1 |
| A.5 Impact assessment | 4 | 0 | 1 | 3 |
| A.6 Life cycle | 9 | 1 | 6 | 2 |
| A.7 Data | 5 | 0 | 3 | 2 |
| A.8 Information for interested parties | 4 | 0 | 2 | 2 |
| A.9 Use | 3 | 1 | 1 | 1 |
| A.10 Third parties and customers | 3 | 0 | 3 | 0 |
| Total | 38 | 3 | 22 | 13 |

## What stands out

Fernhill already has the basics of a regulated lender: validation, change control, logging, privacy and incident processes. What is missing is the layer that makes them work for AI: a policy, a named accountable executive, impact assessments, fairness monitoring, and clear terms with the vendor.

Because LendLens is high-risk under the EU AI Act (see [03-risk-classification](../03-risk-classification/README.md)), the gaps matter more here than they would for a low-risk tool.

## Priority actions

| Priority | Action | Controls | Suggested owner | Timing |
|----------|--------|----------|-----------------|--------|
| 1 | Approve an AI policy and name an accountable executive | A.2.2, A.2.4, A.3.2 | Chief Risk Officer | First 30 days |
| 2 | Create the impact assessment process and complete one for LendLens | A.5.2 to A.5.5 | AI Governance Committee | First 60 days |
| 3 | Renegotiate the ModelWorks contract: roles, documentation, data provenance, audit rights, change notice | A.6.2.3, A.6.2.7, A.7.3, A.7.5, A.7.6, A.10.2, A.10.3 | Vendor manager with Legal | First 90 days |
| 4 | Add fairness and drift monitoring with thresholds, and add model version to logs | A.6.2.4, A.6.2.6, A.6.2.8 | Model risk team | First 90 days |
| 5 | Tell applicants that AI is used, explain decisions, and add AI to incident and reporting plans | A.8.2 to A.8.5 | Compliance with Customer Operations | First 120 days |
| 6 | Set responsible use rules, override rules and goals, and train reviewers | A.4.6, A.9.2, A.9.3 | Head of Underwriting | First 120 days |

## A note on evidence

The ratings in this assessment come from facts written for this scenario. They are not based on real evidence, because Fernhill has no real systems, documents or logs.

In a real assessment, evidence would be pulled from the source wherever possible: exports of configurations and access lists, decision logs, monitoring data, signed policies and contracts. Pulling it from systems, for example as JSON, makes the result repeatable and checkable, and it shows gaps that people forget to mention.

A possible next step for this project is a small set of synthetic evidence files, such as a LendLens decision log and a model inventory entry, with a script that checks them against selected controls.

## What a real organization would do differently

A real assessment would collect evidence for every rating, such as documents, logs and interviews, rather than taking statements at face value. It would be done or reviewed by someone independent of the team being assessed. Fernhill would then record which controls apply in a Statement of Applicability, run an internal audit, and only then consider certification by an accredited body.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice. It is a self-assessment of a fictional company. It is not an audit and it is not a certification.
