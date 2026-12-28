# RISC Zero M3 blocks needed multiple soundness fixes

Found with Picus, AuditHub’s ZK circuit verifier.

Picus verification of the new M3 circuit led to numerous soundness fixes across its blocks. Underconstrained block values could admit more than one satisfying output for the same inputs, undermining the intended deterministic execution relation. The public PR describes the fixes as a group rather than assigning separate issue identifiers.

The merged [M3 soundness PR #3567](https://github.com/risc0/risc0/pull/3567) records the fixes and Picus annotations.
