# Ceno ShaExtend could change its pointer register on writeback

Found with Picus, AuditHub’s ZK circuit verifier.

The ShaExtend ecall read memory through the prior state-pointer value but used a separate fresh witness for the register writeback. The circuit did not require the writeback to preserve the pointer, so a prover could alter that register while otherwise following the ecall.

The [Picus bug notes](https://github.com/Veridise/ceno/blob/shankara/picus/picus/BUGS.md) record a replay-confirmed test; see [Ceno issue #1296](https://github.com/scroll-tech/ceno/issues/1296).
