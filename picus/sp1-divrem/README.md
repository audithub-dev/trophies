# SP1 Hypercube DivRem had three underconstrained cases

Found with Picus, AuditHub’s ZK circuit verifier.

Picus found three underconstrained cases in SP1 Hypercube's DivRem chip, which implements division and remainder opcodes. The public account does not separate their technical root causes, so this entry records the disclosed group. Succinct used Picus counterexamples to resolve the issues and then verified the final chip's determinism.

[AuditHub's SP1 Hypercube case study](https://audithub.dev/case-studies/how-succinct-achieved-continuous-zk-security-with-picus/) is the public source. It also reports another Picus-found issue in a new chip without enough detail to identify it as a separate trophy.
