# Ziren exit_group left its result word free

Found with Picus, AuditHub’s ZK circuit verifier.

The exit_group branch constrained its output write but did not constrain the syscall result word. Picus found models with the same A3 write and different result bytes, which could propagate different top-level outputs.

See [Picus syscall finding 7](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
