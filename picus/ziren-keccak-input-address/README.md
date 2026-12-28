# Ziren Keccak input address could drift between rounds

Found with Picus, AuditHub’s ZK circuit verifier.

The Keccak sponge address was not held stable across all non-final transitions. Later block reads could therefore use a different input region from the one selected by the syscall. This was addressed in the Picus fix sequence and in a later focused PR.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/f8bedcc) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505). [PR #510](https://github.com/ProjectZKM/Ziren/pull/510) later applied a focused address-stability fix.
