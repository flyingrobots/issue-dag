# Baker Street decision for issue-dag PR #11

**READY** for upstream contract head `19c5fa43ef18430fc995d543e645688704caeaf7` against `2c5cfec88dcb238d87f9ceffc9574fea2508c948`.

The review requested legacy compatibility controls for the same resource key that fails L5 under issue-dag/4. The successor corpus now includes both older declarations with their exact valid records. The prior corpus files and digests remain byte-identical. The successor corpus digest is `sha256:a74119f32143b4e51db95971553c8efa25097c6057943ac1c3b2fdac982361ea`. [Answered review finding](https://github.com/flyingrobots/issue-dag/pull/11#discussion_r4777738744)

The exact independent delta check verified the signed head, the three matching fixture results, 43 relative links, all corpus digests, 19 offline tests and pinned Wesley against the three typepacks. The final CodeRabbit re-review reported a rate limit. This exact decision check supplies the fallback. This verdict covers the contract and fixtures. Reader adoption remains governed by R1. [Exact-head CI](https://github.com/flyingrobots/issue-dag/actions/runs/46996683142)
