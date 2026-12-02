# Baker Street decision for issue-dag PR #11

**READY** for the upstream specification at `46647d2c9ca0bbd8441bf8ed4da95b51249ee63e` against `2c5cfec88dcb238d87f9ceffc9574fea2508c948`.

The version-four format rejects U+0060 in a decoded resource key. Its planning profile inherits the version-three graph rules and adds the newly declared format. A relabelled document with a backtick shows the validity predicate narrows. Both earlier formats, profiles, typepacks and corpus roots remain byte-identical.

Holmes and Watson independently found an ambiguity about the historical Python comparison. C4C1 now names CC5 and CC8 and explicitly excludes CC4. The checker confirmed that this repair changed only the new corpus README and the two locations that record its digest. Moriarty independently checked the seven new fixture outcomes against the stated rule. The final corpus digest is `sha256:2c945b061d0b0c16c1af2de900a515611ca587ba377bb8117ed78d442cdf7161`.

The checker reproduced the original failing enumeration test on the RED seed and checked all 19 offline tests, all three corpus digests and all three typepacks using the pinned Wesley from the final head. This review is limited to the contract. Taskalisk implementation and ordinary-reader rollout remain separate. [Exact-head CI](https://github.com/flyingrobots/issue-dag/actions/runs/46994984805)
