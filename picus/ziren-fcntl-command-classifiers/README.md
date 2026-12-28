# Ziren fcntl command flags could choose an unsupported branch

Found with Picus, AuditHub’s ZK circuit verifier.

The flags for supported fcntl commands were only constrained to imply their command numbers. Picus found that a supported command value could clear its flag and follow the unsupported-command branch, changing the result.

See [Picus syscall finding 13](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
