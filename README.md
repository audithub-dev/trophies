# AuditHub trophies

This repository stores information about bugs, security advisories, and bounties discovered with the help of AuditHub tools. Each trophy has its own page under the directory for the tool that found it.

The table below lists each bug, the AuditHub tool used to find it, and a link to its advisory or CVE, when available.

| Bug | Tool | Advisory/CVE |
| --- | --- | --- |
| [RISC Zero ExpandU32 allowed an invalid byte decomposition](picus/risc0-expand-u32/) | Picus | [Veridise audit](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=9) |
| [RISC Zero DecomposeLow2 did not bind outputs to the input](picus/risc0-decompose-low2/) | Picus | [Veridise audit](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=10) |
| [RISC Zero DoDiv accepted multiple quotient and remainder pairs](picus/risc0-div-remainder/) | Picus | [Veridise audit](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=11) |
| [RISC Zero instruction decoder admitted alternate field values](picus/risc0-decoder/) | Picus | [Veridise audit](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=13) |
| [RISC Zero Poseidon output store allowed noncanonical words](picus/risc0-poseidon-store-output/) | Picus | [Veridise audit](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=16) |
| [RISC Zero Poseidon state store allowed noncanonical words](picus/risc0-poseidon-store-state/) | Picus | [Veridise audit](https://veridise.com/wp-content/uploads/2025/04/VAR-Risc0-241028-Round2-V4.pdf#page=17) |
| [RISC Zero division circuit admitted alternate results](picus/risc0-division-2025/) | Picus | [GHSA-f6rc-24x4-ppxp](https://github.com/risc0/risc0/security/advisories/GHSA-f6rc-24x4-ppxp) |
| [RISC Zero M3 NegU32 and AbsU32 had underconstrained intermediates](picus/risc0-m3-neg-abs/) | Picus | Not available |
| [RISC Zero M3 blocks needed multiple soundness fixes](picus/risc0-m3-blocks/) | Picus | Not available |
| [Ceno SLL accepted a wrong zero-shift result](picus/ceno-v1-sll/) | Picus | [Issue report](https://github.com/scroll-tech/ceno/issues/1296) |
| [Ceno MUL accepted alternate result limbs](picus/ceno-v2-mul/) | Picus | [Issue report](https://github.com/scroll-tech/ceno/issues/1296) |
| [Ceno REMU accepted a wrong remainder on zero divisor](picus/ceno-v2-remu/) | Picus | [Issue report](https://github.com/scroll-tech/ceno/issues/1296) |
| [Ceno v2 shifts trusted unchecked byte decompositions](picus/ceno-v2-shifts/) | Picus | [Issue report](https://github.com/scroll-tech/ceno/issues/1296) |
| [Ceno ShaExtend could change its pointer register on writeback](picus/ceno-sha-extend-writeback/) | Picus | [Issue report](https://github.com/scroll-tech/ceno/issues/1296) |
| [Ziren could route a non-Linux syscall into SysLinux](picus/ziren-syslinux-selector/) | Picus | Not available |
| [Ziren recognized Linux syscalls could take the no-op branch](picus/ziren-known-syscall-nop/) | Picus | Not available |
| [Ziren mmap could skip the heap access](picus/ziren-mmap-heap-selector/) | Picus | Not available |
| [Ziren mmap left its A3 write unconstrained](picus/ziren-mmap-a3/) | Picus | Not available |
| [Ziren mmap accepted a noncanonical page-offset limb](picus/ziren-mmap-offset-limb/) | Picus | Not available |
| [Ziren exit_group left its result word free](picus/ziren-exit-group-result/) | Picus | Not available |
| [Ziren F_GETFD result was not constrained](picus/ziren-fcntl-getfd-result/) | Picus | Not available |
| [Ziren syscall argument classifiers could be cleared](picus/ziren-a0-classifiers/) | Picus | Not available |
| [Ziren write syscall could change a read register value](picus/ziren-write-read-value/) | Picus | Not available |
| [Ziren mmap heap word was only constrained modulo the field](picus/ziren-mmap-heap-word/) | Picus | Not available |
| [Ziren mmap size word had multiple field-equivalent encodings](picus/ziren-mmap-size-word/) | Picus | Not available |
| [Ziren fcntl command flags could choose an unsupported branch](picus/ziren-fcntl-command-classifiers/) | Picus | Not available |
| [Ziren brk comparison could use a changed read value](picus/ziren-brk-read-value/) | Picus | Not available |
| [Ziren byte comparison could select equal bytes](picus/ziren-brk-comparison-byte/) | Picus | Not available |
| [Ziren mmap page alignment held only in field arithmetic](picus/ziren-mmap-upper-address/) | Picus | Not available |
| [Ziren CPU control flags lacked consistency constraints](picus/ziren-cpu-flags/) | Picus | Not available |
| [Ziren global interaction direction flags could disagree](picus/ziren-global-direction/) | Picus | Not available |
| [Ziren DivRem operand limbs lacked byte range checks](picus/ziren-divrem-input-limbs/) | Picus | Not available |
| [Ziren Keccak sponge trusted unchecked byte limbs](picus/ziren-keccak-byte-limbs/) | Picus | Not available |
| [Ziren Poseidon2 state words lacked byte checks](picus/ziren-poseidon-byte-limbs/) | Picus | Not available |
| [Ziren boolean garble result was insufficiently constrained](picus/ziren-boolean-garble/) | Picus | Not available |
| [Ziren garble gate type lacked a binding constraint](picus/ziren-garble-gate-type/) | Picus | Not available |
| [Ziren garble gate transitions were nondeterministic](picus/ziren-garble-transitions/) | Picus | Not available |
| [Ziren garble final gate could carry an arbitrary previous result](picus/ziren-garble-last-gate-memory/) | Picus | Not available |
| [Ziren garble single-row trace could impersonate a gate](picus/ziren-garble-single-row/) | Picus | Not available |
| [Ziren Keccak could read a block on the wrong round](picus/ziren-keccak-read-round/) | Picus | Not available |
| [Ziren Keccak input address could drift between rounds](picus/ziren-keccak-input-address/) | Picus | Not available |
| [Ziren Keccak sponge state could drift without absorption](picus/ziren-keccak-state-transition/) | Picus | Not available |
| [Ziren Keccak first and final step flags could overlap](picus/ziren-keccak-step-flags/) | Picus | Not available |
| [Ziren Keccak input length was not bound to its memory word](picus/ziren-keccak-input-length/) | Picus | Not available |
| [SP1 Hypercube DivRem had three underconstrained cases](picus/sp1-divrem/) | Picus | Not available |
| [ZKsync Airbender branch circuit omitted deferred arithmetic constraints](picus/airbender-branch-constraints/) | Picus | [Veridise engagement report](https://veridise.com/wp-content/uploads/2026/05/VAR_zksync_260216_picus_fuzzing-_Veridise_Security_Audit_AuditHub.pdf#page=15) |
| [ZKsync Airbender decoder did not bind rs2 to instruction bits](picus/airbender-decoder-rs2/) | Picus | [Veridise engagement report](https://veridise.com/wp-content/uploads/2026/05/VAR_zksync_260216_picus_fuzzing-_Veridise_Security_Audit_AuditHub.pdf#page=22) |
| [Coop Lima mounts could share an unintended host directory](scout/coop-lima-mount-paths/) | Scout | [GHSA-c424-8mvf-m5x9](https://github.com/trailofbits/coop/security/advisories/GHSA-c424-8mvf-m5x9) |
| [Coop workspace pulls could run guest-controlled Git helpers on the host](scout/coop-workspace-pull-git-config/) | Scout | [GHSA-c9rg-8wm3-9m66](https://github.com/trailofbits/coop/security/advisories/GHSA-c9rg-8wm3-9m66) |
| [Coop guest settings could select the SSH client on the host](scout/coop-guest-environment-forwarding/) | Scout | [GHSA-rjgv-3r4c-mmcw](https://github.com/trailofbits/coop/security/advisories/GHSA-rjgv-3r4c-mmcw) |
| [ArduPilot signed mixed-flash firmware leaves external code unauthenticated](scout/ardupilot-mixed-flash-signature-omission/) | Scout | [Issue Report](https://github.com/ArduPilot/ardupilot/issues/35267) |
| [ArduPilot bootloader updates can restore retired signing keys](scout/ardupilot-bootloader-key-rollback/) | Scout | [Issue Report](https://github.com/ArduPilot/ardupilot/issues/35266) |
| [ArduPilot unused signing-key slots can accept forged signatures](scout/ardupilot-zero-key-slots/) | Scout | [Issue Report](https://github.com/ArduPilot/ardupilot/issues/35257) |
