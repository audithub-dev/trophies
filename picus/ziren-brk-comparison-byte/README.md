# Ziren byte comparison could select equal bytes

Found with Picus, AuditHub’s ZK circuit verifier.

The shared byte comparison gadget could select an earlier byte pair that was equal, even when later bytes determined the ordering. Picus surfaced this through brk, where the same operands could yield different comparison results and syscall returns. A later follow-on fix also constrained the lookup multiplicity on padding rows.

See [Picus syscall finding 15](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488). The [later padding-row fix PR #551](https://github.com/ProjectZKM/Ziren/pull/551) describes a separate weakness in the added comparison lookup.
