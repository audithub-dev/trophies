# Ziren garble final gate could carry an arbitrary previous result

Found with Picus, AuditHub’s ZK circuit verifier.

The final garble gate wrote a boolean result but did not require the previous value of that result memory access to be zero. A prover could supply a different prior word while satisfying the gate's result constraints.

See the [fix commit](https://github.com/ProjectZKM/Ziren/commit/344aa02) in [PR #505, “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505).
