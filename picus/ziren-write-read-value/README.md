# Ziren write syscall could change a read register value

Found with Picus, AuditHub’s ZK circuit verifier.

The write syscall used a read-shaped memory access for A2 but failed to require its new value to equal its previous value. Picus found models with the same prior register value but different read output and syscall result.

See [Picus syscall finding 10](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
