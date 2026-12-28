# Ceno REMU accepted a wrong remainder on zero divisor

Found with Picus, AuditHub’s ZK circuit verifier.

The BabyBear division circuit used an inverse-scaled carry relation similar to the multiplication circuit. On the zero-divisor REMU path, a wrong remainder could be absorbed by the carry chain while still meeting the range lookup.

The [Picus bug notes](https://github.com/Veridise/ceno/blob/shankara/picus/picus/BUGS.md) mark this case replay-confirmed; see [Ceno issue #1296](https://github.com/scroll-tech/ceno/issues/1296).
