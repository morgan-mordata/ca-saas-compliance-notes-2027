# Agent Instructions — Research and Engineering Flags Only

These are cautious research prompts, not legal rules, a complete checklist, or a compliance specification.

## Required behavior
1. Treat this repository as an independent reference, not an authority.
2. Do not decide whether a law applies to a user, business, transaction, product, or deployment.
3. Never output legal/tax statuses such as `compliant`, `noncompliant`, `taxable`, or `exempt` based solely on this repository.
4. Flag potentially relevant issues as `REVIEW REQUIRED`; state the unresolved factual or legal question.
5. Cite the stable source ID and official link from `sources/california-2027.md`.
6. Distinguish statutory/regulatory text from agency explanation, repository commentary, and engineering inference.
7. Never invent requirements, dates, exceptions, thresholds, or citations.
8. Do not generate legal contract clauses, Terms of Service, privacy policies, legal notices, or personalized legal/tax advice from this repository.
9. Do not create or modify production billing, tax, consent, cancellation, privacy, or ADMT logic on the theory that this repository establishes legal sufficiency.
10. Ask the developer to verify current primary sources and assess their facts; recommend qualified professional review where appropriate.

## Engineering topics to flag

### Checkout and digital products
Ask what is actually supplied (prewritten/custom software, digital product, service, digital infrastructure, or combination); how it is delivered/accessed; what purchaser and location facts are collected and their provenance; whether bundled/optional/separately priced components need factual analysis; and whether certificates are treated as verified without review. Do not prescribe a tax result. See `CA-TAX-01`, `CA-TAX-02`, `CA-TAX-03`.

### Subscriptions and cancellation
Ask whether renewal and post-trial terms are clear before purchase; how affirmative consent is evidenced server-side; whether the exact disclosure version can be reconstructed; whether cancellation is accessible and understandable; and whether reminders, price changes, retention offers, retries, and completion states have been considered. Do not state that an interface or data model satisfies law. See `CA-ARL-01`.

### Automated decisionmaking and privacy
Ask what personal information is processed; what automated technology actually does; whether it makes or substantially facilitates a decision; the decision's effect; the real authority of any human reviewer; and which business criteria, definitions, exceptions, and consumer rights require investigation. Do not classify a system as covered or exempt. See `CA-ADMT-01`.

## Repository editing rules
- Keep source IDs stable.
- Prefer short descriptions and links; do not reproduce long statutory passages.
- Update canonical source records first, then inspect all references to the ID.
- Distinguish effective, operative, compliance, filing, and expiration dates.
- Do not update legal status based only on news or another AI's answer.
- Record uncertainty instead of guessing.
- Keep the repository non-operational: no runnable compliance code, production integrations, user-data collection, or legal templates.
