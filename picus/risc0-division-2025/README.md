# RISC Zero division circuit admitted alternate results

Found with Picus, AuditHub’s ZK circuit verifier.

The later RISC Zero division circuit admitted two outputs for some signed divisions and left division-by-zero results underconstrained. Picus identified the vulnerability; an invalid result could be proved as though it followed the intended instruction semantics. The affected releases were fixed in zkVM 2.2.0.

See [RISC Zero advisory GHSA-f6rc-24x4-ppxp](https://github.com/risc0/risc0/security/advisories/GHSA-f6rc-24x4-ppxp) for affected versions and mitigation. This is separate from the earlier DoDiv audit finding.
