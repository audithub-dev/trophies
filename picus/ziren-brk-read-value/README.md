# Ziren brk comparison could use a changed read value

Found with Picus, AuditHub’s ZK circuit verifier.

The brk syscall read the prior BRK value through a read-shaped memory access but did not require the access value to equal the previous value. Picus found different comparison witnesses for the same traced BRK value, allowing an unintended branch.

See [Picus syscall finding 14](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
