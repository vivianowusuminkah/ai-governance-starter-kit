# ISO/IEC 42001 Gap Assessment: LendLens at Fernhill Credit (Part 1 of 2)

This is a gap assessment of Fernhill Credit, a fictional online lender, against the controls in Annex A of ISO/IEC 42001. It covers the LendLens loan scoring model described in [01-use-case](../01-use-case/README.md).

This part covers Annex A groups A.2 to A.5 (14 controls). Part 2 will cover A.6 to A.10.

## How to read this

Each row has the control, what it asks for in plain words, what Fernhill has today, a rating, and the action needed.

| Rating | Meaning |
|--------|---------|
| Met | Fernhill has this in place and could show evidence |
| Partly met | Something exists, but it does not cover AI or is not complete |
| Gap | Nothing in place yet |

Fernhill's current state is invented for this project. It is written to be realistic for an online lender that already runs model risk management and a privacy program, but has not yet built an AI management system.

## A.2 Policies related to AI

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.2.2 AI policy | Top management sets a documented AI policy | A model risk policy covers credit models. There is no policy written for AI as a whole, and it does not mention generative AI | Partly met | Write an AI policy approved by the executive team. Cover principles, scope, accountability and generative AI use |
| A.2.3 Alignment with other policies | The AI policy fits with the organization's other policies | Privacy, information security, fair lending and vendor policies exist but do not mention AI or point to each other | Partly met | Map AI requirements to each existing policy and update the ones that need AI wording |
| A.2.4 Review of the AI policy | The policy is reviewed on a schedule and when things change | No AI policy exists, so no review cycle exists | Gap | Set an annual review and a review after any major change. Name the Chief Risk Officer as owner |

## A.3 Internal organization

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.3.2 AI roles and responsibilities | Roles for AI are defined and assigned | A model owner in credit risk and an AI Governance Committee are named in the intake form. There is no named accountable executive and no written role descriptions for AI | Partly met | Name an accountable executive. Document roles for the model owner, committee, reviewers and the vendor manager |
| A.3.3 Reporting of concerns | People can raise concerns about AI | An ethics hotline exists but does not mention AI. Customer complaints about loan decisions go to the complaints team and are not sent to model review | Gap | Add AI to the hotline scope. Create a path from decision complaints to the model owner and the committee |

## A.4 Resources for AI systems

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.4.2 Resource documentation | The resources an AI system needs are documented | The model inventory lists LendLens, its owner and its vendor. It does not list data, tools, computing or people | Partly met | Extend the inventory entry for LendLens to cover all four resource types |
| A.4.3 Data resources | The data used by the system is documented | ModelWorks describes the training data at a high level. Fernhill has no data inventory of its own for LendLens. Identity data such as SSN is kept apart from model inputs but this is not written down | Gap | Build a data inventory for LendLens inputs, outputs and the identity data that is deliberately excluded |
| A.4.4 Tooling resources | The tools used to build, run and monitor the system are documented | LendLens runs as a vendor hosted scoring service. A monitoring dashboard tracks approval rates. Neither is recorded as AI tooling | Partly met | Add the scoring service, monitoring dashboard and decision logging tool to the inventory |
| A.4.5 System and computing resources | Computing needs are identified and provided | The ModelWorks contract sets availability and capacity targets and names hosting regions in the US and EU. This was checked during vendor onboarding | Met | Keep evidence on file. Confirm EU applicant data stays in the EU region (follow up in Part 2 under suppliers) |
| A.4.6 Human resources | People involved have the needed competence | Underwriters review every decline. Training covers underwriting rules but not how to challenge a model score | Partly met | Define competence needs for reviewers. Add training on model limits and bias, and record who completed it |

## A.5 Assessing impacts of AI systems

| Control | What it asks | Fernhill today | Rating | Gap and action |
|---------|--------------|----------------|--------|----------------|
| A.5.2 Impact assessment process | A process exists to assess the impact of AI systems | The intake form flags high-risk uses, but no impact assessment process follows it | Gap | Create the process. A sample is built in piece 5 of this project |
| A.5.3 Documentation of impact assessments | Results are documented and kept | No assessments have been done or recorded for LendLens | Gap | Keep each assessment with the model record. Review it at least yearly and when the model changes |
| A.5.4 Impact on individuals or groups | The effect on people and groups is assessed | Compliance runs an annual fair lending test on approval outcomes. It does not look at the effect on individual applicants or at explanation quality | Partly met | Add applicant impact to the assessment: wrongful declines, explanation quality, appeal route, and outcomes by group |
| A.5.5 Societal impacts | Wider effects on society are considered | Not considered beyond fair lending rules | Gap | Add a short societal section to the assessment, such as access to credit and effects on communities |

## Results so far

| Rating | Count |
|--------|-------|
| Met | 1 |
| Partly met | 7 |
| Gap | 6 |
| Total | 14 |

The biggest themes in this part are that policy and roles are partly there but not written for AI, and that no impact assessment exists yet. Piece 5 addresses the second one.

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice. It is a self-assessment of a fictional company. It is not an audit and it is not a certification.
