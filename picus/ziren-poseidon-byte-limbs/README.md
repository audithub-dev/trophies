# Ziren Poseidon2 state words lacked byte checks

Found with Picus, AuditHub’s ZK circuit verifier.

The Poseidon2 precompile represented state words through byte limbs. Without range checks on the low limbs, a prover could use non-byte field values in the packed word while satisfying other equations. The Picus fix added U8 lookups for pre-state and post-state limbs.

The merged [Picus bug-fix PR #505](https://github.com/ProjectZKM/Ziren/pull/505) adds the Poseidon2 range lookups.
