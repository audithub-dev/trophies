# RISC Zero DoDiv accepted multiple quotient and remainder pairs

Found with Picus, AuditHub’s ZK circuit verifier.

DoDiv enforced the arithmetic relation between numerator, denominator, quotient, and remainder, but omitted the bound that makes the remainder unique for a nonzero divisor. Picus produced distinct quotient and remainder outputs for the same inputs. This could allow a proof of incorrect division behavior.

[Veridise's RISC Zero audit, V-RISC0-VUL-003](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=11) includes the Picus counterexample and fix.
