# Ziren mmap could skip the heap access

Found with Picus, AuditHub’s ZK circuit verifier.

The mmap-with-zero-address selector was only constrained in one direction. Even when mmap and a zero first argument were selected, a prover could clear the combined selector and skip the guarded heap access. Picus found different results for the same mmap2 inputs.

See [Picus syscall finding 3](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
