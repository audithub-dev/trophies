# RISC Zero Poseidon state store allowed noncanonical words

Found with Picus, AuditHub’s ZK circuit verifier.

PoseidonStoreState used the same field-element-to-word decomposition for state values written to memory. Because the equality was modulo the field and both limbs could span a full 16 bits, a prover could write different words for the same state element.

[Veridise's RISC Zero audit, V-RISC0-VUL-007](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=17) documents the finding and fix.
