# 8. AI Lifecycle and Governance Flow: LendLens

This document shows how an AI use case moves through governance at the fictional Fernhill Credit, from the first idea to retirement. It ties together the pieces already in this kit. All names and data are fictional. This is a learning project, not legal advice.

## The flow

The diagram renders on GitHub. Yellow shapes are decisions, blue boxes are steps and green is the light path for low-risk tools.

```mermaid
flowchart TD
    A["1. Intake<br/>Business owner submits the intake form"] --> B["2. Classify<br/>EU AI Act class and internal tier"]
    B --> C{"Internal tier?"}
    C -- "Tier 1" --> D["3a. Full review<br/>Impact assessment, privacy,<br/>security, vendor review,<br/>gap check, risk register"]
    C -- "Tier 2" --> E["3b. Standard review<br/>Core checks and<br/>risk register entry"]
    C -- "Tier 3 or 4" --> F["3c. Light review<br/>or register only"]
    D --> G["4. Validate and test<br/>Fairness, accuracy,<br/>explanation checks"]
    E --> G
    F --> H
    G --> H{"5. Approval<br/>Tier 1: AI Governance Committee<br/>Tier 2: manager and governance sign-off<br/>Tier 3: manager sign-off"}
    H -- "Reject or send back" --> A
    H -- "Approve, with conditions if needed" --> I["6. Operate<br/>Human review, logging,<br/>use within instructions"]
    I --> J["7. Monitor<br/>Drift, fairness, complaints,<br/>incidents, KRIs"]
    J --> K{"Trigger?<br/>Model change, threshold crossed,<br/>complaint spike, new market"}
    K -- "No" --> J
    K -- "Yes" --> L["8. Re-review<br/>Update assessments and register,<br/>revalidate, re-approve"]
    L --> H
    J --> M["9. Retire<br/>Switch off, keep records,<br/>update inventory"]

    classDef gate fill:#fff4d6,stroke:#b07d00,color:#222
    classDef step fill:#e8f0fe,stroke:#4a6fa5,color:#222
    classDef light fill:#eef7ee,stroke:#4c8c4a,color:#222
    class C,H,K gate
    class A,B,D,E,G,I,J,L,M step
    class F light
```

## The stages

| Stage | What happens | Evidence kept | Where it lives in this kit |
|---|---|---|---|
| 1. Intake | The business owner describes the use case, data, vendor and people affected | Completed intake form | [Intake form](../02-intake-form/README.md) |
| 2. Classify | The use case gets an EU AI Act class and an internal tier from 1 to 4, using the tiering rule and examples in piece 3 | Classification record | [Risk classification](../03-risk-classification/README.md) |
| 3. Review | Depth depends on the tier. Tier 1 gets the full set of reviews. Lower tiers get less | Impact assessment, gap assessment, risk register entries | [Gap assessment](../04-iso-42001-gap-assessment/README.md), [impact assessment](../05-impact-assessment/README.md), [risk register](../07-risk-register/README.md) |
| 4. Validate and test | Check accuracy, fairness and explanations before go-live | Test results and sign-off notes | [Impact assessment](../05-impact-assessment/README.md) |
| 5. Approval | The approver is set by the tier. Conditions and exceptions are written down | Decision record with conditions | [Risk classification](../03-risk-classification/README.md) |
| 6. Operate | People use the system as intended. Humans review every decline. Logs are kept | Decision logs, review records | [Crosswalk](../06-crosswalk/README.md) |
| 7. Monitor | Watch drift, fairness measures, complaints and incidents against agreed thresholds | Monitoring reports, KRIs, incident log | [Risk register](../07-risk-register/README.md) |
| 8. Re-review | A trigger sends the use case back for a fresh look and a new approval | Updated assessments and register | [Gap assessment](../04-iso-42001-gap-assessment/README.md) |
| 9. Retire | The system is switched off, records are kept and the inventory is updated | Retirement record | [Crosswalk](../06-crosswalk/README.md) |

## Reading the diagram for LendLens

LendLens is high-risk under the EU AI Act and Tier 1 internally, so it follows the full path: full review, validation, then approval by the AI Governance Committee. After go-live it sits in the monitor loop. Any trigger, such as a model update from ModelWorks, a fairness measure moving past its threshold or a rise in complaints, sends it back to re-review and approval.

## Why there are loops

AI systems change after they go live. Data shifts, vendors push updates and the people affected change. A one-time approval is not enough, so the flow has two loops: a rejected use case goes back to intake, and a monitored system goes back to approval when a trigger fires. This lines up with the lifecycle thinking in ISO/IEC 42001, the Manage function in the NIST AI RMF and the post-market monitoring and logging expectations in the EU AI Act. The [crosswalk](../06-crosswalk/README.md) shows the detail.

## Limits of this flow

This is a simplified teaching flow. A real organization would add named owners, service levels for each stage, a records retention schedule and links to its own policies. The roles behind each stage are set out in piece 9.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
