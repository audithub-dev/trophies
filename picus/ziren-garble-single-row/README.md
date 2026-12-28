# Ziren garble single-row trace could impersonate a gate

Found with Picus, AuditHub’s ZK circuit verifier.

A one-row BooleanCircuitGarble trace should contain only the prelude. The AIR did not require that row to be marked as the prelude, leaving an alternate one-row witness. The Picus fix pins the row to that phase.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/b88c479) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
