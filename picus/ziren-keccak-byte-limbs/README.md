# Ziren Keccak sponge trusted unchecked byte limbs

Found with Picus, AuditHub’s ZK circuit verifier.

Keccak sponge constraints packed state and memory values into larger words, but some source limbs were not constrained as bytes. Non-byte field values could satisfy packed equalities through field aliases, allowing unintended sponge state or input-block values.

The merged [Picus bug-fix PR #505](https://github.com/ProjectZKM/Ziren/pull/505) adds byte range checks to the Keccak sponge AIR.
