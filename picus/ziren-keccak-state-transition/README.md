# Ziren Keccak sponge state could drift without absorption

Found with Picus, AuditHub’s ZK circuit verifier.

Outside an absorbed-block transition, the Keccak sponge should carry its original state unchanged to the next row. Missing equality constraints let a prover vary that state between rounds. The Picus fix added the required word equalities.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/1934c91) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
