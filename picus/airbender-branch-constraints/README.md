# ZKsync Airbender branch circuit omitted deferred arithmetic constraints

Found with Picus, AuditHub’s ZK circuit verifier.

The unrolled jump, branch, and set-less-than circuit built arithmetic relations in an optimization context but omitted the call that turns those pending relations into constraints. A prover could therefore forge comparison results, branch decisions, link-register values, or the next program counter while satisfying the remaining circuit. Picus found a determinism counterexample; the developers fixed the omission and reverified the circuit.

See [Veridise engagement finding V-AIRBENDER-VUL-001](https://veridise.com/wp-content/uploads/2026/05/VAR_zksync_260216_picus_fuzzing-_Veridise_Security_Audit_AuditHub.pdf#page=15) and the [AuditHub case study](https://audithub.dev/case-studies/how-matter-labs-verified-determinism-in-zksync-airbender-with-picus/).
