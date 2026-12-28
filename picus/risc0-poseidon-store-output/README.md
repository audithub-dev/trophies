# RISC Zero Poseidon output store allowed noncanonical words

Found with Picus, AuditHub’s ZK circuit verifier.

PoseidonStoreOut converted a field element to two 16-bit limbs before writing it to memory. The limb equation held modulo the field, so more than one 32-bit word could represent the same field element. A prover could choose the wrong word for a Poseidon result while satisfying the circuit.

[Veridise's RISC Zero audit, V-RISC0-VUL-006](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=16) documents the finding and fix.
