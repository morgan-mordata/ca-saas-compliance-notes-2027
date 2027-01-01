# Checkout and Digital-Product Research Checklist

**Purpose:** Identify engineering assumptions for further investigation. This does not determine taxability.  
**Source IDs:** `CA-TAX-01`, `CA-TAX-02`, `CA-TAX-03`.

## Product and transaction facts
- [ ] Is the supplied product/service described accurately in product documentation, checkout, invoices, and agreements?
- [ ] Does it involve prewritten software, custom software, digital products, remote access, digital infrastructure, or multiple components?
- [ ] Are bundled, optional, or separately priced components being assumed to have a particular treatment?
- [ ] What purchaser identity/business facts are relevant, and how are they established?
- [ ] What location facts are collected, from what source, and what do they represent?
- [ ] Are billing address, service address, user location, IP address, and other signals being conflated?

## Source checks
- [ ] Has the current statute been opened from the official legislative source?
- [ ] Have approved emergency regulations and current status been checked?
- [ ] Are operative, effective, compliance, and expiration dates distinguished?
- [ ] If a certificate is involved, has the exact current form and regulation been reviewed?
- [ ] Is the $5,000,000 threshold incorrectly being treated as a general business-revenue exemption? Review `CA-TAX-02`.

## Evidence and design questions
- [ ] Are purchaser statements/certificates distinguished from independently verified facts?
- [ ] Are relevant data sources and timestamps traceable where appropriate?
- [ ] Are changes to transaction facts auditable?
- [ ] Is sensitive information minimized and access restricted?
- [ ] Has the organization identified who reviews uncertain classifications?

## Stop-and-investigate flags
Mark `REVIEW REQUIRED` if the design assumes all SaaS has one tax treatment; a payment processor determines the seller's legal obligations; billing address resolves every location question; a checkbox automatically establishes an exemption; or separate invoice lines alone determine the treatment of bundled components.

This checklist is not exhaustive and does not determine taxability, exemption, registration, collection, or reporting obligations.
