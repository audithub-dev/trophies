# AuditHub trophies

This repository stores information about bugs, security advisories, and bounties discovered with the help of AuditHub tools. Each trophy has its own page under the directory for the tool that found it.

The table below lists each bug, the AuditHub tool used to find it, and a link to its advisory or CVE, when available.

| Bug | Tool | Advisory/CVE |
| --- | --- | --- |
| [Coop Lima mounts could share an unintended host directory](scout/coop-lima-mount-paths/) | Scout | [GHSA-c424-8mvf-m5x9](https://github.com/trailofbits/coop/security/advisories/GHSA-c424-8mvf-m5x9) |
| [Coop workspace pulls could run guest-controlled Git helpers on the host](scout/coop-workspace-pull-git-config/) | Scout | [GHSA-c9rg-8wm3-9m66](https://github.com/trailofbits/coop/security/advisories/GHSA-c9rg-8wm3-9m66) |
| [Coop guest settings could select the SSH client on the host](scout/coop-guest-environment-forwarding/) | Scout | [GHSA-rjgv-3r4c-mmcw](https://github.com/trailofbits/coop/security/advisories/GHSA-rjgv-3r4c-mmcw) |
| [ArduPilot signed mixed-flash firmware leaves external code unauthenticated](scout/ardupilot-mixed-flash-signature-omission/) | Scout | [Issue Report](https://github.com/ArduPilot/ardupilot/issues/35267) |
| [ArduPilot bootloader updates can restore retired signing keys](scout/ardupilot-bootloader-key-rollback/) | Scout | [Issue Report](https://github.com/ArduPilot/ardupilot/issues/35266) |
| [ArduPilot unused signing-key slots can accept forged signatures](scout/ardupilot-zero-key-slots/) | Scout | [Issue Report](https://github.com/ArduPilot/ardupilot/issues/35257) |
