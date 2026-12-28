# Ziren boolean garble result was insufficiently constrained

Found with Picus, AuditHub’s ZK circuit verifier.

The boolean-circuit garble precompile lacked constraints tying some gate-state and final result values to the expected computation. The Picus fix tightened gate flags and transitions and bound the final written boolean result to the accumulated gate check.

The merged [Picus bug-fix PR #505](https://github.com/ProjectZKM/Ziren/pull/505) includes these AIR changes. The PR describes its commits as fixes for Picus counterexamples.
