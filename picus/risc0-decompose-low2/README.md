# RISC Zero DecomposeLow2 did not bind outputs to the input

Found with Picus, AuditHub’s ZK circuit verifier.

DecomposeLow2 was intended to split a length into its low two bits and remaining high part. Its constraints did not connect those outputs back to the supplied length, so a prover could choose an unrelated zero flag or low-bit selector while satisfying the component.

[Veridise's RISC Zero audit, V-RISC0-VUL-002](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=10) documents the finding and fix.
