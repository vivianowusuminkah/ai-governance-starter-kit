# 9. Governance Layer, Part 5: Delivery Plan, Go-Live Decision and the Combined View

This document pulls the whole kit together. It sets out a delivery plan for closing the gaps, answers the last project question (should LendLens go live?), and shows how the frameworks, the pieces of this kit and the decision fit. It builds on parts [1](README.md) to [4](part-4.md). All names and data are fictional. This is a learning project, not legal advice.

## Delivery plan

The [gap assessment](../04-iso-42001-gap-assessment/part-2.md) set six priority actions. Parts 1 to 4 add data, fairness and security work. This plan puts them in one sequence with owners and a decision gate at the end of each phase.

| Phase | Timing | Work | Main owners | Gate to pass |
|-------|--------|------|-------------|--------------|
| 1. Foundations | First 30 days | Approve an AI policy and name the Chief Risk Officer as accountable executive. Confirm the roles in part 1. Send the data questions in part 2 to ModelWorks. Start the security review in part 4 | Chief Risk Officer, Vendor manager, Information security lead | Policy approved, executive named, vendor questions sent |
| 2. Assess | Days 31 to 60 | Set up the impact assessment process and complete it for LendLens. Choose the fairness measure and thresholds in part 3. Finish the security review and the data inventory | AI Governance Committee, Model owner, Model risk team | Assessments done, thresholds agreed, no unresolved High security findings |
| 3. Build controls | Days 61 to 90 | Renegotiate the ModelWorks contract for roles, documentation, data provenance, audit rights, security terms and change notice. Add fairness and drift monitoring with thresholds and add model version to logs. Run fairness tests on Fernhill's applicants | Vendor manager with Legal, Model risk team | Contract signed, monitoring live, fairness results within thresholds |
| 4. Prepare to operate | Days 91 to 120 | Tell applicants that AI is used and explain decisions. Add AI incidents to the incident and reporting plans and run an exercise. Set override rules and train reviewers | Compliance, Customer Operations, Head of Underwriting | Notices live, exercise done, reviewers trained |
| 5. Operate and improve | Ongoing | Quarterly fairness tests, a data and validation check before every retrain, annual validation, internal audit of the framework | Model owner, Model risk team, Internal Audit | Annual management review |

```mermaid
flowchart LR
    P1["1. Foundations<br/>Days 1 to 30"] --> G1{"Gate 1"}
    G1 --> P2["2. Assess<br/>Days 31 to 60"] --> G2{"Gate 2"}
    G2 --> P3["3. Build controls<br/>Days 61 to 90"] --> G3{"Gate 3"}
    G3 --> P4["4. Prepare to operate<br/>Days 91 to 120"] --> G4{"Go-live decision<br/>AI Governance Committee"}
    G4 --> P5["5. Operate and improve<br/>Quarterly tests, retrain gate,<br/>annual review"]
    P5 -- "Trigger or finding" --> P2

    classDef gate fill:#fff4d6,stroke:#b07d00,color:#222
    classDef step fill:#e8f0fe,stroke:#4a6fa5,color:#222
    class G1,G2,G3,G4 gate
    class P1,P2,P3,P4,P5 step
```

## Delivery risks and dependencies

| Type | Item | What to do |
|------|------|------------|
| Dependency | ModelWorks must supply data and security evidence | Escalate through the Vendor manager. Record a risk acceptance if it is late |
| Dependency | Legal and Privacy must settle how protected traits can be handled for testing | Ask early, because it shapes the fairness plan |
| Risk | Findings from the vendor pack may force a change to the model | Keep a decision ready on pausing, restricting or replacing |
| Risk | Reviewers are told to review every decline but have no time | Agree review volumes and sampling with the Head of Underwriting |
| Assumption | Fernhill can obtain bureau performance data on declined applicants | Confirm with the bureau contract |
| Issue | No accountable executive today (risk R09) | Closed in Phase 1 |

## Should LendLens go live?

This answers question 11. The [impact assessment](../05-impact-assessment/README.md) concluded that LendLens may go live only with five conditions:

1. Fairness testing is done before launch and repeated on a schedule.
2. Explanations and a route to ask for human review are in place in all three markets.
3. Reviewer override rules and training are in place.
4. The ModelWorks contract covers documentation, data provenance, audit rights and change notice.
5. Monitoring for drift and fairness is running, with named owners for each threshold.

The later parts of the governance layer suggest three more conditions. They are proposals for the AI Governance Committee. If the committee agrees, the impact assessment would be updated.

6. ModelWorks has supplied a data pack covering source, period, size, coverage and rights for the training data, or the Committee has recorded a risk acceptance for what is missing (part 2).
7. The security review is complete and no High finding is open (part 4).
8. AI incidents are defined and the incident plan has been exercised (part 4).

**Recommendation: go live with conditions.** All eight conditions must be met before launch. The one flexible point is condition 6: if ModelWorks cannot supply every item in the data pack, the Chief Risk Officer can record a written risk acceptance for what is missing. The other conditions should not be waived.

## The combined view

The diagram shows how the frameworks and disciplines behind this kit connect to its pieces and to the decision.

```mermaid
flowchart LR
    subgraph F["Frameworks and disciplines"]
        G["AI governance<br/>Principles, EU AI Act, fair lending"]
        M["ISO/IEC 42001<br/>AI management system"]
        S["ISO/IEC 27001<br/>Information security"]
        E["GRC engineering<br/>Evidence pulled from systems"]
        P["Program delivery<br/>Plans, gates, RAID"]
    end
    subgraph K["This kit"]
        K1["Pieces 1 to 3<br/>Use case, intake, classification"]
        K2["Pieces 4 to 7<br/>Gap, impact, crosswalk, risk register"]
        K3["Piece 8<br/>Lifecycle flow"]
        K4["Piece 9<br/>Roles, data, fairness,<br/>security, delivery"]
    end
    D{"AI Governance Committee<br/>Go live with conditions"}

    G --> K1
    G --> K4
    M --> K2
    M --> K3
    S --> K4
    E -. "Possible next step" .-> K2
    P --> K3
    P --> K4
    K1 --> K2 --> K3 --> K4 --> D

    classDef gate fill:#fff4d6,stroke:#b07d00,color:#222
    classDef step fill:#e8f0fe,stroke:#4a6fa5,color:#222
    classDef fw fill:#eef7ee,stroke:#4c8c4a,color:#222
    class D gate
    class K1,K2,K3,K4 step
    class G,M,S,E,P fw
```

## What a real organization would do differently

- Use real evidence, such as exports of access lists, configurations and decision logs, instead of facts written for a scenario.
- Test the model on real data and measure fairness with real results.
- Take advice from lawyers on the law that applies in each market and on how to handle protected traits.
- Put owners, dates and service levels into a tracked plan.

## Possible next step

A small set of synthetic evidence files, such as a LendLens decision log and a model inventory entry, with a script that checks them against selected controls. This is the idea already noted in the gap assessment.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
