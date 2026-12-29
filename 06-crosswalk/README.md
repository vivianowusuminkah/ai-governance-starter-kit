# Crosswalk: ISO/IEC 42001, NIST AI RMF and the EU AI Act

This crosswalk shows how one governance activity at Fernhill Credit lines up across three frameworks. The goal is to run one process that satisfies all three, instead of three separate ones.

It uses the LendLens loan scoring model from [01-use-case](../01-use-case/README.md). The last column links back to the ratings in the [gap assessment](../04-iso-42001-gap-assessment/README.md).

## The three frameworks in one line each

| Framework | What it is | Binding? |
|-----------|------------|----------|
| ISO/IEC 42001 | A standard for running an AI management system. Organizations can be audited against it and certified | Voluntary, unless a contract requires it |
| NIST AI Risk Management Framework | A guide with four functions: Govern, Map, Measure and Manage | Voluntary |
| EU AI Act | A law. Rules for high-risk systems split between providers (here ModelWorks) and deployers (here Fernhill) | Binding in the EU |

## How to read the table

Each row is a governance theme. The framework columns point to where that theme appears. ISO references are to clauses and Annex A controls. NIST references are to categories, such as GOVERN 1. EU references are to articles.

The mappings are approximate. The frameworks overlap, but they do not match one to one, and this table is my own reading of them.

This table covers the rules for high-risk systems, because LendLens is high-risk. The Act also bans some uses, sets transparency duties for lower-risk systems and has separate rules for general-purpose AI models.

| Theme | ISO/IEC 42001 | NIST AI RMF | EU AI Act (high-risk) | Falls on | Fernhill today |
|-------|---------------|-------------|-----------------------|----------|----------------|
| AI policy and governance structure | Clause 5.2, A.2.2 to A.2.4 | GOVERN 1 | Art. 17 (quality management system) | Provider, and Fernhill as good practice | Partly met, one Gap (A.2.2 to A.2.4) |
| Roles and accountability | Clause 5.3, A.3.2 | GOVERN 2 | Art. 17, Art. 26 (assign oversight to named people) | Both | Partly met (A.3.2) |
| Reporting concerns | A.3.3 | GOVERN 4, GOVERN 5 | Art. 26 (monitoring and reporting duties) | Deployer | Gap (A.3.3) |
| AI risk assessment and treatment | Clauses 6.1.2, 6.1.3, 8.2, 8.3 | MAP, MANAGE 1 | Art. 9 (risk management system) | Provider | See the risk register, piece 7 |
| Impact assessment | Clauses 6.1.4, 8.4, A.5.2 to A.5.5 | MAP 5 | Art. 27 (fundamental rights impact assessment) | Deployer | Gap in the gap assessment, now drafted in [05-impact-assessment](../05-impact-assessment/README.md) |
| Data governance and quality | A.4.3, A.7.2 to A.7.6 | MAP 2, MEASURE 2 | Art. 10 (data and data governance) | Provider; deployer checks input data | Gaps in provenance and preparation (A.7.5, A.7.6) |
| Design, development and documentation | A.6.1.2, A.6.1.3, A.6.2.2, A.6.2.3, A.6.2.7 | MAP 1, MAP 4 | Art. 11 (technical documentation) | Provider | Gap (A.6.2.3, A.6.2.7) |
| Testing and validation | A.6.2.4 | MEASURE 1, MEASURE 2 | Art. 15 (accuracy, robustness, cybersecurity) | Provider | Partly met (A.6.2.4) |
| Human oversight | A.9.2, A.9.4, A.6.1.2 | GOVERN 3 | Art. 14, Art. 26 (assign oversight to competent people) | Provider designs it; deployer carries it out | Partly met (A.9.2) |
| Transparency and explanation to people | A.8.2, A.8.5 | MEASURE 2 | Art. 13 (information to deployers), Art. 26 (inform affected people), Art. 86 (right to explanation) | Provider and deployer | Partly met and a Gap (A.8.2, A.8.5) |
| Logging and record keeping | A.6.2.8 | MEASURE 3 | Art. 12 (record keeping), Art. 26 (keep logs for at least six months) | Provider builds it; deployer keeps logs | Partly met (A.6.2.8) |
| Monitoring in operation | Clause 9.1, A.6.2.6 | MEASURE 3, MANAGE 4 | Art. 72 (provider monitoring), Art. 26 (deployer monitoring) | Both | Partly met (A.6.2.6) |
| Incidents and external reporting | A.8.3, A.8.4 | MANAGE 4 | Art. 73 (serious incident reporting), Art. 26 | Provider reports; deployer informs the provider and authorities | Gap and Partly met (A.8.3, A.8.4) |
| Third parties and the value chain | A.10.2 to A.10.4 | GOVERN 6, MAP 4, MANAGE 3 | Art. 25 (responsibilities along the value chain) | Both | Partly met (A.10.2 to A.10.4) |
| Competence and AI literacy | Clause 7.2, A.4.6 | GOVERN 2 | Art. 4 (AI literacy), Art. 26 | Both | Partly met (A.4.6) |
| Deployment and change control | A.6.2.5 | MANAGE 2 | Art. 17 (management of modifications), Art. 26 | Both | Met (A.6.2.5) |
| Internal audit and improvement | Clauses 9.2, 9.3, 10 | GOVERN 1, MEASURE 4 | Art. 17, Art. 20 (corrective actions) | Provider | Not assessed in Annex A. Management system clauses |
| Information security | Links to ISO/IEC 27001 | MEASURE 2 | Art. 15 | Provider | See the ISO/IEC 27001 view in the governance layer (piece 9) |

## What each framework adds

| Framework | What stands out |
|-----------|-----------------|
| ISO/IEC 42001 | The management system itself: leadership, planning, internal audit, management review and continual improvement. This is what an auditor checks, and it is the only one of the three that can be certified |
| NIST AI RMF | A flexible way of thinking about AI risk, in Govern, Map, Measure and Manage. Useful for structuring a risk register and for talking to technical teams |
| EU AI Act | Legal duties with deadlines and penalties. It also adds things the others do not require, listed below |

## Where the EU AI Act goes further

These items matter for Fernhill because of the law, even if it followed only ISO and NIST.

| Requirement | Who | What it means for Fernhill |
|-------------|-----|-----------------------------|
| Fundamental rights impact assessment (Art. 27) | Deployer | Required before use, because credit scoring is named in the Article. Piece 5 is a starting point |
| Inform people that a high-risk system is used in decisions about them (Art. 26) | Deployer | Tell applicants that AI is part of the decision, which links to a Gap in the gap assessment |
| Right to an explanation of a decision (Art. 86) | Deployer | Applicants can ask for a clear explanation of the AI system's role in a decision |
| Serious incident reporting to authorities (Art. 73) | Provider, with the deployer informing | Fernhill needs a way to tell ModelWorks and the authorities quickly |
| Conformity assessment before the system is placed on the market | Provider | ModelWorks must show compliance. Fernhill should ask for evidence in the contract |
| AI literacy (Art. 4) | Both | Staff who work with the system need appropriate training. This duty already applies |

## What this means in practice

One set of activities covers most of the table: an AI policy, named roles, risk and impact assessments, data and model documentation, testing, human oversight rules, logging, monitoring, incident handling and supplier controls. That is why the gap assessment priorities also help with the EU AI Act and NIST.

The split between provider and deployer matters most for contracts. Many of the heavy duties sit with ModelWorks, so Fernhill's job is to check, contract for and monitor them.

Most high-risk duties are due from 2 December 2027 under the Digital Omnibus on AI. See [03-risk-classification](../03-risk-classification/README.md) for the timing note, and check the current status before relying on any date.

## Sources

| Framework | Source |
|-----------|--------|
| ISO/IEC 42001 | https://www.iso.org/standard/81230.html |
| NIST AI RMF | https://www.nist.gov/itl/ai-risk-management-framework |
| EU AI Act articles | https://artificialintelligenceact.eu/ |

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice. The mappings are my own approximate reading and should be checked against the official texts.
