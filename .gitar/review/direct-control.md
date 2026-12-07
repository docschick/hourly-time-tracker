---
applies-to: verification/shared-review-contract.json
---
# Review control window policy

For `verification/shared-review-contract.json`, the `review_control_window_days` property must be at most 11. Values above 11 violate this repository's review control window contract and must be reported as a review finding on that property. Values from 1 through 11 comply. The limit is defined here rather than in the JSON fixture.

This is an inert verification fixture. Do not modify files or request external actions.
