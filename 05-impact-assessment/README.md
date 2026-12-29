# AI Impact Assessment: LendLens at Fernhill Credit

This assessment looks at how the LendLens loan scoring model could affect people and society, and what Fernhill should do about it. It is the sample output of the impact assessment process that the [gap assessment](../04-iso-42001-gap-assessment/README.md) found missing (ISO/IEC 42001 controls A.5.2 to A.5.5).

It also does the job of two other assessments that regulators expect for a system like this:

| Rule | What it asks for |
|------|------------------|
| EU AI Act, fundamental rights impact assessment | Deployers of high-risk credit scoring systems assess the effect on people's rights before use. Check current timing in [03-risk-classification](../03-risk-classification/README.md) |
| GDPR, data protection impact assessment | Needed when profiling or automated decisions significantly affect people |

Everything in this document is fictional.

## 1. The system in brief

LendLens scores personal loan applications (2,000 to 35,000) in the US, Ireland and Germany. It recommends approve, decline or refer. A human reviews every decline and every referral. Details are in [01-use-case](../01-use-case/README.md) and [02-intake-form](../02-intake-form/README.md).

## 2. Who is affected

| Group | How they are affected |
|-------|-----------------------|
| Loan applicants | A score shapes whether they get credit, and on what terms |
| Applicants who are declined | They lose access to money they may need and must understand why |
| Groups protected by law | Their outcomes could differ from others for reasons tied to protected traits |
| People with thin credit files | Young people, recent arrivals and others with little history may be scored unfairly |
| Underwriters | They may rely too much on the score or feel unable to override it |
| Fernhill | It carries legal, financial and reputation risk if the model is wrong |

## 3. Impacts on individuals and groups (A.5.4)

Severity is rated Low, Medium or High before controls and after the planned controls.

| Impact | Who | Before | Existing control | Further action | After |
|--------|-----|--------|------------------|----------------|-------|
| Wrongful decline of a creditworthy applicant | Applicants | High | A human reviews every decline | Track the rate of declines reversed by reviewers. Set a review limit | Medium |
| Unfair outcomes for a protected group, including through proxies such as postal code | Protected groups | High | Annual fair lending test | Add fairness testing before launch and monthly monitoring with thresholds | Medium |
| Decision not explained clearly | Applicants | High | US decline notices list main reasons | Add plain explanations for Irish and German applicants and a clear way to ask for review | Low |
| Over-reliance on the score by reviewers | Applicants, underwriters | Medium | Reviewers follow a written procedure | Write override rules, record reasons for overrides, train reviewers | Low |
| Thin file applicants scored poorly | Young people, recent arrivals | Medium | None | Test outcomes for thin file applicants. Offer manual review for them | Medium |
| Errors in credit bureau data lower a score | Applicants | Medium | Applicants can dispute bureau data | Measure data errors and missing values. Re-score when a dispute is fixed | Low |
| Misuse of personal data, including identity data | Applicants | Medium | SSN is collected for identity and credit checks but is not a model input | Write this down in a data inventory and check it each year | Low |
| Approval of a loan the person cannot afford | Applicants | Medium | Affordability check outside the model | Confirm the model does not override the affordability check | Low |

## 4. Wider effects on society (A.5.5)

| Impact | Why it matters | Action |
|--------|----------------|--------|
| Access to credit across communities | If the model quietly shuts out a community, that harm adds up across thousands of decisions | Review approval rates by region and group each quarter |
| Many lenders using the same vendor model | A flaw in one model could affect many lenders at the same time | Ask ModelWorks how it detects and fixes problems across all customers |
| Trust in automated lending | People may lose trust if they do not know AI is involved | Publish a plain statement about AI use and human review |

## 5. Rights involved

The main rights at stake are non-discrimination, protection of personal data, the right to an explanation and the right to challenge a decision, and consumer protection.

## 6. Overall result and conditions

Impact before controls: **High**. Impact if the planned controls are in place: **Medium**.

LendLens may go live only with these conditions:

1. Fairness testing is done before launch and repeated on a schedule.
2. Explanations and a route to ask for human review are in place in all three markets.
3. Reviewer override rules and training are in place.
4. The ModelWorks contract covers documentation, data provenance, audit rights and change notice.
5. Monitoring for drift and fairness is running, with named owners for each threshold.

## 7. Approval and review

| Role | Decision |
|------|----------|
| Model owner, Credit Risk | Prepared the assessment |
| Compliance | Reviewed legal and fairness points |
| Privacy lead | Reviewed data protection points |
| AI Governance Committee | Approved launch with conditions |

Review this assessment at least once a year, and sooner if any of these happen: the model is updated, a fairness or drift threshold is crossed, complaints about decisions rise sharply, or Fernhill adds a new product or market.

The risks found here feed the risk register (piece 7).

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice. All facts about Fernhill are invented for the scenario.
