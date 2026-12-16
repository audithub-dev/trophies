# ArduPilot signed mixed-flash firmware leaves external code unauthenticated

Found with Scout, AuditHub’s AI security agent.

ArduPilot mixed-flash firmware packages contain an internal image and a separate external-flash image. The signing process and boot-time verifier cover the internal image, but the external image can contain executable code, read-only data, and ROMFS content. The uploader programs that external image separately and checks it with a CRC, which detects transfer errors but does not authenticate its source.

On a signed mixed-flash board, someone able to provide a firmware package could change the external image while leaving the signed internal image intact. The device could then accept the valid internal signature and use external code or data that the signing key never authorized. See [ArduPilot issue #35267](https://github.com/ArduPilot/ardupilot/issues/35267) for the technical analysis and proof of concept.
