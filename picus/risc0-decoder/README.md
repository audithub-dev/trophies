# RISC Zero instruction decoder admitted alternate field values

Found with Picus, AuditHub’s ZK circuit verifier.

The instruction decoder allowed a field intended to be one bit to take a wider range. Its contribution could overlap an adjacent instruction field, so the same instruction word could decode to different values. Picus demonstrated differing decoded immediates for one input.

[Veridise's RISC Zero audit, V-RISC0-VUL-004](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=13) describes the counterexample and fix.
