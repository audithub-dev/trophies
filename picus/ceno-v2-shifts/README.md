# Ceno v2 shifts trusted unchecked byte decompositions

Found with Picus, AuditHub’s ZK circuit verifier.

The SLL, SRL, and SRA circuits built register inputs from unchecked byte witnesses. A 16-bit recombination constraint did not uniquely determine each byte, so alternate byte assignments could preserve the register read while changing the shift gadget's behavior.

The [Picus bug notes](https://github.com/Veridise/ceno/blob/shankara/picus/picus/BUGS.md) list replay-confirmed tests for all three opcodes; see [Ceno issue #1296](https://github.com/scroll-tech/ceno/issues/1296).
