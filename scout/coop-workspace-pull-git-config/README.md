# Coop workspace pulls could run guest-controlled Git helpers on the host

Found with Scout, AuditHub’s AI security agent.

Developers use `coop pull` to copy an agent’s work from its virtual machine to their own machine. By default, the transfer included the repository’s `.git` directory. Alongside the project history, that directory carries local settings that can tell Git to run a helper program when it checks which files have changed.

The file transfer itself only copied the files. Before a later pull into the same directory, Coop checked for uncommitted work to avoid overwriting the developer’s changes. In Coop 0.6.0, `check_local_dirty` performed that check on the host.

```rust
let output = Command::new("git")
    .arg("-C")
    .arg(dest)
    .args(["status", "--porcelain"])
    .output()
    .context("Failed to check local git status")?;
```

The `-C` argument told Git to use the destination directory, including the repository settings copied there by the first pull. The `--porcelain` option made the status output easy for Coop to parse. Git still consulted the repository’s settings to determine what had changed and could run a guest-selected helper with the developer’s permissions. A developer checking the workspace status manually faced the same risk. [Coop 0.6.0 source](https://github.com/trailofbits/coop/blob/63e4ff36c18133518445dd1b706c0391c0a0376a/src/workspace.rs#L1024-L1029)

Coop 0.6.3 removed the host-side Git check from the pull workflow. [Trail of Bits advisory GHSA-c9rg-8wm3-9m66](https://github.com/trailofbits/coop/security/advisories/GHSA-c9rg-8wm3-9m66)
