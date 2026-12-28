# ZKsync Airbender decoder did not bind rs2 to instruction bits

Found with Picus, AuditHub’s ZK circuit verifier.

The bytecode decoder used the rs1 field where it should have used rs2 when constraining part of an instruction word. This left the decoded rs2 index insufficiently tied to the fetched instruction, potentially allowing different source-register or immediate values in a proof. Picus found a determinism counterexample. The detailed finding says the circuit was currently unused and the developers acknowledged the issue without prioritizing a fix.

See [Veridise engagement finding V-AIRBENDER-VUL-004](https://veridise.com/wp-content/uploads/2026/05/VAR_zksync_260216_picus_fuzzing-_Veridise_Security_Audit_AuditHub.pdf#page=22). The report's summary and detailed finding differ on whether this issue was later fixed; this entry follows the detailed finding's stated status.
