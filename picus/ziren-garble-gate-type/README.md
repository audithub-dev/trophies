# Ziren garble gate type lacked a binding constraint

Found with Picus, AuditHub’s ZK circuit verifier.

The BooleanCircuitGarble chip did not fully bind its gate-type witness to the selected gate operation. Picus counterexamples led to an added equality for the gate-type encoding, preventing a prover from choosing an inconsistent gate interpretation.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/55ccd6d) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
