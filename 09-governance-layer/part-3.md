# 9. Governance Layer, Part 3: Fairness, Explanation and Human Oversight

This document covers how Fernhill Credit would check that LendLens treats applicants fairly, how a decision can be explained, and what human oversight needs to look like to mean anything. It answers questions 7 and 8 of this project. It uses the roles from [part 1](README.md) and the data findings from [part 2](part-2.md). All names and data are fictional. This is a learning project, not legal advice.

## Start with the question that picks the measure

Ask what a "yes" does to the person. For LendLens, an approval gives the applicant something they want: access to credit. That makes the model **assistive**. The main harm is a wrong "no", where a person who could have repaid is declined. So the first measure to watch is how often qualified applicants in different groups are wrongly declined.

A wrong "yes" matters too. Approving someone into a loan they cannot afford harms them. So false approvals are tracked as a second check.

## Fairness measures in plain language

| Measure | Plain meaning for LendLens | Use it for |
|---------|----------------------------|-----------|
| Approval rate comparison (adverse impact ratio) | Compare approval rates between groups. A group's rate divided by the highest group's rate. Often screened against 0.80, a rule of thumb borrowed from employment law | A quick screen. A gap is a signal to look closer, not proof of unfairness |
| Equal opportunity (false decline rate) | Among applicants who would have repaid, are groups declined at the same rate? | **Primary measure.** It targets the main harm |
| False approval rate | Among applicants who would not have repaid, are groups approved at the same rate? | Secondary check on unaffordable lending |
| Calibration (predictive parity) | When the model says "10 percent risk", do about 10 percent default in every group? | Checks that scores mean the same thing for everyone |
| Equalized odds | Both the false decline rate and the false approval rate match across groups | A strict test. Often not fully reachable at the same time as other measures |

These measures cannot all be met at once when groups have different base rates. That is a known result in the fairness literature. So the AI Governance Committee should choose which measure leads, record why, and accept some trade-off.

**Recommended for LendLens:** equal opportunity leads, the approval rate comparison is the screen, and calibration and false approval rate are checks.

## The fairness check flow

```mermaid
flowchart TD
    A["Choose groups and measures<br/>Committee records the primary measure and why"] --> B["Test on Fernhill's own applicants<br/>Before go-live and again on a schedule"]
    B --> C["Compare results with agreed thresholds"]
    C --> D{"Within thresholds?"}
    D -- "Yes" --> E["Record results<br/>Report to the Model risk team and Committee"]
    D -- "No" --> F["Investigate cause<br/>Data, features, proxies, vendor change"]
    F --> G["Mitigate<br/>Fix data, remove or adjust features,<br/>change thresholds, ask ModelWorks to change the model"]
    G --> H{"Serious or unresolved?"}
    H -- "Yes" --> I["Pause or restrict LendLens<br/>Use the stop triggers in part 1"]
    H -- "No" --> B

    classDef gate fill:#fff4d6,stroke:#b07d00,color:#222
    classDef step fill:#e8f0fe,stroke:#4a6fa5,color:#222
    classDef stop fill:#fde8e8,stroke:#b04a4a,color:#222
    class D,H gate
    class A,B,C,E,F,G step
    class I stop
```

## How the testing works

| Question | Answer |
|----------|--------|
| Who tests | The Model owner runs the tests. The Model risk team reviews them independently. Compliance reviews fair lending results |
| When | Before go-live, after every retrain, and on a regular schedule such as quarterly (example) |
| On what data | Fernhill's own applicants, not only the vendor's test data |
| Which groups | Groups protected under the rules that apply. In the US, the Equal Credit Opportunity Act lists race, color, religion, national origin, sex, marital status, age and receipt of public assistance, among others. In Ireland and Germany, EU and national equality rules apply |
| Who decides thresholds | The AI Governance Committee, on advice from Compliance and the Model risk team |
| What is recorded | Measures, thresholds, results, decisions and actions, kept as evidence |

Example thresholds, for illustration only. Real thresholds need to be set by Fernhill's own experts:

| Check | Example trigger for review |
|-------|---------------------------|
| Adverse impact ratio | Below 0.80 for any group |
| Difference in false decline rates | More than a set number of percentage points between groups |
| Calibration | Observed default rates differ from predicted rates by more than an agreed margin in any group |

## What makes this hard

- **Protected traits are not collected.** The intake form says protected characteristics are not model inputs. That also means Fernhill may not hold the data needed to test them. How to test depends on the region and the law. In the US, lenders often use statistical estimates of group membership. In the EU, rules on special category data limit what can be collected. Privacy and Legal need to decide how testing is done lawfully.
- **Declined applicants have no outcomes.** Fernhill never sees whether a declined person would have repaid, so false decline rates cannot be measured directly. Ways around it include looking at how declined applicants performed on credit elsewhere using bureau data, testing a small controlled sample, and comparing similar approved applicants. This links to the missing declined applicants problem in part 2.
- **Proxies.** Postal code and other inputs can stand in for protected traits. The intake form already flags postal code. Test the model with and without such inputs, and look for less discriminatory ways to reach the same business goal.
- **Small groups.** Some groups are small, so results can swing. Use enough data, report ranges and avoid reading too much into one quarter.
- **Vendor changes.** A retrain can change fairness without notice. Part 2 covers notice and testing terms.

## If a test fails

Options, from cheapest to hardest:

1. **Fix the data.** Rebalance, correct labels or add missing groups. This is pre-processing.
2. **Change the model or training.** Ask ModelWorks to add fairness constraints or retrain. This is in-processing and sits with the vendor.
3. **Adjust the outputs.** Change cut-off scores or review rules for affected groups where the law allows. This is post-processing.
4. **Search for a less discriminatory alternative.** Compare other model versions or feature sets that perform about as well with smaller gaps.
5. **Limit or pause.** Use the stop triggers in part 1 if the issue is serious or unresolved.

## Explaining a decision

| Audience | What they need | How Fernhill provides it |
|----------|----------------|--------------------------|
| Applicant | The main reasons for a decline, in plain words, and how to ask for review | Decline notice with specific reasons. Reasons are tested to make sure they match what drove the score |
| Underwriter | The score, the top factors and their direction | Reviewer screen showing the same reasons the applicant will see |
| Compliance and regulators | How the model works, how it was tested, and a record of each decision | Model documentation from ModelWorks, test results, decision logs kept for the required time |
| Model risk team | Whether explanations are stable and make sense | Periodic checks that reasons line up with real drivers and do not rely on proxies |
| Customer Operations | How to handle a complaint or request for explanation | Script and a route that sends model concerns to the Model owner |

Complaints about decline decisions currently go to the complaints team and are not sent to model review (gap A.3.3 in the gap assessment). Routing them to the Model owner closes that gap and gives monitoring a useful signal.

## Human oversight that means something

The design says human reviewers check every decline. That is only useful if the review is real. Some risks and some safeguards:

- **Rubber stamping.** Reviewers may agree with the model almost every time. Track the override rate. Near zero is a warning sign. A very high rate may mean the model is not fit for use.
- **Authority.** Reviewers need the power to overturn a decline without penalty and a place to record why.
- **Information.** Reviewers need to see reasons and the main data behind the score, not only the score.
- **Training.** Reviewers need training on how the model works, where it is weak and how bias can show up. EU AI Act Article 4 asks for AI literacy for the people who work with AI systems.
- **Time.** Review volumes and targets should leave room to think.
- **Sampling.** The Business owner samples reviewed declines. Compliance checks outcomes by group.
- **Escalation.** Reviewers know how to raise a concern, and it reaches the Model owner and Compliance.

Under EU data protection law, people have rights around decisions made only by automated means that significantly affect them. A 2023 ruling by the EU Court of Justice ([case C-634/21](https://curia.europa.eu/jcms/jcms/p1_4213242/en)) involving a German credit scoring agency treated the score itself as an automated decision where lenders rely on it heavily. Some lawyers read the ruling narrowly. That makes real human review important for Fernhill's German customers. Check the current law with Legal.

## Who does what

| Role | Responsibility |
|------|----------------|
| Model owner (Credit Risk) | Runs fairness tests, keeps results, raises issues |
| Model risk team | Independently reviews tests, explanation quality and override patterns |
| Compliance | Reviews fair lending results and decline notices, leads regulator contact |
| Privacy lead and Legal | Decide how protected traits can be handled lawfully for testing |
| Human reviewers | Review declines, override where justified, record reasons |
| Customer Operations | Route complaints and explanation requests to the Model owner |
| Vendor manager | Obtains fairness documentation and retrain notices from ModelWorks |
| AI Governance Committee | Chooses the primary measure, sets thresholds, decides on pause or release |

## Where this lines up with the standards

| Standard | What it covers (paraphrased) |
|----------|------------------------------|
| ISO/IEC 42001, Annex A.5 and A.8 | Assessing the impact of AI on people, and giving information to the people affected |
| NIST AI RMF, MEASURE 2 and MAP 3 | Evaluating fairness, bias and explainability, and defining human oversight |
| EU AI Act, Articles 10, 13, 14 and 86 | Bias examination in data, transparency, human oversight and the right to an explanation |
| EU data protection law | Rights around automated decisions |
| US fair lending rules (ECOA, Regulation B) | No discrimination in credit and specific reasons for denial |

Check the wording against the source documents before relying on it.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
