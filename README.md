# AI Governance Starter Kit

**One fictional AI use case taken through the full AI governance process.**

This project follows one fictional AI system from intake to a risk decision. It uses ISO/IEC 42001, ISO/IEC 27001, the NIST AI RMF and the EU AI Act. It is a learning and portfolio project. It is not legal advice, and it is not a certification or audit of any real company.

All companies, people, data and systems here are fictional.

## The scenario

**Fernhill Credit** is a fictional online lender that makes personal loans in the United States, Ireland and Germany. It uses **LendLens**, an AI model that scores loan applications and recommends approve, decline or send to a human underwriter. A person reviews every decline, and customers must be told why they were declined.

Credit scoring is a high-risk use of AI under the EU AI Act. In the US, the same decisions raise fair lending and explanation requirements. That makes this a useful case for comparing rules and showing how one process covers both.

## What this project covers

| # | Piece | Status |
|---|-------|--------|
| 1 | [Use case description](01-use-case/README.md) | Done |
| 2 | [AI intake form](02-intake-form/README.md) | Done |
| 3 | [Risk classification (EU AI Act tier and internal tier)](03-risk-classification/README.md) | Done |
| 4 | ISO/IEC 42001 Annex A gap assessment ([part 1](04-iso-42001-gap-assessment/README.md), [part 2](04-iso-42001-gap-assessment/part-2.md)) | Done |
| 5 | [AI impact assessment](05-impact-assessment/README.md) | Done |
| 6 | [Crosswalk to ISO/IEC 42001, NIST AI RMF and the EU AI Act](06-crosswalk/README.md) | Done |
| 7 | [Risk register](07-risk-register/README.md) | Done |
| 8 | [Lifecycle diagram and governance flow](08-lifecycle/README.md) | Done |
| 9 | Governance layer: [roles and three lines of defense](09-governance-layer/README.md), [data governance](09-governance-layer/part-2.md), [fairness, explanation and human oversight](09-governance-layer/part-3.md), [information security](09-governance-layer/part-4.md), [delivery plan, go-live decision and combined view](09-governance-layer/part-5.md) | Done |

## How to read it

Start with the use case, then follow the numbers in order. The governance layer shows who does what and how a request moves from intake to a decision.

## How I used AI

I used AI tools to help draft parts of this project. I reviewed, corrected and own every document. Where AI helped, the file says so.

## What I would do differently in production

A real organization would involve legal counsel, review real data and logs, test the model, review suppliers and decide on formal certification. This project does none of that.

## About

Built by Vivian Owusu-Minkah as a portfolio project. The project idea comes from the GRC Engineering Club Get Hired packet.

[LinkedIn](https://www.linkedin.com/in/vivian-owusu-minkah-aigp-pmp-csm-9a19676a/)
