# Ziren mmap heap word was only constrained modulo the field

Found with Picus, AuditHub’s ZK circuit verifier.

On the heap-allocation path, the new heap word was linked to the old word and allocation size through field reduction. Distinct 32-bit words can have the same reduced value, so Picus found different heap writes for fixed syscall inputs.

See [Picus syscall finding 11](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
