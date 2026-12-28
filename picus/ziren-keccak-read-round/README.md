# Ziren Keccak could read a block on the wrong round

Found with Picus, AuditHub’s ZK circuit verifier.

The Keccak sponge AIR did not fully equate the read-block flag with the first round of a real row. A prover could make a memory-block read occur on a different round than the sponge schedule intended.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/2173263) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
