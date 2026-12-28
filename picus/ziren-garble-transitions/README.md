# Ziren garble gate transitions were nondeterministic

Found with Picus, AuditHub’s ZK circuit verifier.

The BooleanCircuitGarble chip lacked enough relations between header, gate, and successor rows. Picus found nondeterministic transitions; the fix added boolean and sequencing constraints and tied carried check state across rows.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/aa25c2c) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
