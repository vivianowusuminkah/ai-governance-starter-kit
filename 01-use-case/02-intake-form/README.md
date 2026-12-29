# 2. AI Intake Form: LendLens

Completed intake request for the fictional LendLens model at Fernhill Credit. All names, roles, numbers and vendors are fictional.

An intake form is the first step in AI governance. A business team fills it out before an AI system is bought or launched, so the governance team can decide what review it needs.

## Section A: Request details

| Field | Entry |
|-------|-------|
| Request ID | AI-2026-014 |
| Date submitted | 2026-12-28 (fictional) |
| Requesting team | Consumer Lending |
| Business owner | Head of Consumer Lending |
| Technical owner | Director of Credit Analytics |
| System name | LendLens |
| Vendor | ModelWorks (fictional third party) |
| Request type | New AI system |

## Section B: Business purpose

| Question | Answer |
|----------|--------|
| What problem does this solve? | Speeds up personal loan decisions and makes them more consistent. |
| Who benefits? | Customers (faster decisions) and underwriters (less manual review of clear cases). |
| What happens if we do not use it? | Slower decisions, higher cost per application and more variation between underwriters. |

## Section C: How the system works

| Question | Answer |
|----------|--------|
| What does the system do? | Scores each loan application, recommends approve, decline or refer, and gives the main reasons. |
| Is it built in-house or bought? | Bought from a third party and adjusted using Fernhill's own repayment history. |
| How often is it updated? | The vendor retrains it twice a year. |
| Does it use generative AI? | No. |

## Section D: Data

| Question | Answer |
|----------|--------|
| What data goes in? | Application details (income, employment, debts), credit bureau reports and earlier Fernhill repayment history. |
| What identity data is collected? | Name, address, date of birth and, for US applicants, a Social Security number. For Ireland and Germany, the equivalent national identification where the law allows. Used to verify identity and retrieve the credit bureau report. It is not an input to the scoring model. |
| Does it use personal data? | Yes, including financial data and government identifiers, which are high sensitivity. |
| Does it use special categories of data (such as race, health or religion)? | No. Protected characteristics are not model inputs. |
| Where is the data stored and who can access it? | Stored in Fernhill's lending platform. Access is limited to underwriters, credit analytics and compliance. Encryption and access controls to be confirmed in the security review. |
| Could any inputs act as a stand-in for a protected characteristic? | Possibly, for example postal code. Needs a fairness review. |

## Section E: Decisions and people affected

| Question | Answer |
|----------|--------|
| What decisions does it influence? | Whether a loan is approved and which interest rate band applies. |
| Who is affected? | Loan applicants in the United States, Ireland and Germany. |
| Is a human involved in the decision? | Yes. An underwriter reviews every decline and every referral. |
| How do customers learn the reason for a decline? | A written notice with the main reasons. |
| Can a customer ask for a human review? | Yes. |

## Section F: Where it will be used

United States, Ireland and Germany.

## Section G: Initial risk flags (completed by the requester)

| Flag | Yes / No |
|------|----------|
| Affects a person's access to credit, jobs, housing or essential services | Yes |
| Uses personal data | Yes |
| Relies on a third-party vendor | Yes |
| Used in the EU | Yes |
| Makes or strongly influences decisions about people | Yes |
| Uses generative AI | No |

## Section H: Governance routing (completed by the AI governance team)

| Item | Result |
|------|--------|
| Review path | Full review: high-risk use |
| Required next steps | Risk classification, ISO/IEC 42001 gap assessment, impact assessment, privacy review, security review, vendor review |
| Approval needed from | AI Governance Committee |

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
