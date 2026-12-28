# Ziren global interaction direction flags could disagree

Found with Picus, AuditHub’s ZK circuit verifier.

The global interaction chip did not fully require its send and receive selectors to be boolean and to choose exactly one direction on a real row. A prover could present an inconsistent interaction direction while satisfying the weaker local constraints.

The merged [Picus bug-fix PR #505](https://github.com/ProjectZKM/Ziren/pull/505) adds boolean and exact-one constraints to the global chip.
