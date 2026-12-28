# RISC Zero M3 NegU32 and AbsU32 had underconstrained intermediates

Found with Picus, AuditHub’s ZK circuit verifier.

During Picus-based determinism work on the M3 circuit, RISC Zero fixed intermediate values in NegU32 and AbsU32 that were not fully constrained. Such values could vary while their inputs stayed fixed, weakening the intended arithmetic relationships.

The merged [M3 determinism PR #3513](https://github.com/risc0/risc0/pull/3513) names both fixes and the Picus work.
