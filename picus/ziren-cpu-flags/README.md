# Ziren CPU control flags lacked consistency constraints

Found with Picus, AuditHub’s ZK circuit verifier.

Ziren's CPU AIR did not fully constrain control flags on real and padded rows. The Picus counterexample fixes added boolean checks for flags such as halt and sequential execution, forbade both at once, and zeroed relevant state on padded rows. Without these relations, a satisfying trace could carry an unintended control state.

The merged [PR #505, explicitly titled “bugs found by picus”](https://github.com/ProjectZKM/Ziren/pull/505) adds these CPU AIR constraints.
