# 8. AI Lifecycle and Governance Flow: LendLens

This document shows how an AI use case moves through governance at the fictional Fernhill Credit, from the first idea to retirement. It ties together the pieces already in this kit. All names and data are fictional. This is a learning project, not legal advice.

## The flow

The diagram renders on GitHub. Yellow shapes are decisions, blue boxes are steps, green is the light path for low-risk tools and red is the data and vendor step. This is Fernhill's own governance flow. Frameworks name the lifecycle stages differently, so a table below shows how the steps line up.

```mermaid
flowchart TD
    A["1. Intake<br/>Business owner submits the intake form"] --> B["2. Classify<br/>EU AI Act class and internal tier"]
    B --> C{"Internal tier?"}
    C -- "Tier 1" --> D["3a. Full review<br/>Impact assessment, privacy,<br/>security, gap check, risk register"]
    C -- "Tier 2" --> E["3b. Standard review<br/>Core checks and<br/>risk register entry"]
    C -- "Tier 3 or 4" --> F["3c. Light review<br/>or register only"]
    D --> DV["4. Data and vendor due diligence<br/>Data source, age and coverage, rights,<br/>labels, quality, vendor documentation"]
    E --> DV
    DV --> G["5. Validate and test<br/>Accuracy, fairness, explanations,<br/>tested on Fernhill's own data"]
    F --> H
    G --> H{"6. Approval<br/>Tier 1: AI Governance Committee<br/>Tier 2: manager and governance sign-off<br/>Tier 3: manager sign-off"}
    H -- "Reject or send back" --> A
    H -- "Approve, with conditions if needed" --> I["7. Operate<br/>Human review, logging,<br/>use within instructions"]
    I --> J["8. Monitor<br/>Results, input data quality, drift,<br/>fairness, complaints, incidents"]
    J --> K{"Trigger?<br/>Vendor retrain, model change,<br/>threshold crossed, complaint spike, new market"}
    K -- "No" --> J
    K -- "Yes" --> L["9. Re-review<br/>Update assessments and register,<br/>repeat the data check"]
    L --> DV
    J --> M["10. Retire<br/>Switch off, keep records,<br/>update inventory"]

    classDef gate fill:#fff4d6,stroke:#b07d00,color:#222
    classDef step fill:#e8f0fe,stroke:#4a6fa5,color:#222
    classDef light fill:#eef7ee,stroke:#4c8c4a,color:#222
    classDef data fill:#fde8e8,stroke:#b04a4a,color:#222
    class C,H,K gate
    class A,B,D,E,G,I,J,L,M step
    class F light
    class DV data
```

## The stages

| Stage | What happens | Evidence kept | Where it lives in this kit |
|---|---|---|---|
| 1. Intake | The business owner describes the use case, data, vendor and people affected | Completed intake form | [Intake form](../02-intake-form/README.md) |
| 2. Classify | The use case gets an EU AI Act class and an internal tier from 1 to 4, using the tiering rule and examples in piece 3 | Classification record | [Risk classification](../03-risk-classification/README.md) |
| 3. Review | Depth depends on the tier. Tier 1 gets the full set of reviews. Lower tiers get less | Impact assessment, gap assessment, risk register entries | [Gap assessment](../04-iso-42001-gap-assessment/README.md), [impact assessment](../05-impact-assessment/README.md), [risk register](../07-risk-register/README.md) |
| 4. Data and vendor due diligence | Find out where the training and input data came from, how old it is, who it represents, what rights exist and how it was prepared. Ask the vendor for evidence | Data inventory, vendor data pack, contract terms | [Data governance](../09-governance-layer/part-2.md) |
| 5. Validate and test | Check accuracy, fairness and explanations before go-live, using Fernhill's own data | Test results and sign-off notes | [Impact assessment](../05-impact-assessment/README.md) |
| 6. Approval | The approver is set by the tier. Conditions and exceptions are written down | Decision record with conditions | [Roles and decision rights](../09-governance-layer/README.md) |
| 7. Operate | People use the system as intended. Humans review every decline. Logs are kept | Decision logs, review records | [Crosswalk](../06-crosswalk/README.md) |
| 8. Monitor | Watch results, input data quality, drift, fairness measures, complaints and incidents against agreed thresholds | Monitoring reports, KRIs, incident log | [Risk register](../07-risk-register/README.md) |
| 9. Re-review | A trigger sends the use case back for a fresh look. The data check is repeated, then the system is revalidated and re-approved | Updated assessments and register | [Gap assessment](../04-iso-42001-gap-assessment/README.md) |
| 10. Retire | The system is switched off, records are kept and the inventory is updated | Retirement record | [Crosswalk](../06-crosswalk/README.md) |

## How the steps line up with other lifecycles

There is no single standard AI lifecycle. The table is a guide, not an official match. Check each source for its own wording.

| Fernhill step | AIGP lifecycle (IAPP) | NIST AI RMF lifecycle | ISO/IEC 42001 |
|---|---|---|---|
| 1. Intake, 2. Classify | Planning | Plan and design | A.6.2 requirements |
| 3. Review | Design | Plan and design | A.6.2 design |
| 4. Data and vendor due diligence | Data collection, data preparation, model building or selection | Collect and process data, build and use model | A.7 data for AI systems, A.10 third parties |
| 5. Validate and test | Testing, evaluation, verification and validation | Verify and validate | A.6.2 verification and validation |
| 6. Approval | Deployment | Deploy and use | A.6.2 deployment |
| 7. Operate, 8. Monitor, 9. Re-review | Ongoing monitoring and maintenance | Operate and monitor | A.6.2 operation, monitoring and event logs |
| 10. Retire | Retirement and decommissioning | Not a stage in the lifecycle figure. Decommissioning is covered in GOVERN 1.7 and MANAGE 4.1 | Not shown as its own stage |

## Reading the tiers

The tier decides how deep the review goes. Piece 3 has a step by step rule and five fictional examples that show how a use case lands in Tier 1, 2, 3 or 4. See [How the tier is decided](../03-risk-classification/README.md).

## Reading the diagram for LendLens

LendLens is high-risk under the EU AI Act and Tier 1 internally, so it follows the full path: full review, data and vendor due diligence, validation, then approval by the AI Governance Committee. The data step matters here because Fernhill did not build the model and has not seen its training data. After go-live it sits in the monitor loop. Any trigger, such as the twice-yearly retrain by ModelWorks, a fairness measure moving past its threshold or a rise in complaints, sends it back to re-review. Because a retrain brings in new data, re-review repeats the data check before the model is revalidated and approved again.

## Why there are loops

AI systems change after they go live. Data shifts, vendors push updates and the people affected change. A one-time approval is not enough, so the flow has two loops: a rejected use case goes back to intake, and a monitored system goes back through data checks, validation and approval when a trigger fires. This lines up with the lifecycle thinking in ISO/IEC 42001, the Manage function in the NIST AI RMF and the post-market monitoring and logging expectations in the EU AI Act. The [crosswalk](../06-crosswalk/README.md) shows the detail.

## Limits of this flow

This is a simplified teaching flow. A real organization would add named owners, service levels for each stage, a records retention schedule and links to its own policies. The roles behind each stage are set out in [piece 9](../09-governance-layer/README.md).

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
