# 9. Governance Layer, Part 4: Information Security View (ISO/IEC 27001)

This document looks at LendLens at the fictional Fernhill Credit through an information security lens, using the ISO/IEC 27001 Annex A controls that apply to its data and systems. It answers question 3 of this project. It uses the roles from [part 1](README.md), the data findings from [part 2](part-2.md) and the testing ideas from [part 3](part-3.md). All names and data are fictional. This is a learning project, not legal advice.

## How ISO/IEC 27001 and ISO/IEC 42001 fit together

ISO/IEC 27001 is the standard for an information security management system. ISO/IEC 42001 is the standard for an AI management system. They share a common management system structure, so organizations can run them together: one risk process, one internal audit programme and one management review. Neither standard replaces the other. ISO/IEC 42001 asks how the organization governs and uses AI responsibly, including how it assesses the impact of AI systems on individuals, groups and society. Fairness is one of the concerns it expects the organization to manage, but it does not set fairness tests or thresholds, so the organization chooses them. ISO/IEC 27001 asks whether the information and systems around the AI are protected.

The numbering below follows the 2022 edition of ISO/IEC 27001, which has 93 Annex A controls in four themes: organizational, people, physical and technological. Check numbers against your own copy of the standard.

## What needs protecting

| Asset | Why it matters | Sensitivity |
|-------|----------------|-------------|
| Applicant data, including income, employment and debts | Personal and financial data | High |
| Identity data such as SSN and national IDs | Used to verify identity and fetch the bureau report. Not a model input | High |
| Credit bureau reports | Licensed third-party data | High |
| Fernhill repayment history | Used to adjust the model and likely sent to ModelWorks | High |
| Requests to and answers from the ModelWorks scoring service | Carry applicant data and scores | High |
| Decision logs and reviewer notes | Evidence for audits and explanations. Contain personal data | High |
| The model, its settings and cut-off scores | A change can alter lending outcomes | Medium to High |
| Monitoring dashboard | Shows approval rates and trends | Medium |

## Where AI changes the security picture

ISO/IEC 27001 does not name AI specific threats, so the controls need to be read with AI in mind. Guidance such as the NIST AI RMF, MITRE ATLAS and OWASP lists of machine learning risks can help here.

| Threat | In plain words | LendLens example | Related controls |
|--------|----------------|------------------|------------------|
| Data poisoning | Bad data gets into training or retraining and shifts the model | Manipulated outcome data feeds the twice-yearly retrain | 5.21, 5.22, 8.15, 8.32 |
| Manipulated inputs | Applicants or fraud rings tune application details to get approved | Inflated income entered in patterns the model rewards | 8.16, 8.29, human review |
| Probing and extraction | Repeated queries reveal how the model scores or its cut-offs | Someone with access tests many near-identical applications | 5.15, 8.5, 8.16 |
| Training data leakage | Outputs or logs reveal details about people in the data | Explanations or logs expose personal data | 5.34, 8.11 |
| Unauthorized changes | Someone alters the model, thresholds or settings | A cut-off score is changed without approval | 8.2, 8.32 |
| Vendor compromise | A breach at ModelWorks exposes data or changes the model | Attacker reaches the hosted scoring service | 5.19 to 5.22, 5.24 to 5.26 |
| Log tampering | Evidence of decisions is changed or deleted | Decision records altered after a complaint | 8.15 |

## Controls that matter for LendLens

The statuses below are a first pass based on what earlier pieces found. The security review listed in the next steps would confirm or change them. No control is marked fully met or as a gap yet, because that review has not been done.

| Control (2022) | What it means for LendLens | What earlier pieces say | Status |
|----------------|----------------------------|-------------------------|--------|
| 5.9 Inventory of information and other associated assets | Know every data set, system and tool around LendLens | The model inventory lists LendLens, its owner and vendor. It does not list data, tools or people | Partly met |
| 5.12 Classification of information | Label data by sensitivity, including AI inputs, outputs and logs | The intake form flags government identifiers as high sensitivity | To confirm |
| 5.15 Access control and 8.3 Information access restriction | Only the right people see applicant data and scores | Access is limited to underwriters, credit analytics and compliance. Reviews and vendor staff access are not described | To confirm |
| 8.2 Privileged access rights | Control who can change settings, thresholds and the model | Not described | To confirm |
| 5.19 to 5.22 Supplier controls | Security terms, audit rights, monitoring and change control for ModelWorks | ModelWorks passed security and financial due diligence. It has had no AI specific assessment | Partly met |
| 5.23 Information security for use of cloud services | Secure use of the vendor hosted scoring service | The contract names hosting regions in the US and EU. Fernhill should confirm that EU applicant data stays in the EU region | Partly met |
| 5.34 Privacy and protection of PII | Lawful, limited use of personal data | Privacy notices exist. There are no AI specific data use rules | Partly met |
| 8.24 Use of cryptography | Encrypt data in transit and at rest, including calls to ModelWorks | Encryption is to be confirmed in the security review | To confirm |
| 8.10 Information deletion and 8.11 Data masking | Keep SSN and national IDs out of the model and mask them in logs and screens | The SSN is not a model input. Masking and retention are not described | To confirm |
| 8.12 Data leakage prevention | Stop applicant data leaving through exports and downloads | Not described | To confirm |
| 8.15 Logging | Keep detailed, protected logs that can trace a decision | Logs exist but may lack detail, such as model version (risk R15) | Partly met |
| 8.16 Monitoring activities | Watch for unusual access, queries and use | A dashboard tracks approval rates. Nothing is described for security or misuse | Partly met |
| 8.32 Change management | Test and approve changes before release | Fernhill has change control. The vendor can change the model without notice (risk R12) | Partly met |
| 8.29 Security testing in development and acceptance | Penetration test the integration and test the model against abuse | Not described. Ask ModelWorks for its test results | To confirm |
| 8.8 Management of technical vulnerabilities | Patch and manage weaknesses at Fernhill and the vendor | Not described | To confirm |
| 5.24 to 5.26 Incident management | Plan for, assess and respond to incidents, including AI incidents | The plan covers security and privacy. It has no definition of an AI incident (risk R13) | Partly met |
| 5.30 ICT readiness for business continuity and 8.13 Information backup | Keep lending running if the service fails or is paused | The contract sets availability targets. A fallback such as manual underwriting is not described | Partly met |
| 6.3 Awareness, education and training | Staff understand AI related security risks | Reviewer training is in the action plan. Security content is not described | To confirm |

Result: 9 controls partly met and 9 to confirm.

## Priority security actions

| Priority | Action | Owner | Timing |
|----------|--------|-------|--------|
| 1 | Complete the security review: encryption, access, logging, masking and privileged access for the lending platform and the vendor service | Information security lead with the Technical owner | First 60 days |
| 2 | Confirm what data goes to ModelWorks, keep SSN and national IDs out, and confirm EU data stays in the EU region | Technical owner with the Privacy lead | First 60 days |
| 3 | Add security terms to the ModelWorks contract and ask for evidence such as an ISO/IEC 27001 certificate or SOC 2 report, penetration test summary and incident notice terms | Vendor manager with Legal | First 90 days |
| 4 | Define AI incidents, add them to the incident plan and run an exercise | Compliance with the Information security lead | First 120 days |
| 5 | Add abuse testing and monitoring for unusual use of the scoring service | Model risk team with the Information security lead | First 120 days |

The Information security lead is a role added in this part. Part 1 listed security only as a group to be consulted, and part 1 is updated to name the role.

## Evidence an auditor would ask for

- Information security policy and the AI policy, with the link between them.
- Asset inventory and data classification scheme covering LendLens.
- Access lists and recent access reviews, including privileged users and vendor staff.
- Encryption settings and key management records.
- ModelWorks contract security terms, certificates or reports, and test results.
- Sample logs showing a decision traced end to end, with model version.
- Incident plan with an AI incident definition and a record of an exercise.
- Penetration test and abuse test reports with remediation records.

## Where this lines up with the standards

| Standard | What it covers (paraphrased) |
|----------|------------------------------|
| ISO/IEC 27001, Annex A (2022) | Organizational, people, physical and technological security controls |
| ISO/IEC 42001, Annex A.6.2, A.7 and A.10 | AI system security related life cycle activities, data for AI, and supplier relationships |
| NIST AI RMF, MEASURE 2 | Evaluating security and resilience of the AI system |
| EU AI Act, Article 15 | Accuracy, robustness and cybersecurity for high-risk systems. The main duty sits with the provider |

Check the wording against the source documents before relying on it.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
