# AI Risk Register: LendLens at Fernhill Credit

This register lists the risks of using the LendLens loan scoring model, how serious each one is, what Fernhill will do about it, and who is responsible. It pulls together findings from the earlier pieces:

| Source | What it contributed |
|--------|---------------------|
| [05-impact-assessment](../05-impact-assessment/README.md) | Risks to applicants and society (R01 to R08 and R16) |
| [04-iso-42001-gap-assessment](../04-iso-42001-gap-assessment/README.md) | Governance and vendor risks from the largest gaps (R09 to R15 and R17) |
| [06-crosswalk](../06-crosswalk/README.md) | The EU AI Act and NIST links in the last table |

Everything here is fictional.

## How the ratings work

| Rating | Meaning |
|--------|---------|
| High | Could cause serious harm to applicants or serious legal or financial harm to Fernhill. Needs action before launch |
| Medium | Real concern that needs controls and regular monitoring |
| Low | Minor concern. Existing controls and routine checks are enough |

Before means before the planned actions. After means once the planned actions are in place (the residual risk).

The ratings are judgments, not the result of a formula. A likelihood times impact score fits poorly with AI, because risk changes as data and model behavior change. Each rating reflects the risk, the controls in place, and discussion with senior stakeholders. Fernhill's appetite in this scenario: Medium residual risk is acceptable with monitoring, and High is not.

## The register

| ID | Risk | Before | Response and key actions | Owner | After | Status |
|----|------|--------|--------------------------|-------|-------|--------|
| R01 | A creditworthy applicant is wrongly declined | High | Reduce. Track the share of declines that reviewers reverse and set a review limit | Credit Risk | Medium | Open |
| R02 | A protected group gets worse outcomes, including through proxies such as postal code | High | Reduce. Run fairness testing before launch and monthly monitoring with thresholds | Compliance | Medium | Open |
| R03 | A declined applicant does not understand why | High | Reduce. Plain explanations in all three markets and a clear route to ask for review | Customer Operations | Low | Open |
| R04 | Reviewers rely too heavily on the score | Medium | Reduce. Override rules with recorded reasons, and training on model limits | Head of Underwriting | Low | Open |
| R05 | Applicants with thin credit files are scored unfairly | Medium | Reduce. Test their outcomes and offer manual review | Credit Risk | Medium | Open |
| R06 | Errors in credit bureau data lower a score | Medium | Reduce. Measure data errors and missing values. Re-score when a dispute is fixed | Credit Risk | Low | Open |
| R07 | Personal or identity data is misused or exposed | Medium | Reduce. Data inventory, check that SSN stays out of model inputs, and an annual review | Privacy lead | Low | Open |
| R08 | A loan is approved that the applicant cannot afford | Medium | Reduce. Confirm the affordability check stays separate and cannot be overridden by the model | Credit Risk | Low | Open |
| R09 | No AI policy and no accountable executive, so no one owns the decisions | High | Reduce. Approve an AI policy and name an accountable executive | Chief Risk Officer | Low | Open |
| R10 | The vendor does not provide model documentation, data provenance or training data rights | High | Reduce. Renegotiate the contract to require documentation, provenance records and audit rights | Vendor manager with Legal | Medium | Open |
| R11 | Model performance drifts and no one notices | High | Reduce. Add drift and fairness monitoring with thresholds and named owners | Model risk team | Medium | Open |
| R12 | The vendor changes the model without notice | Medium | Reduce. Contract clause for notice of changes and a revalidation step | Vendor manager with Legal | Low | Open |
| R13 | A serious incident is not reported to the vendor or authorities on time | Medium | Reduce. Define AI incidents, add them to the incident plan and set who reports to whom | Compliance | Low | Open |
| R14 | Fernhill misses its EU AI Act duties by the application date | High | Reduce. Complete the fundamental rights assessment, inform applicants, keep logs and train staff | AI Governance Committee | Medium | Open |
| R15 | Logs are not detailed enough to reconstruct a decision | Medium | Reduce. Record model version and input reference in every log entry | Model risk team | Low | Open |
| R16 | Many lenders use the same vendor model, so one flaw could spread widely | Medium | Accept and monitor. Ask the vendor how it detects problems across customers and review each year | Vendor manager | Medium | Open |
| R17 | Applicants are not told that AI is used in decisions | Medium | Reduce. Publish a plain statement and add it to decision notices | Compliance | Low | Open |

## Where each risk comes from

| ID | Source | Related controls and requirements |
|----|--------|-----------------------------------|
| R01 | Impact assessment | ISO 42001 A.5.4, A.9.2. NIST MAP 5, MEASURE 2 |
| R02 | Impact assessment | A.5.4, A.6.2.4. MEASURE 2. EU AI Act Art. 10, Art. 15 |
| R03 | Impact assessment | A.8.2. MEASURE 2. EU AI Act Art. 26, Art. 86 |
| R04 | Impact assessment | A.9.2, A.4.6. GOVERN 3. EU AI Act Art. 14, Art. 26 |
| R05 | Impact assessment | A.5.4, A.7.4. MAP 5 |
| R06 | Impact assessment | A.7.4. MEASURE 2. EU AI Act Art. 10 |
| R07 | Impact assessment | A.4.3. ISO/IEC 27001. EU AI Act Art. 10. Also a data protection (GDPR) matter |
| R08 | Impact assessment | A.9.2, A.9.4. MAP 1 |
| R09 | Gap assessment | A.2.2, A.2.4, A.3.2. GOVERN 1, GOVERN 2. EU AI Act Art. 17 |
| R10 | Gap assessment | A.6.2.3, A.6.2.7, A.7.3, A.7.5, A.7.6, A.10.2, A.10.3. GOVERN 6, MAP 4. EU AI Act Art. 11, Art. 25 |
| R11 | Gap assessment | A.6.2.6. MEASURE 3, MANAGE 4. EU AI Act Art. 26, Art. 72 |
| R12 | Gap assessment | A.10.2, A.6.2.5. MANAGE 3. EU AI Act Art. 17, Art. 25 |
| R13 | Gap assessment | A.8.3, A.8.4. MANAGE 4. EU AI Act Art. 26, Art. 73 |
| R14 | Gap assessment | A.5.2, A.8.5. GOVERN 1. EU AI Act Art. 4, Art. 26, Art. 27 |
| R15 | Gap assessment | A.6.2.8. MEASURE 3. EU AI Act Art. 12, Art. 26 |
| R16 | Impact assessment | A.10.3. MAP 5, GOVERN 6 |
| R17 | Gap assessment | A.8.5. EU AI Act Art. 26 |

## Summary

| Rating | Before actions | After actions |
|--------|----------------|---------------|
| High | 7 | 0 |
| Medium | 10 | 7 |
| Low | 0 | 10 |
| Total | 17 | 17 |

Seven risks start as High: wrongful declines, unfair outcomes for protected groups, unexplained decisions, no AI policy or owner, vendor documentation gaps, unnoticed drift, and EU AI Act readiness. All of them move to Medium or Low if the planned actions are completed. That is why the launch conditions in the impact assessment match these actions.

## Review

The AI Governance Committee reviews High risks monthly and the rest every quarter. The register is also reviewed when the model changes, a fairness or drift threshold is crossed, complaints rise sharply, or Fernhill adds a product or market.

Most high-risk duties under the EU AI Act are due from 2 December 2027. See [03-risk-classification](../03-risk-classification/README.md) and check the current status.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice. All risks, ratings, owners and facts about Fernhill are invented for the scenario.
