# Ziren recognized Linux syscalls could take the no-op branch

Found with Picus, AuditHub’s ZK circuit verifier.

SysLinux constrained each selected operation to its syscall ID but did not require a recognized ID to select that operation. Picus found that SYS_CLONE could produce either its intended result or a zero result through the no-op branch.

See [Picus syscall finding 2](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
