# RISC Zero ExpandU32 allowed an invalid byte decomposition

Found with Picus, AuditHub’s ZK circuit verifier.

The ExpandU32 component split a 32-bit value into bytes but did not constrain its top output byte to the byte range. An odd intermediate could therefore produce a different top byte for the same input. A prover could use the alternate decomposition in later circuit logic.

[Veridise's RISC Zero audit, V-RISC0-VUL-001](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=9) records the Picus finding and the fix.
