# Ziren DivRem operand limbs lacked byte range checks

Found with Picus, AuditHub’s ZK circuit verifier.

The standalone division and remainder chip could treat operand limbs as arbitrary field elements rather than bytes. That weakened the intended 32-bit word encoding and could admit alternate arithmetic witnesses. The Picus fix added byte range checks for both operands.

The merged [Picus bug-fix PR #505](https://github.com/ProjectZKM/Ziren/pull/505) adds the checks in the DivRem AIR and corresponding lookup trace.
