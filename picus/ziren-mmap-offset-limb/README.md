# Ziren mmap accepted a noncanonical page-offset limb

Found with Picus, AuditHub’s ZK circuit verifier.

The mmap page-offset decomposition used a range check too wide for the low nibble of an address byte. Picus found two satisfying decompositions of the same size argument that produced different heap updates. A later note explains that the limb must fit in four bits; its attempted wider range-check fix did not close the gap.

See [Picus syscall finding 6 and 16](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
