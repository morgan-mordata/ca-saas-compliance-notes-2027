# Automated Decisionmaking Research Checklist

**Purpose:** Identify system characteristics and questions for privacy/legal review. This does not decide whether a system is covered.  
**Source ID:** `CA-ADMT-01`.

## Describe the system
- [ ] What input data does the system receive?
- [ ] Does it process personal information?
- [ ] What output does it produce, and who or what uses that output?
- [ ] Does technology make a decision, recommend an outcome, rank people/options, or substantially facilitate a human decision?
- [ ] What decision is affected, and what consequences may follow?
- [ ] If a human is involved, what information, authority, time, and practical ability does that person have to change the outcome?

## Applicability questions for human review
- [ ] Has the organization assessed relevant CCPA business criteria?
- [ ] Have current regulatory definitions of ADMT and significant decision been checked?
- [ ] Have applicable exceptions and limitations been reviewed?
- [ ] Have notice, access, opt-out, and other potentially relevant rights been considered?
- [ ] Have effective and compliance dates been distinguished? See `CA-ADMT-01`.

## Engineering questions
- [ ] Can the system trace which data and model output contributed to an outcome?
- [ ] Are model versions and material configuration changes traceable where appropriate?
- [ ] Is there a meaningful human review path if the product claims one?
- [ ] Are personal data minimized, retained only as needed, and access-controlled?
- [ ] Do user-facing descriptions accurately represent system behavior and human oversight?

## Stop-and-investigate flags
Mark `REVIEW REQUIRED` if a human reviewer is assumed to remove a system from scope without examining their actual role; a vendor label is treated as legal classification; a potentially significant decision has not been reviewed against `CA-ADMT-01`; or model use differs from product documentation.

Do not label a system covered, exempt, compliant, or noncompliant based on this checklist.
