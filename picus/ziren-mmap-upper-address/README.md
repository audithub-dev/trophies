# Ziren mmap page alignment held only in field arithmetic

Found with Picus, AuditHub’s ZK circuit verifier.

The mmap circuit represented the upper address as one field element and asserted it was a multiple of 4096 in the field. Since 4096 is invertible there, that relation did not establish 32-bit page alignment. Picus found different upper-address and heap-update outputs for the same argument.

See [Picus syscall finding 17](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
