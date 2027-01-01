# Subscription and Cancellation Research Checklist

**Purpose:** Identify product and engineering questions. This does not determine legal compliance.  
**Source ID:** `CA-ARL-01`.

## Before purchase
- [ ] Are renewal frequency, price, trial end, and post-trial charges presented clearly before commitment?
- [ ] Is the renewal disclosure appropriately connected to the consent action and channel?
- [ ] Is affirmative consent evidenced server-side rather than solely by a client-controlled boolean?
- [ ] Can the exact disclosure version shown at consent be identified?
- [ ] Are checkout completion and payment events reconciled rather than treating a browser redirect as conclusive?

## During subscription
- [ ] Are renewal reminders and price-change events identified for review?
- [ ] Are timing, channel, and content questions linked to the current text of `CA-ARL-01`?
- [ ] Can the organization reconstruct what was disclosed and when without retaining unnecessary personal information?

## Cancellation
- [ ] Is the cancellation path easy to find?
- [ ] Does the flow match signup channel and the current statutory text?
- [ ] Are retention offers presented without obscuring cancellation? Review § 17602(e)(2) in `CA-ARL-01` where relevant.
- [ ] Are accessibility, keyboard navigation, mobile usability, and confirmation states considered?
- [ ] Are failed attempts, retries, and completed cancellation states observable?
- [ ] Does the customer receive a clear completion indication?

## Stop-and-investigate flags
Mark `REVIEW REQUIRED` if cancellation is available only through support without review of the applicable rules; consent proof is only a client-supplied `true`; a payment processor is assumed to satisfy every obligation; a retention offer obscures cancellation; or the July 1, 2025 application provision has not been checked.

This is not a complete statement of the Automatic Renewal Law and does not establish legal sufficiency.
