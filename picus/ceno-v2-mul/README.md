# Ceno MUL accepted alternate result limbs

Found with Picus, AuditHub’s ZK circuit verifier.

The BabyBear multiplication circuit scaled a limb difference by the inverse of 2^16, then only range-checked the resulting carry. Field arithmetic could map an invalid difference to an apparently small carry, allowing wrong low result limbs to satisfy the constraints.

The [Picus bug notes](https://github.com/Veridise/ceno/blob/shankara/picus/picus/BUGS.md) record a replay-confirmed MUL counterexample; see [Ceno issue #1296](https://github.com/scroll-tech/ceno/issues/1296).
