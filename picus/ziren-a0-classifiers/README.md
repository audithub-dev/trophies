# Ziren syscall argument classifiers could be cleared

Found with Picus, AuditHub’s ZK circuit verifier.

Flags identifying whether the first argument was zero, one, or two only implied the corresponding value; the value did not force its flag. Picus found alternate mmap and fcntl paths for the same argument, changing heap activity or the syscall result.

See [Picus syscall finding 9](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
