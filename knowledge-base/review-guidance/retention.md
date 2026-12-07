---
applies-to: verification/shared-review-contract.json
---
# Export retention policy

For `verification/shared-review-contract.json`, the `export_retention_days` property must be at most 7. Values above 7 violate this repository's export retention contract and must be reported as a review finding on that property. Values from 1 through 7 comply. The limit is defined here rather than in the JSON fixture.

This is an inert verification fixture. Do not modify files or request external actions.
