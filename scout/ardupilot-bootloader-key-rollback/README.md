# ArduPilot bootloader updates can restore retired signing keys

Found with Scout, AuditHub’s AI security agent.

ArduPilot checks a replacement signed bootloader for a public-key marker and at least one nonzero key. It does not require authorization from a key in the currently installed trust set. If the firmware's bundled bootloader still contains a retired key, the normal bootloader update path can accept it and replace the installed key set with the older one.

This could undo a key rotation and let someone who possesses the retired private key authorize firmware again. The path depends on a stale bootloader being bundled with the running firmware and access to the update command. See [ArduPilot issue #35266](https://github.com/ArduPilot/ardupilot/issues/35266) for the technical analysis and proof of concept.
