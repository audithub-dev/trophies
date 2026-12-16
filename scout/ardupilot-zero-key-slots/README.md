# ArduPilot unused signing-key slots can accept forged signatures

Found with Scout, AuditHub’s AI security agent.

ArduPilot reserves ten public-key slots for signed firmware. When a bootloader has fewer than ten configured keys, unused slots remain all zero. The secure-command and boot-time firmware verifiers try every slot, including those zero-filled entries. ArduPilot's bundled signature verifier can accept a forged signature under an all-zero public key for some chosen messages.

On a device with both configured and unused slots, this can let a forged signature pass a check intended to require an installed signing key. The issue's host proof of concept demonstrates the signature-verification flaw; it does not establish a complete on-device key replacement or firmware upload. See [ArduPilot issue #35257](https://github.com/ArduPilot/ardupilot/issues/35257) for the technical analysis and discussion.
