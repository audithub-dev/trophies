# Ziren mmap size word had multiple field-equivalent encodings

Found with Picus, AuditHub’s ZK circuit verifier.

The mmap size was byte-range-checked but equated to its calculated size only after reduction into the KoalaBear field. Picus found different 32-bit encodings of the same field value, leading to different heap updates.

See [Picus syscall finding 12](https://github.com/Veridise/Ziren/blob/shankara/syscall-bugs/crates/core/machine/src/syscall/SYSCALL_BUGS.md) and the [Ziren syscall fix PR #488](https://github.com/ProjectZKM/Ziren/pull/488).
