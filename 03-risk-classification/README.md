# 3. Risk Classification: LendLens

This document classifies the fictional LendLens model at Fernhill Credit under the EU AI Act and under an internal risk tier. All names and data are fictional. This is a learning project, not legal advice. Article references are paraphrased and should be checked against the text of the Act.

## Part A: EU AI Act classification

| Step | Question | Answer |
|------|----------|--------|
| 1 | Is LendLens an AI system? | Yes. It learns from data and produces scores and recommendations that influence decisions. |
| 2 | Does it fall under a prohibited practice? | No prohibited practice appears to apply in this scenario. It evaluates loan applications for a private lender. |
| 3 | Is it listed as high risk (Annex III)? | Yes. Annex III covers AI systems used to evaluate the creditworthiness of natural persons or establish their credit score, other than for detecting financial fraud. |
| 4 | Do other transparency duties apply? | Not the main driver here. The high-risk duties are the focus. |

**Result: High-risk AI system.**

### Roles

| Organization | Role under the Act |
|--------------|-------------------|
| ModelWorks (fictional vendor) | Provider: builds the model and places it on the market |
| Fernhill Credit | Deployer: uses the model to make lending decisions in Ireland and Germany |

### What high-risk means in practice

| Area | What is expected (paraphrased) | Mainly applies to |
|------|-------------------------------|-------------------|
| Risk management system | Identify, assess and reduce risks across the life of the system | Provider |
| Data governance | Training and test data are relevant, representative and checked for bias | Provider |
| Technical documentation | Document how the system works and was tested | Provider |
| Record keeping | The system logs events so decisions can be traced | Provider, deployer keeps logs |
| Transparency | Clear instructions so the deployer uses the system correctly | Provider |
| Human oversight | A person can understand, override and stop the system | Provider designs, deployer operates |
| Accuracy, robustness, cybersecurity | The system performs reliably and resists attacks | Provider |
| Quality management | A documented system for compliance | Provider |
| Use in line with instructions, monitoring, log retention | Deployer uses the system as intended and monitors it | Deployer |
| Fundamental rights impact assessment | Deployers of credit scoring systems assess impact on people's rights before use | Deployer |
| Explanation | People affected by a decision based on a high-risk system can ask for an explanation | Deployer |

### Timing

Under the Digital Omnibus on AI, which entered into force on 27 July 2026, the date for Annex III high-risk obligations moved to 2 December 2027. Confirm current dates before relying on them.

## Part B: United States view

There is no single federal AI law. LendLens decisions would be looked at under existing rules.

| Rule or guidance | Why it matters here |
|------------------|---------------------|
| Equal Credit Opportunity Act and Regulation B | Prohibits discrimination in credit and requires specific reasons when credit is denied |
| Fair Credit Reporting Act | Governs use of credit reports and notices when a report leads to a denial |
| Fair lending (disparate impact) | A model that looks neutral can still treat protected groups unfairly |
| Model risk guidance such as SR 11-7 | Applies where Fernhill or a partner bank is supervised under it |
| State AI and consumer laws | Some states regulate AI in consequential decisions such as lending. Check current status. |

## Part C: Internal risk tier

Fernhill uses four tiers. Tier 1 is the highest.

| Tier | Meaning | Review needed |
|------|---------|---------------|
| 1 | High impact on people or the business | Full review, committee approval, ongoing monitoring |
| 2 | Significant | Standard review, manager and governance sign-off |
| 3 | Limited | Light review |
| 4 | Minimal | Register only |

### Scoring LendLens

| Criterion | Finding | Points to higher tier |
|-----------|---------|----------------------|
| Affects access to credit | Yes | Yes |
| Uses personal and financial data | Yes, including government identifiers | Yes |
| Human in the loop | Yes, for declines and referrals | Reduces risk |
| Third-party vendor | Yes | Yes |
| Used in the EU | Yes, classed as high-risk | Yes |
| Uses generative AI | No | No |

**Result: Tier 1.**

## Part D: Result and next steps

LendLens is classified as high-risk under the EU AI Act and as Tier 1 internally. Next steps: an ISO/IEC 42001 gap assessment, an AI impact assessment, a privacy review, a security review, a vendor review and approval by the AI Governance Committee.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
