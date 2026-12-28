# Ziren mmap left its A3 write unconstrained

Found with Picus, AuditHub’s ZK circuit verifier.

The mmap AIR constrained its result and optional heap update but did not constrain the output register's new value. A prover could choose an unintended A3 write while satisfying the mmap branch.

See [Picus syscall finding 5](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
