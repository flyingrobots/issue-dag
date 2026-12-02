# Baker Street decision for issue-dag PR #10

**READY** for the upstream specification at `ae265b90d805f954faeee70e4608e6d993f255b1`, based on `11defaaf716d26136f1c162f767469faf4b31e08`.

Fresh verification, falsification and first-reader inquiries identified three specification defects on the earlier head. A fresh decision checker verified the repairs on this exact candidate.

- I8 requires the boolean draft flag for a linked pull request of an open node even when deferral determines the task’s status. The consumer regression passed and returned a compiled plan under the deliberate faulty mutation.
- V13 defines the whitespace set and the corpus contains a non-breaking-space-only negative case. Exact Rust corpus assertions passed for both formats.
- M5 substitutes the new declaration in the diagnostic rule. The invalid v3 cases produce their specified labels without a spurious version finding.

The v2 normative format and profile, typepack and corpus are byte-identical. The checker reran 19 upstream tests, both pinned Wesley typepack checks, both corpus digests and the Rust document corpus checks. The upstream workflow passed for this exact candidate.

This verdict covers the upstream specification and conformance evidence. Taskalisk integration and deployment under release rule R1 have their own gates.
