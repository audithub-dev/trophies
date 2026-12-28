# Ziren Keccak first and final step flags could overlap

Found with Picus, AuditHub’s ZK circuit verifier.

The outer Keccak AIR did not fully enforce that first-step and final-step flags were boolean and mutually exclusive on a real row. A degenerate witness could mark one row as both, bypassing the intended phase structure.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/f108edd) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
