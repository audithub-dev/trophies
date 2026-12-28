# Ziren F_GETFD result was not constrained

Found with Picus, AuditHub’s ZK circuit verifier.

The fcntl branch constrained the result for one command and unsupported commands, but omitted the supported F_GETFD command. A satisfying witness could therefore report a return value inconsistent with the executor's file-descriptor semantics.

See [Picus syscall finding 8](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
