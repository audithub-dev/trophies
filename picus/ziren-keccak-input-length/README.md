# Ziren Keccak input length was not bound to its memory word

Found with Picus, AuditHub’s ZK circuit verifier.

On the syscall row, the scalar input length was not constrained to equal the word read from memory. A prover could use a length different from the supplied memory value while satisfying other Keccak sponge relations.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/1542de6) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
