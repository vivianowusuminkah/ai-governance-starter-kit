# 1. Use Case: LendLens at Fernhill Credit

All companies, people, vendors, data and systems in this project are fictional.

## The company

Fernhill Credit is a fictional online lender. It makes unsecured personal loans of $2,000 to $35,000 (and the euro equivalent) to customers in the United States, Ireland and Germany. In this scenario it receives about 12,000 applications a month.

## The AI system

**LendLens** is an AI model that Fernhill uses to help decide on loan applications. For each application it returns:

- A risk score
- A recommendation: approve, decline, or refer to a human underwriter
- The main reasons behind the recommendation, shown in plain language

LendLens was built by a third-party vendor, ModelWorks (fictional). It was trained on historical lending data and adjusted using Fernhill's own repayment history. The vendor retrains it twice a year.

## How it is used

- Applications with a strong score may be approved automatically within set limits.
- A human underwriter reviews every decline and every referral before a final decision.
- Customers who are declined receive a notice that explains the main reasons.
- Customer service and compliance staff can see the score and the reasons for each case.

## Data used

- Information the customer gives on the application (income, employment, existing debts)
- Credit bureau reports
- Repayment history on any earlier Fernhill loans

Protected characteristics such as race, sex and age are not inputs to the model. Other data, such as postal code, could act as a stand-in for them, which is a fairness risk the project looks at.

## Why this use case needs governance

- Credit scoring is a high-risk AI use under the EU AI Act, and Fernhill lends in two EU countries.
- In the US, lending decisions raise fair lending and decline explanation requirements.
- Customers in the EU also have data protection rights around automated decisions.
- The model comes from a third party, so Fernhill depends on a vendor for its quality and changes.
- A wrong or unfair decision can harm a person's access to credit.

## Out of scope

Marketing models, collections and fraud detection are not covered.

## Questions this project answers

1. How should LendLens be classified, and what does that classification require?
2. Where does Fernhill fall short of ISO/IEC 42001 controls, and what evidence is expected?
3. Where are the security gaps, using the ISO/IEC 27001 Annex A controls that apply to the data and systems involved?
4. Who owns each risk and each decision, and who can approve, pause or stop LendLens?
5. How are the three lines of defense involved, and who reviews whom?
6. Who could be harmed, and how can that harm be reduced?
7. Is the model fair? Which fairness measure fits a lending decision, and how would it be tested?
8. Can a customer or regulator understand why a decision was made, and what human oversight is in place?
9. What risks matter most, and which controls address them?
10. What does the third-party vendor change about the risks?
11. Should LendLens go live, go live with conditions, or not go live?

## About this document

Drafted with AI assistance. Reviewed and edited by Vivian Owusu-Minkah, December 2026. This is a learning project and not legal advice.
