# 9. Governance Layer, Part 1: Roles and Three Lines of Defense

This document sets out who does what for LendLens at the fictional Fernhill Credit, who can approve, pause or stop it, and how the three lines of defense check each other. It answers questions 4 and 5 of this project. All names and data are fictional. This is a learning project, not legal advice.

The governance layer has five parts: this one, [data governance](part-2.md), [fairness, explanation and human oversight](part-3.md), [information security (ISO/IEC 27001)](part-4.md) and the [delivery plan, go-live decision and combined view](part-5.md).

## Why this layer exists

Earlier pieces found a gap against ISO/IEC 42001 control A.3.2: AI roles are named in the intake form, but there is no named accountable executive and no written role description. This piece proposes a fix. The roles below are a target state for Fernhill, not a description of what exists today.

## Roles

| Role | Line | What they do for LendLens |
|------|------|---------------------------|
| Business owner (for example the Head of Underwriting) | First | Owns the lending outcome. Requests approval, accepts conditions, answers for results |
| Model owner (in Credit Risk) | First | Owns the model's performance, monitors it and requests changes from ModelWorks |
| Technical owner | First | Runs the integration, logging, access controls and releases |
| Information security lead | First | Runs security controls for the lending platform and the vendor integration, leads the security review and works with the Chief Risk Officer's team on oversight |
| Human reviewers (underwriters) | First | Review every decline and referral. Can override the model and record why |
| Vendor manager (with Legal) | First | Manages the ModelWorks contract, documentation, change notices and audit rights |
| Customer Operations | First | Handles complaints and explanation requests and passes model concerns on |
| Model risk team | Second | Independently validates the model and challenges the model owner's evidence |
| Compliance | Second | Checks fair lending and consumer rules, leads regulator contact |
| Privacy lead | Second | Reviews data use, privacy notices and automated decision rights |
| Chief Risk Officer | Second | Proposed accountable executive for AI risk. Chairs or sponsors the AI Governance Committee |
| AI Governance Committee | Both lines | Decision forum for Tier 1 use cases. Approves, approves with conditions or rejects |
| Internal Audit | Third | Gives independent assurance on the whole framework and reports to the board |
| Board risk committee | Oversight | Sets risk appetite and receives reports on material AI risks |

ModelWorks is the vendor and sits outside Fernhill's lines of defense. Fernhill controls its risk through the vendor manager, the contract and its own testing.

## Who can approve, pause or stop LendLens

| Decision | Who decides | Who is consulted | Who is told |
|----------|-------------|------------------|-------------|
| Go live (Tier 1) | AI Governance Committee | Model risk team, Privacy lead, Compliance, Information security lead, Legal, Vendor manager | Chief Risk Officer, board risk committee |
| Approve with conditions | AI Governance Committee, which names an owner and a date for each condition | The people who must meet the conditions | Business owner |
| Material model change from ModelWorks | AI Governance Committee, after the Model risk team validates the change | Model owner, Technical owner, Vendor manager | Compliance |
| Accept a residual risk | The risk owner for Low and Medium. Chief Risk Officer for High | Second line reviewer | AI Governance Committee |
| Pause LendLens | Any of the Model owner, Chief Risk Officer or Head of Compliance, immediately when a stop trigger is met | Business owner | AI Governance Committee within one business day |
| Resume after a pause | AI Governance Committee | Model risk team, owner of the cause | Board risk committee if the pause was material |
| Retire LendLens | AI Governance Committee | Business owner, Vendor manager, Privacy lead | Internal Audit, board risk committee |

Examples of stop triggers: a fairness measure past its agreed threshold, a security incident that affects model inputs, ModelWorks pushing an untested update, or a spike in complaints about declines. The list should be written into the monitoring plan.

## The three lines of defense

The three lines of defense is a way to split risk work so that the people who take a risk are not the only ones checking it.

| Line | Purpose | For LendLens |
|------|---------|--------------|
| First | Owns and manages the risk day to day | Operates the model, reviews declines, monitors performance, manages the vendor, handles complaints |
| Second | Sets the rules and challenges the first line independently | Validates the model, sets fairness and privacy rules, reviews monitoring and reports to the Chief Risk Officer |
| Third | Gives independent assurance to the board | Audits whether the first and second lines work as described |

The third line does not report to or through the first or second line. It reports directly to the board risk committee, and it does not design or run controls. That separation is what makes its assurance independent.

```mermaid
flowchart BT
    BD["Board risk committee<br/>Sets risk appetite and receives reports"]
    L3["THIRD LINE: independent assurance<br/>Internal Audit"]
    L2["SECOND LINE: sets rules and challenges<br/>Chief Risk Officer, Model risk team,<br/>Compliance, Privacy lead"]
    L1["FIRST LINE: owns the risk<br/>Business owner, Model owner in Credit Risk, Technical owner,<br/>Human reviewers, Vendor manager, Customer Operations"]
    AGC{{"AI Governance Committee<br/>Decision forum with members from the first and second lines"}}

    L1 -- "Reports risks, issues and metrics" --> L2
    L2 -- "Challenges, validates and reports" --> BD
    L3 -- "Audits both lines and reports independently" --> BD
    L1 -- "Requests approval" --> AGC
    L2 -- "Advises and reviews" --> AGC
    AGC -- "Escalates material risks" --> BD

    classDef gate fill:#fff4d6,stroke:#b07d00,color:#222
    classDef first fill:#eef7ee,stroke:#4c8c4a,color:#222
    classDef second fill:#e8f0fe,stroke:#4a6fa5,color:#222
    classDef third fill:#f3e8fe,stroke:#7a4fa5,color:#222
    class AGC gate
    class L1 first
    class L2 second
    class L3 third
```

## Where the committee sits

The AI Governance Committee is not a line of defense. It is a forum where the first and second lines meet, so that no one approves their own work. Its members come from both lines. The staff who run the committee's process, such as the agenda, minutes and tracking of conditions, can sit in either line depending on the company. Under the Chief Risk Officer they are second line. Under technology or a data office they are first line.

Either setup works if these rules hold:

- The people who request an approval do not vote on their own request.
- The second line can challenge, and its disagreement is recorded in the minutes. An unresolved High risk goes to the Chief Risk Officer and the board risk committee.
- Internal Audit stays outside the committee as the third line. It may observe, but it does not vote and it reports to the board risk committee.
- Every decision records the conditions, the owner and date for each one, and any dissent.

In interviews, a short way to say it is: the committee is not a fourth line, it is where the first and second lines meet to decide.

## Who reviews whom

| Step | Who does it | Who checks it |
|------|-------------|---------------|
| ModelWorks builds and tests the model | ModelWorks (vendor) | Vendor manager reviews documentation. Model owner runs acceptance tests |
| Model owner confirms the model fits Fernhill's lending | First line | Model risk team validates independently before go-live and again at least once a year (example frequency) |
| Underwriters review declines | First line | Business owner samples reviews. Compliance checks fair lending outcomes |
| Monitoring of drift, fairness and complaints | First line | Second line reviews reports and challenges thresholds |
| Committee approval and conditions | AI Governance Committee | Internal Audit tests that decisions and conditions were followed |
| The whole framework | First and second lines | Internal Audit, on a risk-based cycle, with results to the board risk committee |

## Common mistakes this design avoids

- **The committee is not a fourth line.** It is a decision forum. Its members still answer to their own lines.
- **The model owner cannot validate their own model.** Independent validation stays with the Model risk team.
- **Credit Risk owning the model is a first-line arrangement.** The independence comes from the Model risk team, not from the model owner's department.
- **Internal Audit does not vote on the committee.** It may observe, but it needs to stay independent so it can audit the committee's decisions later.
- **The second line does not build or run the model.** Its job is to set rules and challenge.

## Where this lines up with the standards

| Standard | What it asks for (paraphrased) |
|----------|--------------------------------|
| ISO/IEC 42001, clause 5.3 and Annex A.3.2 | Roles, responsibilities and authorities for AI are assigned and communicated |
| NIST AI RMF, GOVERN 2 | Accountability structures are in place so that the right teams are empowered and trained |
| EU AI Act, Articles 14 and 26 | Human oversight is designed in and assigned by the deployer to people with the competence, training and authority to do it |

Check the wording against the source documents before relying on it.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
