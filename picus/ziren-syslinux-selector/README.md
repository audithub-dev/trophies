# Ziren could route a non-Linux syscall into SysLinux

Found with Picus, AuditHub’s ZK circuit verifier.

The syscall instruction AIR only required a non-Linux row to have a zero Linux marker; it did not enforce the reverse direction. Picus found two satisfying behaviors for the same row, one preserving a register and one routing through the Linux no-op path. A prover could select the unintended syscall route.

See [Picus syscall finding 1](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
