# Coop guest settings could select the SSH client on the host

Found with Scout, AuditHub’s AI security agent.

A developer using Coop can opt into a project’s devcontainer settings to configure tools inside a virtual machine. One such setting is `PATH`, the list of directories to search for programs. When the developer opened a shell in the VM, Coop also used the project’s settings to start the SSH client on the developer’s machine.

Interactive shells and individual commands used the same approach. For example, Coop 0.6.0 launched SSH for a non-interactive command like this.

```rust
let status = Command::new("ssh")
    .args(&args)
    .envs(session.env.as_envs())
    .status()
    .context("Failed to launch SSH")?;
```

Here `session.env` contained the variables Coop had prepared for the guest. Calling `.envs(...)` also applied them to the local process. Because Coop requested `ssh` by name, the project’s search path could determine which executable ran with the developer’s permissions, before any SSH connection reached the VM. [Coop 0.6.0 source](https://github.com/trailofbits/coop/blob/63e4ff36c18133518445dd1b706c0391c0a0376a/src/ssh.rs#L123-L127)

Coop 0.6.2 changed how it forwards environment variables over SSH. Project settings now take effect under their intended names only inside the guest, leaving the host in control of which SSH client runs. [Trail of Bits advisory GHSA-rjgv-3r4c-mmcw](https://github.com/trailofbits/coop/security/advisories/GHSA-rjgv-3r4c-mmcw)
