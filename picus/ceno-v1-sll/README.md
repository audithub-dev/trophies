# Ceno SLL accepted a wrong zero-shift result

Found with Picus, AuditHub’s ZK circuit verifier.

In Ceno's older Goldilocks shift circuit, the outflow witness was not constrained to a canonical 32-bit value. A field alias could compensate for an incorrect result even when the shift amount was zero. A Picus counterexample was replayed successfully against the original circuit.

The [Picus bug notes](https://github.com/Veridise/ceno/blob/shankara/picus/picus/BUGS.md) mark this SLL case confirmed. The [Ceno tracking issue #1296](https://github.com/scroll-tech/ceno/issues/1296) and [maintainer confirmation](https://github.com/scroll-tech/ceno/issues/883#issuecomment-4191420319) provide the public disclosure.
