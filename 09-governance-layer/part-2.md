# 9. Governance Layer, Part 2: Data Governance

This document looks at the data behind LendLens at the fictional Fernhill Credit: where it comes from, how old it is, who it represents and what Fernhill should ask its vendor. It builds on [part 1](README.md), which sets out the roles. All names and data are fictional. This is a learning project, not legal advice.

## Why this needs its own page

Earlier pieces found data problems, but they sit in different places. This page brings them together.

| Where | What it found |
|-------|---------------|
| [Use case](../01-use-case/README.md) | LendLens was trained on historical lending data and adjusted using Fernhill's repayment history. The vendor retrains it twice a year |
| [Gap assessment](../04-iso-42001-gap-assessment/part-2.md) | Where ModelWorks got its training data is not known (A.7.3). Training data origin and changes are not tracked (A.7.5). Fernhill has no data inventory of its own for LendLens (A.4.3) |
| [Crosswalk](../06-crosswalk/README.md) | The data governance row shows gaps in provenance and preparation |
| [Risk register](../07-risk-register/README.md) | R10: the vendor does not provide model documentation, data provenance or training data rights. Rated High before treatment |

## Where the data comes from and goes

```mermaid
flowchart TB
    S1["Historical lending data<br/>Source, period and size<br/>not documented"] --> MW["ModelWorks<br/>trains the base model"]
    MW --> ADJ["Model adjusted using<br/>Fernhill repayment history"]
    FH["Fernhill repayment history<br/>Approved loans only"] --> ADJ
    ADJ --> LL["LendLens<br/>scores applications"]
    ID["Identity data such as SSN<br/>Not a model input"] -- "Used to fetch the bureau report" --> AP
    AP["New application data and<br/>credit bureau report"] --> LL
    LL --> UW["Underwriters review<br/>every decline"]
    UW --> DEC["Decision, reasons and logs"]
    DEC --> OUT["Outcomes and complaints"]
    OUT -. "Feeds vendor retraining twice a year" .-> MW

    classDef unknown fill:#fde8e8,stroke:#b04a4a,color:#222
    classDef fern fill:#eef7ee,stroke:#4c8c4a,color:#222
    classDef vendor fill:#e8f0fe,stroke:#4a6fa5,color:#222
    class S1 unknown
    class MW,ADJ vendor
    class FH,ID,AP,LL,UW,DEC,OUT fern
```

Red means unknown, blue is the vendor and green is Fernhill. The one red box is the weak point: Fernhill is relying on a model whose starting data it has never seen.

## What is known and not known

| Question | Today |
|----------|-------|
| Where did the historical lending data come from? | Not known |
| What years does it cover? | Not known |
| How many applicants and outcomes does it include? | Not known |
| Does it include applicants from Ireland and Germany? | Not known |
| What was the model taught to predict? | Not documented. Likely repayment or default on past loans |
| Does ModelWorks have the right to use the data? | Not confirmed |
| Does ModelWorks keep or reuse Fernhill's repayment history? | Not confirmed |
| What data goes into each retrain, and does Fernhill see it first? | Not known |
| Are protected characteristics, or stand-ins such as postal code, tested? | Not confirmed. Flagged in the intake form for a fairness review |

## Problems this can cause

- **Missing declined applicants.** Repayment history only exists for people who were approved. A model that learns from it never sees what would have happened to declined applicants, so it can repeat past approval patterns, including unfair ones.
- **Old data.** If the data covers a different economy, such as low interest rates or a downturn, scores may be less reliable today. Customer behaviour also changes over time.
- **Wrong population.** Data from one country or income group may not represent applicants in Ireland and Germany.
- **Biased labels.** If the outcome the model learned came from past human decisions, past bias can be built in.
- **Proxies.** Postal code and similar inputs can stand in for protected characteristics.
- **Unclear rights.** If the training data was used without a proper legal basis, Fernhill could carry legal and reputation risk even though it did not collect it. Privacy and Legal should review this.
- **Silent change.** A retrain brings in new data. Without notice and testing, the model's behaviour can shift without anyone deciding it should.

## Questions for ModelWorks

| Area | Question | Evidence to ask for |
|------|----------|---------------------|
| Source | Where did the training data come from? Was it ModelWorks' own data, bought data or other lenders' customers? | Data source list and contracts |
| Rights | Did ModelWorks have the legal right to use it, for this purpose? | Licences, consent or lawful basis statement |
| Age and length | What period does it cover, and how recent is the newest data? Does it include different economic conditions? | Data summary with date ranges |
| Size | How many applicants and outcomes does it hold? | Counts by year and product |
| Coverage | Does it represent Fernhill's applicants by country, age, income and other groups? | Coverage tables compared with Fernhill's applicants |
| Labels | What outcome was the model trained to predict, and how were labels made? | Model documentation |
| Bias testing | Were protected characteristics and their stand-ins tested, and what were the results? | Fairness test results |
| Quality | How was the data cleaned, and how are errors and missing values handled? | Data quality report |
| Fernhill's data | Does ModelWorks keep or reuse Fernhill's repayment history for other customers? Where is it stored and for how long? | Contract terms and data processing terms |
| Retraining | What data goes into each retrain, and does Fernhill get notice and test results before the new model goes live? | Change notice process and release notes |
| Documentation | Will ModelWorks provide model documentation and data summaries on request? | Documentation pack and audit rights |

## What good looks like for Fernhill

- A data inventory for LendLens that lists each data set, its source, owner, period, size and rights.
- A vendor data pack from ModelWorks that answers the questions above, reviewed before go-live and again before any retrain.
- Contract terms for provenance records, notice before retraining, limits on reuse of Fernhill data and audit rights.
- Data quality limits for live inputs, with a review triggered when a limit is passed.
- Monitoring of input data and results, not only of model performance.
- Fairness testing on Fernhill's own applicants, including a check on how declined applicants are treated.
- A clear owner for each item, using the roles in part 1.

## Who does what

| Role | Data responsibility |
|------|---------------------|
| Model owner (Credit Risk) | Owns the data inventory for LendLens and the vendor data pack |
| Vendor manager with Legal | Negotiates and enforces provenance, notice and reuse terms |
| Privacy lead | Reviews rights, notices and automated decision rules |
| Technical owner | Runs input data checks, logging and access controls |
| Model risk team | Challenges the data pack and tests the model on Fernhill's data |
| AI Governance Committee | Makes approval depend on the data pack for Tier 1 |

## Where this lines up with the standards

| Standard | What it covers (paraphrased) |
|----------|------------------------------|
| ISO/IEC 42001, Annex A.4.3 and A.7.2 to A.7.6 | Data resources, rules for data use, acquisition, quality, provenance and preparation |
| NIST AI RMF, MAP 2 and MEASURE 2 | Understanding the context and data, and measuring the system, including data quality |
| EU AI Act, Article 10 | Data and data governance for high-risk systems. The main duty sits with the provider |
| EU AI Act, Article 26 | The deployer's duties, including attention to the input data it controls |

Check the wording against the source documents before relying on it.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
