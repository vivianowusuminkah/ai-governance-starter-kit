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

### How the tier is decided

The tier follows impact, not technology. Apply the steps in this order.

**Step 1: automatic Tier 1.** If any of these is true, the use case is Tier 1 and no scoring is needed:

- It makes, or strongly influences, decisions about access to credit, jobs, housing, insurance, education, health care or essential services.
- It is classed as high-risk under the EU AI Act.
- A failure could seriously harm people or put the company in breach of a law or regulator expectation.

**Step 2: otherwise, count the risk factors.** Give one point for each factor that applies:

- Uses personal or sensitive data.
- Affects customers or the public directly, not only staff.
- Its output is acted on with little or no human check.
- Depends on a third-party vendor or model.
- Uses generative AI.
- Is used in more than one country or regulatory region.

| Points | Tier |
|--------|------|
| 4 to 6 | Tier 2 |
| 2 to 3 | Tier 3 |
| 0 to 1 | Tier 4 |

A reviewer can move a use case up a tier with a written reason. Moving one down needs the AI Governance Committee to agree.

### Examples

These examples are fictional and show how the steps work. They are not a list of real Fernhill systems.

| Use case | Step 1 | Points | Tier | Why |
|----------|--------|--------|------|-----|
| LendLens: credit decisions on loan applications | Yes, access to credit and EU high-risk | Not needed | 1 | Decides who gets a loan |
| Resume screening tool that ranks job applicants | Yes, access to jobs | Not needed | 1 | Strongly influences who is hired |
| Card fraud alert tool used in the US and Ireland, analysts review every alert, vendor built | No. Fraud detection is carved out of the EU credit scoring category | 4 (personal data, affects customers, vendor, two regions) | 2 | Significant, but a person decides |
| Staff HR policy question assistant, vendor generative AI, no personal data | No | 3 (little human check, vendor, generative AI) | 3 | Limited impact, answers are guidance only |
| Meeting room booking suggestions, built in-house | No | 0 | 4 | Nothing to review beyond listing it in the inventory |

### Scoring LendLens

| Criterion | Finding | Points to higher tier |
|-----------|---------|----------------------|
| Affects access to credit | Yes | Yes |
| Uses personal and financial data | Yes, including government identifiers | Yes |
| Human in the loop | Yes, for declines and referrals | Reduces risk |
| Third-party vendor | Yes | Yes |
| Used in the EU | Yes, classed as high-risk | Yes |
| Uses generative AI | No | No |

**Result: Tier 1.** Step 1 applies: LendLens affects access to credit and is high-risk under the EU AI Act, so the tier is automatic. The table above shows the factors that support it.

## Part D: Result and next steps

LendLens is classified as high-risk under the EU AI Act and as Tier 1 internally. Next steps: an ISO/IEC 42001 gap assessment, an AI impact assessment, a privacy review, a security review, a vendor review and approval by the AI Governance Committee.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
